통합 로그인 시스템과 연동하기 전에 서비스를 등록하고 클라이언트 ID를 생성하여야 합니다.

## 서비스 등록

### 1. "Archive" 로그인
https://center.gbsw.hs.kr 에 접속한 후 로그인을 진행해 주세요

### 2. 서비스 등록
![image](https://user-images.githubusercontent.com/39158228/210249088-6edbb058-6948-4368-86ac-c631ca59aace.png)

상단 네비게이션 바의 "신규 등록" 버튼을 눌러 서비스를 등록합니다.

### 3. 클라이언트 등록
![image](https://user-images.githubusercontent.com/39158228/210249831-e4b44a26-b95f-420e-a87c-f029b44deefd.png)

하단 "통합로그인 기능을 사용할래요" 체크박스를 켜 클라이언트 정보를 등록합니다.

#### 클라이언트 리다이렉트 주소 입력
![image](https://user-images.githubusercontent.com/39158228/210250500-fae2b422-d467-42fb-8f5b-1d85c4a35d17.png)

로그인 후 계정 정보가 전달될 리다이렉트 주소를 입력합니다. 로컬 테스트를 위한 주소와 프로덕션 주소를 둘다 등록하는 것을 추천합니다.

#### 전송될 사용자 정보 선택
사용자에게 받을 계정 정보를 선택하고 수집 사유를 입력합니다. 다음 표를 참고하세요.

| SCOPE 명 | 제공되는 정보 | * |
|-------:|:------------|:--|
| `REAL_NAME` | 사용자 실명 | |
| `EMAIL` | 사용자 이메일 주소 | *사용자가 이메일 주소를 등록하지 않았을 경우 undefined, null |
| `PHONE_NUMBER` | 사용자 전화번호 | |
| `GENDER` | 사용자 성별 | *재학생만 제공 (그 외는 undefined, null) |
| `CLASS_INFO` | 사용자 올해 학년, 반, 번호 | *재학생만 제공 (그 외는 undefined, null) |
| `DORMITORY` | 사용자 기숙사 이름, 방번호 | *재학생만 제공 (그 외는 undefined, null) |

### 4. 클라이언트 ID 생성
![image](https://user-images.githubusercontent.com/39158228/210251302-8ad34ca1-0b45-47c4-bf0f-128e31b44f01.png)

서비스 등록 후 해당 서비스 상세 페이지 최하단에서 클라이언트 ID를 확인할 수 있습니다. (등록자만 볼 수 있음.)
