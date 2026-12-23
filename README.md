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

## 소식 고치기

`index.html` 안의 `const ITEMS=[` 부분이 소식 목록입니다. 한 줄이 소식 하나이고, 항목은 다음과 같습니다.

| 항목 | 뜻 |
|---|---|
| `id` | 겹치지 않는 이름 |
| `img` | 카드 이미지 주소 (없으면 빼도 됩니다) |
| `date` | 날짜 `YYYY-MM-DD`. 날짜가 정해지지 않았으면 `YYYY-MM`이나 `YYYY`, 시기 미정이면 빈칸 |
| `end` | 기간 일정의 끝 날짜 (선택) |
| `cat` | 애니, 만화, 게임, 음악, 행사 중 하나 |
| `pub` | 발표일 (선택, 주요 뉴스 순서에 씀) |
| `title`, `sum` | 제목, 요약 |
| `src`, `type`, `lang`, `url` | 출처 이름, 출처 종류, 원문 언어, 원문 주소 |

## 로그인과 댓글 켜기

로그인, 댓글, 마이 페이지, 유저 페이지는 구글 Firebase로 돌아갑니다. `index.html`의 `const FB=` 줄에 Firebase 프로젝트 값이 이미 들어 있습니다.

1. Firebase 콘솔의 **Authentication → 로그인 방법**에서 `이메일/비밀번호`와 `Google`을 켭니다.
2. **Authentication → 설정 → 승인된 도메인**에 `<아이디>.github.io`를 넣습니다.
3. **Firestore Database → 규칙**에 아래 내용을 붙여 넣고 게시합니다. 댓글 공감(`reactions`)과 답글(`pid`) 때문에 규칙이 바뀌었습니다. 바뀔 때마다 전체를 다시 붙여 넣고 게시하세요.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // 댓글: 누구나 읽고, 로그인한 본인 이름으로만 쓰고, 본인 댓글만 지움
    match /comments/{id} {
      allow read: if true;
      // 문서 이름은 사이트가 자동으로 만드는 20자 영숫자만, 이름은 내 프로필 닉네임과 같아야 함
      allow create: if request.auth != null
        && id.matches('^[A-Za-z0-9]{20}$')
        && request.resource.data.keys().hasOnly(['aid','uid','name','text','ts','pid'])
        && (!('pid' in request.resource.data) || (request.resource.data.pid is string && request.resource.data.pid.size() <= 40))
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.aid is string
        && request.resource.data.aid.size() <= 40
        && request.resource.data.text is string
        && request.resource.data.text.size() > 0
        && request.resource.data.text.size() <= 1000
        && request.resource.data.name == get(/databases/$(database)/documents/users/$(request.auth.uid)).data.name
        && request.resource.data.ts == request.time;
      allow delete: if request.auth != null && resource.data.uid == request.auth.uid;
    }
    // 프로필: 유저 페이지에 공개, 본인만 만들고 고치고 지움
    match /users/{uid} {
      allow read: if true;
      allow create, update: if request.auth != null && request.auth.uid == uid
        && request.resource.data.name is string
        && request.resource.data.name.size() >= 2
        && request.resource.data.name.size() <= 20;
      allow delete: if request.auth != null && request.auth.uid == uid;
    }
    // 댓글 공감(좋아요·싫어요): 누구나 개수를 보고, 로그인한 본인 것만 달고 바꾸고 지움
    match /reactions/{id} {
      allow read: if true;
      allow create, update: if request.auth != null
        && request.resource.data.keys().hasOnly(['aid','cid','uid','v'])
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.cid is string
        && request.resource.data.cid.size() <= 40
        && request.resource.data.aid is string
        && request.resource.data.aid.size() <= 40
        && id == request.resource.data.cid + '_' + request.auth.uid
        && request.resource.data.v in [1, -1]
        && exists(/databases/$(database)/documents/comments/$(request.resource.data.cid));
      allow delete: if request.auth != null && resource.data.uid == request.auth.uid;
    }
    // 본 기사 기록: 본인만 읽고 씀
    match /history/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

### 가입과 계정

- 로그인(`#login`)과 가입(`#signup` → `#signup/2`)은 별도 페이지입니다. 가입은 두 단계입니다. 1단계에서 아이디나 이메일을 적고 개인정보 동의와 만 14세 이상 확인을 체크하면, 2단계에서 닉네임과 비밀번호를 정합니다.
- 구글 계정으로 처음 들어오면 동의 페이지(`#welcome`)로 넘어갑니다. 동의를 마치기 전에는 다른 페이지로 갈 수 없고, 「취소하고 나가기」를 누르면 방금 만든 계정은 지워집니다.
- 이번 업데이트 전에 가입한 사람도 다음에 로그인할 때 같은 동의 페이지를 한 번 거칩니다.
- **마이 페이지**(`#me`): 닉네임, 자기소개, 좋아하는 분야와 장르를 고치고, 본 기사 기록과 내 댓글을 봅니다. 회원 탈퇴도 여기서 합니다.
- **유저 페이지**(`#user/아이디값`): 누구나 볼 수 있습니다. 닉네임, 자기소개, 좋아하는 분야와 장르, 댓글 기록이 나옵니다. 댓글의 이름을 누르면 열립니다. 프로필을 아직 만들지 않은 사람은 댓글에 남은 이름과 댓글 기록만 나옵니다.
- 운영자 연락처(sub.culture.n.e.w.s00@gmail.com)는 화면 아래 바와 개인정보처리방침(`#privacy`)에 있습니다. 바꾸려면 `index.html`에서 이 주소를 모두 찾아 바꾸세요.

## 현재 상태

- 소식 103건 모두 공식 X 게시글, 공식 유튜브 채널, 공식 예매처와 보도자료를 출처로 합니다 (2026년 12월 23일 기준).
- 자동 수집(구글 시트 + Apps Script)은 아직 연결되지 않았습니다.
- "이상해요" 표시는 각 브라우저에만 저장됩니다.
