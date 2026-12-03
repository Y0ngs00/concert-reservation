# DB 백업과 복원 (Docker Compose 환경)

DB는 `concert-db` 컨테이너(mysql:8.0)에서 실행되고 데이터는 named volume `concert-reservation_concert-db-data`에 저장된다. 백업은 컨테이너 안에서 `mysqldump`로 만들고, 복원은 **검증용 새 DB**에서만 확인한다.

## 원칙
- 덤프는 한 시점의 일관된 사진이어야 한다: `--single-transaction`
- 덤프에는 DB 이름만 지정한다(`--databases` 사용 안 함). 파일에 `CREATE DATABASE`와 `USE`가 없어서 복원 대상을 내가 고를 수 있다.
- 복원 검증은 원본이 아닌 `concert_reservation_check`에만 한다. 덤프에 `DROP TABLE IF EXISTS`가 있어 원본에 복원하면 데이터가 삭제된다.
- 백업 파일에는 회원 데이터가 있으므로 저장소에 올리지 않는다(`backups/`는 `.gitignore`와 `.dockerignore`에 등록).
- `docker compose down -v`는 볼륨(데이터)까지 삭제하므로 쓰지 않는다.

## 백업
```powershell
# 1. 덤프 전 행 수 기록 (복원 후 비교용)
docker compose exec -T db sh -c "mysql -uroot -p`$MYSQL_ROOT_PASSWORD concert_reservation -e 'SELECT (SELECT COUNT(*) FROM concert) AS concert_cnt, (SELECT COUNT(*) FROM member) AS member_cnt, (SELECT COUNT(*) FROM reservation) AS reservation_cnt, (SELECT COUNT(*) FROM seat) AS seat_cnt, (SELECT COUNT(*) FROM singer) AS singer_cnt;'"

# 2. 컨테이너 안에서 덤프
docker compose exec -T db sh -c "mysqldump -uroot -p`$MYSQL_ROOT_PASSWORD --single-transaction --routines --triggers concert_reservation > /tmp/concert_reservation_YYYYMMDD.sql"

# 3. PC로 꺼내기 (컨테이너는 일회용)
docker compose cp db:/tmp/concert_reservation_YYYYMMDD.sql "<백업 폴더>\concert_reservation_YYYYMMDD.sql"
```
- `$MYSQL_ROOT_PASSWORD` 앞의 백틱은 PowerShell이 먼저 해석하지 않게 하는 용도다.
- `>`와 `<`는 컨테이너 안의 `sh`가 처리하게 같은 따옴표 안에 넣는다. PowerShell의 `>`는 UTF-16으로 저장해 복원이 깨질 수 있다.

## 복원 검증
```powershell
# 1. 검증용 새 DB 생성
docker compose exec -T db sh -c "mysql -uroot -p`$MYSQL_ROOT_PASSWORD -e 'CREATE DATABASE concert_reservation_check DEFAULT CHARACTER SET utf8mb4;'"

# 2. 백업 파일을 컨테이너에 넣고 새 DB에만 복원
docker compose cp "<백업 폴더>\concert_reservation_YYYYMMDD.sql" db:/tmp/restore.sql
docker compose exec -T db sh -c "mysql -uroot -p`$MYSQL_ROOT_PASSWORD concert_reservation_check < /tmp/restore.sql"

# 3. 행 수 비교(백업 전 값과 일치) + 동시성 방어용 UNIQUE 인덱스 확인
docker compose exec -T db sh -c "mysql -uroot -p`$MYSQL_ROOT_PASSWORD concert_reservation_check -e 'SHOW INDEX FROM reservation;'"

# 4. 정리 (DB 이름에 _check가 있는지 확인 후 삭제)
docker compose exec -T db sh -c "mysql -uroot -p`$MYSQL_ROOT_PASSWORD -e 'DROP DATABASE concert_reservation_check;'"
docker compose exec -T db sh -c "rm /tmp/concert_reservation_YYYYMMDD.sql /tmp/restore.sql"
```
`SHOW INDEX` 결과에 `uk_reservation_active_seat`(Non_unique 0)가 있어야 한다. 백업을 거쳐도 중복 예약 방어(DB UNIQUE 가드)가 살아 있다는 확인이다.

## 검증 기록 (2026-11-27)
- 덤프 7,427 bytes, `CREATE TABLE` 5개, `DROP TABLE IF EXISTS` 5줄만 존재(`USE`, `CREATE DATABASE` 없음)
- 복원 후 행 수가 원본과 일치(concert 0, member 3, reservation 0, seat 0, singer 0)
- `uk_reservation_active_seat` 인덱스와 FK 2개 복원 확인
- 검증 DB 삭제 후 원본 행 수 변화 없음, 컨테이너 임시 파일 삭제 완료

## 주의
- 이전(PC MySQL, 동시성 가드 적용 전) 덤프를 Docker DB 본 스키마에 복원하면 UNIQUE 가드가 사라질 수 있다.
- `.env`의 `DB_ROOT_PASSWORD`는 볼륨이 만들어질 때 정해진다. 볼륨이 있는 상태에서 값만 바꾸면 `Access denied`가 난다.