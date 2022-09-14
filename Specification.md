# Ⅰ. DB 모델 구성
DB는 총 3가지 모델로 구성되어있습니다.

## 1. UserModel
- 사용자 개인정보 모델입니다.
### Columns
- id(PK) : DB 식별 아이디
- user_name : 이메일 주소
- user_subname : 닉네임
- password : 비밀번호
- provider : OAUTH 제공자
- pid : OAUTH 식별 아이디
- value_container : 시나리오 변수 저장
- res_controller : 시나리오 응답 저장

<br>  
<br>  

### Method
- find_by_username : 이메일을 통한 사용자 검색
- find_by_id : 식별 아이디를 통한 사용자 검색
- find_oauth_by_id : provider와 pid를 통한 사용자 검색
<br>  
<br>  

### relationship
- child
   - ChatModel : 채팅로그
   - StatisticModel : 통계로그
<br>  
<br>  

## 2. ChatModel
- 채팅로그 모델입니다.
### Columns
- id(PK) : DB 식별 아이디
- user_id(FK) : 채팅로그 소유자 식별 아이디
- date_YMD : YYYYMMDD로 이뤄진 날짜 정보
- date_YMDHMS : YYYYMMDDHHMMSS로 이뤄진 날짜 정보
- direction : 송/수신자 식별 (USER / BOT)
- utterance : 대화 내용
<br>  
<br>  

### Method
- find_all_by_dateYMD_with_user_id : 하루 날짜에 대한 모든 채팅로그 찾기
- find_range_with_user_id : 범위에 대한 모든 채팅로그 찾기
- find_by_number_with_user_id : 지정 시간으로부터 N개의 채팅로그 찾기
<br>  
<br>  

### relationship
- parent
   - UserModel : 채팅로그 소유자 
<br>  
<br>  

## 3. StatisticModel
- 통계기록 모델입니다.
### Columns
- id(PK) : DB 식별 아이디
- user_id(FK) : 채팅로그 소유자 식별 아이디
- date_YMD : YYYYMMDD로 이뤄진 날짜 정보
- emotions : json으로 기록되는 감정 통계
- total: 전체 감정 갯수

<br>  
<br> 

### Method
- find_by_dateYMD_with_user_id : 하루 날짜에 대한 모든 통계기록 찾기
- find_range_with_user_id : 범위에 대한 모든 통계기록 찾기
- find_by_number_with_user_id : 지정 시간으로부터 N개의 통계기록 찾기

<br>  
<br> 

### relationship
- parent
   - UserModel : 통계기록 소유자 

<br>  
<br> 

# Ⅱ. Resource 구성
카카오톡 로그인 화면을 구성합니다.

- Routes
  - 회원 가입 화면
  - 홈 화면 ( 비회원 )  

### 3. 회원 가입 화면
카카오톡 회원가입 화면을 구성합니다.

- Routes
  - 홈 화면 ( 회원 가입 성공시 )


### 4. 홈 화면  
날씨 정보를 제공하는 홈 화면을 구성합니다.

- Functions
  - 설정 / 슬라이드 메뉴 ( 사이드 시트 )

- Routes
  - 설정 / 슬라이드 메뉴 ( 사이드 시트 )
    - 마이페이지 화면 ( 회원 )
    - 날씨 알림 설정 화면 ( 회원 ) 
    - 회원 가입 화면 ( 비회원 )
    - 고객 센터 화면 이동 
  - 날씨 위치 리스트 화면
  - 날씨 추가 정보 화면

### 5. 날씨 위치 리스트 화면
날씨 위치 리스트를 확인하고 추가 할 수 있는 기능을 제공하는 화면을 구성합니다.

- Functions
  - 날씨 위치 리스트 검색 ( 바텀 시트 ) 
  - 날씨 위치 추가 ( 바텀 시트 )

- Routes
  - 홈 화면 ( 되돌아가기 ) 

### 6. 날씨 추가 정보 화면
날씨에 대한 추가 정보를 제공하는 화면을 구성합니다.

- Functions
  - 설정 / 슬라이드 메뉴 ( 사이드 시트 )

- Routes
  - 홈 화면 ( 되돌아가기 ) 
  - 설정 / 슬라이드 메뉴 ( 사이드 시트 )

### 7. 마이페이지 화면
회원 정보 수정 및 확인, 설정 기능을 제공하는 화면을 구성합니다. 

- Functions
  - 프로필 정보 수정 ( 이미지, 이름, 계정 )
  - 로그아웃
  - 탈퇴

- Routes
  - 홈 화면 ( 되돌아가기 )

### 8. 날씨 알림 설정 화면
카카오톡 날씨 알림 설정을 제공하는 화면을 구성합니다. 

- Routes
  - 홈 화면 ( 되돌아가기 ) 

### 9. 고객 센터 화면
서비스에 대한 고객 센터 기능을 제공하는 화면을 구성합니다.

- Routes
  - 홈 화면 ( 되돌아가기 ) 
