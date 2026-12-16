# 독서 모임 책장

이번 달 다 읽은 책, 읽고 있는 책, 읽다 만 책을 모임 회원끼리 공유하는 사이트입니다.
한 달에 한 권 완독 목표의 D-day, 회원별 달성 여부, 하루에 읽어야 할 분량을 보여 줍니다.

- 화면: `index.html` 한 파일 (GitHub Pages로 배포)
- 저장과 로그인: Firebase (Firestore + 구글 로그인)
- 설정: `config.js`에 Firebase 웹 앱 설정값
- 보안 규칙: `firestore.rules` (Firebase 콘솔에 붙여 넣음, 회원 이메일 명단 포함)

## 회원 추가

Firebase 콘솔 > Firestore Database > 규칙에서 이메일 목록에 새 회원의 구글 이메일을 추가하고 "게시"를 누르세요.
