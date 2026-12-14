부자되는 가계부 - 거지방 광장 테스트 버전

1. Node.js 20 이상 설치 후 이 폴더에서 npm start (또는 node server.js).
2. 같은 PC에서 http://localhost:3000 접속. 같은 와이파이의 다른 기기는 서버 PC의 내부 IP와 3000 포트로 접속(방화벽 허용 필요).
3. 외부 친구와 사용하려면 Node.js 서버를 지원하는 호스팅에 전체 폴더를 배포하고 HTTPS 주소를 공유. 정적 호스팅만으로는 채팅/이동이 작동하지 않음. 아직 공개 배포되지 않았음.
4. 광장 메뉴에서 새 방 만들기, 8자리 코드 공유, 친구 방 입장. 클릭/터치나 방향키로 이동. 공개된 월 지출 합계만 순위에 표시.
5. 혼자 체험하기는 가상 친구 2명이 등장하는 로컬 테스트 모드.

개인정보: 가계부 거래명, 수입, 계좌 등은 서버로 전송하지 않음. 광장 닉네임, 캐릭터 선택 정보, 위치, 채팅 및 공개를 누른 월별 지출 합계만 서버로 보냄. 방 코드와 참가 토큰으로 접근 제한. 공개 합계는 수기 기록 기반이며 검증되지 않음. 채팅과 방은 서버 메모리에만 저장되고, 서버 재시작 시 사라짐. 15분 이상 연결 없으면 참가자 제거. 운영 서비스에 필요한 계정 인증/신고/차단/영구 저장은 미구현.
기존 가계부는 브라우저 로컬 저장. 다른 주소 또는 기기로 이동하면 설정의 백업 내보내기/복원 기능으로 자료를 옮길 것. 자동 동기화 미지원.

Village v2: animated walking, illustrated plaza, day/night toggle, WASD and arrow keys. Demo friends wander locally.

V3: 6 clickable shops, private category spending and savings records, home-page spending ranking for the active room. Shop details are local only; movement/chat use the same room. Published spending is a snapshot, share again after updating.

V4: shared cafe interior, separate location chat, speech bubbles, seats, and invitation message. Same friend-room members can enter together; the cafe is not a private one-to-one room. Demo includes a virtual friend.


V5: 가상 쇼핑과 절약 영수증 기능 추가. 가상 구매는 실제 지출에 포함하지 않으며, 구매 포기 확인한 금액만 절약 기록에 합산. 영수증은 기기 저장, 친구에게 자랑하기는 기존 장소 채팅 이용.

V6: 모든 상점(카페, 음식점, 배달센터, 옷가게, 화장품 가게, 저축은행)은 별도 공간이며 장소별 채팅과 이동을 지원. 친구 캐릭터를 우클릭/클릭/길게 눌러 1:1 대화 또는 카페 신청. 상대방이 수락하면 두 사람 모두 카페로 이동. 1:1 대화는 두 사람의 응답에만 포함되며 공개 말풍선에는 표시하지 않음. 카페 자체는 방 안의 공용 공간. 신청은 5분 후 만료. 친구방 및 메시지는 서버 메모리에만 존재. 실제 금융 정보는 로컬 저장.
테스트: Node 문법 검사, 서버 API 세 참가자 테스트(모든 장소, 개인 메시지 격리, 카페 신청 수락 및 이동). 브라우저 UI 검증은 환경의 접근 제한으로 미완료.

[Dining update]
Friend context menu follows selected avatar. Restaurant/cafe orders are virtual and zero-cost; menu animations are shared within the room. Savings still require separate confirmation.


계산대 메뉴판: 가게 안 계산대를 클릭하면 캐릭터가 이동한 뒤 화면 안에 메뉴판이 열립니다.
