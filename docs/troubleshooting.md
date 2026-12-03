# 트러블슈팅 기록

배포 과정(Docker Compose)에서 겪은 문제와 해결을 정리한다.

## 1. Docker 명령이 `failed to connect to the docker API`로 실패
- 증상: `docker compose up -d`, `docker compose ps`가 `npipe:////./pipe/dockerDesktopLinuxEngine ... cannot find the file specified`로 실패
- 원인: Docker Desktop 엔진이 꺼져 있었음(명령어 문제가 아님)
- 해결: Docker Desktop 실행 후 `docker info`에서 `Server:`가 나오면 재시도
- 교훈: 이 오류는 코드가 아니라 엔진 상태부터 확인한다.

## 2. DB 비밀번호 `Access denied`
- 증상: 앱이 DB 접속 시 `Access denied for user 'root'`
- 원인 1: `.env`의 비밀번호 오타
- 원인 2: DB 볼륨이 이미 있는 상태에서 `DB_ROOT_PASSWORD`만 변경. MySQL 비밀번호는 데이터 디렉터리가 처음 만들어질 때만 설정된다.
- 해결: 오타 수정. 비밀번호를 바꾸려면 `docker compose down -v`로 볼륨을 지우고 새로 생성(데이터 삭제를 감수해야 함)
- 교훈: 비밀번호는 `.env`에서 관리하고, 바꾸는 시점에는 데이터 초기화 영향까지 함께 판단한다.

## 3. compose 문법 검사를 통과했는데 실행 시 오류
- 증상: `docker compose config -q`는 통과했지만 `depends_on` 조건과 DB 접속 주소 오류가 실행 후에 드러남
- 원인: `config -q`는 문법만 검사하고 의미(올바른 조건 값, 서비스 간 주소)는 검사하지 않음
- 해결: `depends_on: condition: service_healthy`와 `jdbc:mysql://db:3306/...`(컨테이너 간에는 서비스 이름과 내부 포트)로 수정 후 실제 실행으로 확인
- 교훈: 설정 검증은 문법 검사와 실제 기동 확인 두 단계가 필요하다.

## 4. Postman 요청이 500 응답
- 증상: 오래된 요청 Body로 호출하자 500 Internal Server Error
- 원인: 필수 필드 누락 요청을 서버가 400으로 거르지 못하고 내부 오류로 처리
- 해결: 현재 DTO에 맞는 Body로 호출. 개선 과제로 입력 검증(Bean Validation)과 400 응답 처리를 기록
- 교훈: 클라이언트 입력 오류는 4xx로 구분해야 장애와 구별된다.

## 5. 접속한 DB가 내가 생각한 DB가 아님
- 증상: Workbench에서 조회한 데이터가 Docker DB 내용과 다름
- 원인: Workbench 기본 연결은 PC에 설치된 MySQL(3306)이고, Docker DB는 `127.0.0.1:3307`(PC) 또는 `db:3306`(컨테이너끼리)
- 해결: `SELECT @@hostname;`으로 접속한 서버를 확인, Docker DB는 `docker compose exec db ...`로 접근
- 교훈: DB 문제를 볼 때는 먼저 어느 서버에 붙었는지부터 확인한다.

## 6. README를 붙여넣다 덮어씀
- 증상: `git diff --stat`에서 삭제 24줄
- 원인: 텍스트를 선택한 상태에서 붙여넣어 선택 영역이 교체됨
- 해결: `git restore README.md`로 복구 후 선택 없이 다시 작성
- 교훈: 커밋 전에 `git diff --stat`으로 삭제량을 확인하면 사고를 잡을 수 있다.

## 7. 터미널 한글 깨짐과 `fatal: unknown write failure`
- 증상: 커밋 메시지 한글이 깨져 보이고 `fatal` 메시지 출력
- 원인: PowerShell 출력 인코딩 문제(표시 문제). 커밋과 푸시 자체는 성공
- 해결: GitHub에서 반영 여부를 확인, 이후 커밋 메시지는 영문 사용
- 교훈: 에러 문구가 보여도 결과를 직접 확인한 뒤 판단한다.

## 개선 과제 (동결 이후)
- 기본 `UserDetailsService`가 생성하는 임시 비밀번호 로그(`Using generated security password`) 제거
- 입력 검증 추가와 400 응답
- Dockerfile에서 root가 아닌 사용자로 실행
- 외부 리눅스 서버 배포