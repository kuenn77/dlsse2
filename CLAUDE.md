# 서브컬처 소식: 작업 안내 (Claude용)

애니·만화·게임·음악·행사 소식을 모아 보여 주는 개인 사이트. GitHub Pages(kuenn77/dlsse2, main 브랜치)로 배포된다.
사이트 구성 설명과 Firestore 보안 규칙은 README.md에 있다.

## 운영자가 정한 규칙 (꼭 지킬 것)
- **수정하면 묻지 말고 바로 커밋하고 main에 push한다.** push한 뒤 `git fetch` 결과로 origin/main에 반영됐는지 확인하고, 무엇을 바꿨는지 짧게 알린다. 실행하지 않은 일을 했다고 말하지 않는다.
- 대화는 한국어, 짧고 편한 말투로 한다. 운영자는 결과만 원하니 과정 설명은 줄인다.
- 소식 출처는 **공식만** 쓴다: 공식 X 글, 공식 YouTube, 공식 사이트, 보도자료, 예매처. 현재 87개 항목 모두 type '공식'이다. 공식 출처를 찾을 때 X만 보지 말고 구글 검색도 한다.
- **사진은 빠지면 안 된다.** 공식 이미지가 없으면 대체 이미지를 쓴다(공연이면 해당 회사 로고, 애니면 몇 기인지 적힌 TVA 포스터. 극장판 포스터는 안 됨). 핫링크가 막힌 곳(인벤 등)은 쓰지 않는다. 이미지 주소 형식: `pbs.twimg.com/media/<ID>?format=jpg&name=medium`, `img.youtube.com/vi/<id>/hqdefault.jpg`.
- 날짜가 정확하지 않은 "예정" 소식도 넣는다(date를 YYYY-MM이나 YYYY로).
- 아래 연락처 바(footer)는 화면이 짧아도 **항상 맨 아래**에 붙어 있어야 한다. body는 flex column이고 main은 flex:1이다.
- 로그인과 가입은 **모달 없이 별도 페이지**로 둔다. 해시는 `#login`, `#signup`, `#signup/2`, `#welcome`.

## 구조
- 모든 것이 `index.html` 하나에 들어 있다. 데이터는 `const ITEMS=[...]`이고 한 줄에 한 항목이다.
  필드: id, img, date(YYYY-MM-DD / YYYY-MM / YYYY / 빈칸), end, pub(발표일), cat(애니/만화/게임/음악/행사), imp, title, sum, src, type('공식'), lang, url.
- 라우팅(해시): `#anime` 등 분야별, `#news/<id>`, `#me`(마이 페이지), `#user/<uid>`(유저 페이지), `#privacy`, 로그인·가입 페이지들.
- 로그인: Firebase v10.12.2(gstatic에서 import). 이메일·비밀번호(아이디만 적으면 `@users.example.com`을 붙임)와 Google 팝업을 쓴다.
  Firestore 컬렉션은 `comments`, `users/{uid}`, `history/{uid}`이다.
- 가입 흐름:
  - 이메일 가입: 1단계 아이디와 동의 체크(개인정보, 만 14세 이상) → 2단계 닉네임과 비밀번호.
  - Google 가입: 계정이 없으면 `#welcome`(닉네임만 받는 "가입" 페이지)으로 간다.
  - 가입이 끝나면 **로그아웃하고 홈으로 보내 다시 로그인하게** 하고, toast로 안내한다.
- 연락처: sub.culture.n.e.w.s00@gmail.com (footer에 있음)
- 소식을 고칠 때마다 공지(logdate)에 기록을 추가한다.

## 확인 방법
- 스크립트 문법: 마지막 `<script>` 내용을 뽑아 `node --check`로 확인한다.
- 동작: Playwright로 file:// 주소를 열고, 외부 요청은 막고, `F.Fs`/`F.Au`를 가짜로 바꿔 가입·로그인 흐름을 시험한다.
- 휴대폰 너비(320~390px)에서 가로 스크롤이 생기지 않는지 확인한다.

## 남은 일 (2026-12-21 기준)
- 운영자가 Firebase 콘솔 → Firestore → 규칙에 README의 규칙을 **아직 게시하지 않았다.** 그래서 프로필 저장과 본 기사 기록에서 permission-denied가 난다. 코드 문제가 아니다.
- 실제 Firebase에서 가입, 댓글, 탈퇴를 시험해 본 적이 아직 없다.
- README에는 `.nojekyll`을 지우지 말라고 적혀 있지만 저장소에 그 파일이 없다. 넣을지 운영자에게 확인해야 한다.
