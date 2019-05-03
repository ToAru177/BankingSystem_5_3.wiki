[ BankingSystem 전체적인 구현 할 기능 ]

<< 모든 소스 코드는 .cpp 파일과 .h 파일로 분활 하여 관리(단, MiniBankingSystemMain.cpp는 제외) >>

1. 메인 구동 소스 파일(MiniBankingSystemMain.cpp)
- main문 시작시 "CusInfo_List.txt" 파일을 읽어와 AccountHandler class 내의 accArr 멤버 변수에 저장.
- 최소한의 데이터 처리를 하고 메뉴판을 cmd 창에 띄우고 번호를 입력 받는 기능 구현


2. Account class
- 계좌번호, 잔액, 이름, index를 저장할 변수를 멤버 변수로 가짐
- 생성자
- 복사 생성자
- 계좌 번호 가져 올 함수
- 잔액 가져 올 함수
- 이름 가져 올 함수
- 입금
- 출금
- 계좌 정보 출력
- 소멸자
- index 반환 할 함수

3. AccountHandler class
- 계좌 관리할 배열, 개설된 계좌 수 => 멤버 변수
- 생성자
- 메뉴 출력 함수
- 계좌개설 선택 메뉴 함수
- 보통 예금계좌 개설 함수
- 신용 계좌 개설 함수
- 계좌 입금
- 계좌 출금
- 잔액 조회
- 소멸자
   소멸자 호출시 파일 출력으로 index, 계좌 번호, 이름, 잔액 업로드
- 파일 입력으로 생성된 보통계좌
- 파일 입력으로 생성된 보통계좌

4. AccountArray class
