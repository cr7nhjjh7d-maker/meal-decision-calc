배달 vs 집밥 결정기
====================

한 끼의 '진짜 비용(돈 + 시간값)'을 비교하고, 지금 있는 재료로 10초 만에 오늘의 메뉴를 골라 주는 도구입니다.

■ 이 폴더에 있는 것
- index.html : 앱 전체가 들어 있는 한 파일(외부 요청 없음, 오프라인 동작)
- manifest.webmanifest, sw.js : 홈 화면에 설치(PWA)하고 오프라인으로 열기
- og-image.png (1200×630) : 공유 카드 미리보기
- robots.txt, sitemap.xml : 검색 노출
- icons/ : 앱 아이콘

■ 쓰는 법
1) "비교"에서 빠른 시나리오(자취 기본·바쁜 직장인·절약 모드)를 고르거나 메뉴 가격·배달비·대기 시간·
   집밥 재료비·조리·설거지 시간·내 시급·주 전환 횟수를 직접 넣습니다.
2) 맨 위 결론 카드에서 배달·편의점·집밥의 한 끼 총비용, 손익분기 시급, 주 N회 전환 시 월·연 절약액을
   바로 보고, 비용 구성 막대그래프와 12개월 누적 절약 그래프로 확인합니다.
3) "메뉴"에서 배고픔·예산·남은 시간·가진 재료를 탭하면 오늘의 1~3순위 메뉴와 AI 맞춤 추천 이유
   (배달과의 비용·시간 비교)를 보여줍니다. 별(☆)을 눌러 즐겨찾기에 모을 수 있습니다.
4) "기준"에서 계산 공식, 기본값 가정, 절약 팁, 영양·알레르기·위생 안내를 확인합니다.
5) "결과 요약 복사", "JSON 백업 저장/복원", "전체 초기화"(경고 모달·6초 되돌리기)를 쓸 수 있습니다.
6) 하단 "⚙️ 화면 설정"에서 테마(라이트·다크·세피아), 언어(한국어·English·日本語·中文),
   글자 크기, 화면 여백을 바꿀 수 있습니다.

■ 계산 방식
- 한 끼 총비용 = 돈(메뉴 + 배달비·포장비 + 추가 메뉴 / 재료비 / 가격) + 시간값(분 ÷ 60 × 시급)
- 월 절약액 = (배달 − 집밥 한 끼 차이) × 주 전환 횟수 × 52 ÷ 12, 연 절약액 = × 52
- 손익분기 시급 = (배달 돈 − 집밥 돈) × 60 ÷ (집밥 시간 − 배달 시간)

■ 개인정보
- 입력·즐겨찾기·결과는 브라우저(localStorage)에만 저장되며 서버로 전송되지 않습니다.
- 회원가입, 광고, 추적 스크립트, 외부 API 호출이 없습니다.
- 브라우저나 기기를 초기화하면 저장 내용이 사라지므로 중요한 기록은 꼭 JSON으로 백업하세요.

■ 알아 둘 점
- 가격·배달비·최소주문금액은 지역·매장·시간대·앱 할인에 따라 달라지는 참고용 어림값이며, 모두 직접 수정할 수 있습니다.
- 기본 시급 10,320원은 2026년 최저임금 시간급(고용노동부 고시 제2025-47호)입니다. (기준일 2026-12-18)
- 메뉴별 재료비·조리 시간은 1인분 기준 어림값입니다. 알레르기 성분·유통기한·조리 온도는 드시기 전에 직접 확인하세요.
- 이 도구는 의료·영양 상담이나 실제 결제 금액을 보장하지 않습니다.

■ 직접 열기
- 이 폴더를 정적 호스팅(GitHub Pages 등)에 올리면 그대로 동작합니다.
- 서비스워커(PWA)는 https 또는 localhost에서만 켜집니다.

────────────────────────────────
English
- Delivery vs Home Cooking: compare the real cost of one meal (money + time value), see the break-even
  hourly wage and monthly/yearly savings, and get today's top 3 dishes from what is already in your kitchen.
- Covers delivery (menu + fee + extra + wait time), convenience store/meal kit, and home cooking
  (ingredients + cooking + dishwashing); shows a stacked cost chart and a 12-month savings chart.
- Everything is computed on your device. No server, no accounts, no tracking, no external requests.
- Reference estimates from values you enter (defaults as of 2026-12-18); actual prices, delivery conditions
  and cooking results may differ. Check allergens, expiry dates and cooking temperatures yourself.
- Works offline once installed. Four languages (ko/en/ja/zh), light/dark/sepia themes.
