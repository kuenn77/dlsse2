# 서브컬처 소식

애니, 만화, 서브컬처 게임, 애니송, 행사 소식을 모아 보는 개인용 페이지입니다. 공식 확정 정보만 싣고, 모든 소식에 원문 링크를 붙입니다.

## 파일

- `index.html`: 사이트 전체입니다. 화면, 디자인, 소식 데이터가 이 파일 하나에 들어 있습니다.
- `.nojekyll`: GitHub Pages가 파일을 그대로 보여 주게 하는 빈 파일입니다. 지우지 마세요.

## GitHub Pages로 띄우기

1. GitHub에서 새 저장소를 만들고, 이 압축을 푼 파일들을 올립니다.
2. 저장소의 **Settings → Pages**로 갑니다.
3. **Source**를 `Deploy from a branch`로, 브랜치를 `main`, 폴더를 `/ (root)`로 고르고 저장합니다.
4. 1~2분 뒤 `https://<아이디>.github.io/<저장소 이름>/` 주소로 열립니다.

## 이미지

카드 이미지는 원문 사이트의 이미지를 직접 불러옵니다. GitHub Pages나 내 컴퓨터에서 파일을 직접 열면 보이고, claude.ai 미리보기에서는 보안 정책 때문에 보이지 않습니다. 일부 사이트는 다른 곳에서 이미지를 불러가는 것을 막아 두어, 그런 카드는 이미지 없이 제목만 나옵니다.

## 기사 페이지

카드를 누르면 `#news/아이디` 주소의 기사 페이지로 넘어갑니다. 뒤로 가기가 되고 주소를 공유할 수 있습니다. 본문은 `body`에 적은 문단이 나오고, 하단에 같은 분야 다른 소식이 붙습니다.

## 로그인과 댓글 켜기

상단바 "로그인"과 기사 아래 댓글은 Firebase(무료 Spark 요금제로 충분)로 동작합니다. 구글, 이메일, 아이디(+비밀번호) 중 편한 방식으로 가입할 수 있고, 글 읽기는 로그인 없이 됩니다.

1. https://console.firebase.google.com 에서 프로젝트를 만듭니다.
2. **Authentication → 로그인 방법**에서 `이메일/비밀번호`와 `Google`을 켭니다. **설정 → 승인된 도메인**에 `<아이디>.github.io`를 추가합니다.
3. **Firestore Database**를 만들고(위치는 서울 `asia-northeast3` 권장) **규칙** 탭에 아래를 붙여넣어 게시합니다.
4. **프로젝트 설정 → 내 앱 → 웹 앱(</>)**을 추가하면 나오는 `apiKey`, `authDomain`, `projectId`, `appId`를 `index.html`의 `const FB={...}`에 채워 올립니다. 이 값은 공개되어도 되고, 보안은 아래 규칙이 맡습니다.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{d}/documents {
    match /comments/{c} {
      allow read: if true;
      allow create: if request.auth != null
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.text is string
        && request.resource.data.text.size() > 0
        && request.resource.data.text.size() <= 1000;
      allow delete: if request.auth != null && resource.data.uid == request.auth.uid;
    }
  }
}
```

아이디로 만든 계정은 내부적으로 `아이디@users.example.com` 이메일로 저장되어, 비밀번호를 잃어버리면 찾을 수 없습니다. 비밀번호 찾기가 필요하면 이메일이나 구글로 가입하세요. claude.ai 미리보기에서는 동작하지 않고 GitHub Pages에서 열어야 합니다.

## 소식 고치기

`index.html` 안의 `const ITEMS=[` 부분이 소식 목록입니다. 한 줄이 소식 하나이고, 항목은 다음과 같습니다.

| 항목 | 뜻 |
|---|---|
| `id` | 겹치지 않는 이름 |
| `img` | 카드 이미지 주소 (없으면 빼도 됩니다) |
| `date` | 날짜 `YYYY-MM-DD` |
| `end` | 기간 일정의 끝 날짜 (선택) |
| `cat` | 애니, 만화, 게임, 음악, 행사 중 하나 |
| `imp` | 중요도 상, 중, 하 |
| `title`, `sum` | 제목, 요약 (카드와 기사 맨 위에 나옵니다) |
| `body` | 기사 본문 (선택). 문단을 `['첫 문단','둘째 문단']`처럼 배열로 적습니다. 없으면 요약만 나옵니다 |
| `src`, `type`, `lang`, `url` | 출처 이름, 출처 종류, 원문 언어, 원문 주소 |

## 현재 상태

- 소식 40건은 공식 X, 공식 사이트, 예매처, 매체 기사를 확인해 손으로 넣은 것입니다 (2026년 12월 21일 기준).
- 자동 수집(구글 시트 + Apps Script)은 아직 연결되지 않았습니다.
- "이상해요" 표시는 각 브라우저에만 저장됩니다.