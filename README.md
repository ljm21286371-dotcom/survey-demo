# 정리수납 교육 만족도 조사

가족센터 「정리수납 교육」이 끝난 뒤 이용자에게 받는 만족도 조사 웹앱입니다.

- 이용자 설문: `https://내주소/?c=회차번호` (휴대폰, 로그인 없음, 익명)
- 담당자 관리: `https://내주소/admin` (PC, 로그인)

## 1. Firebase 준비 (한 번만)

1. Firebase 콘솔에서 프로젝트를 만들고 **웹 앱**을 추가해서 설정값 6개를 확인합니다.
2. **Firestore Database** 만들기 → **규칙** 탭에 보안 규칙을 붙여 넣고 [게시].
3. **Authentication** → 로그인 방법 **이메일/비밀번호** 켜기 → 사용자 탭에서 담당자 이메일과 비밀번호를 추가.
4. Authentication → 설정 → **승인된 도메인**에 Vercel 주소(예: `survey-demo.vercel.app`)를 추가.

## 2. GitHub에 올리기

zip을 풀고, 폴더 **안의 것**(package.json, src 폴더 등)을 GitHub 저장소에 올립니다.

## 3. Vercel에 올리기

GitHub 저장소를 가져온 뒤 **Environment Variables**에 아래 6개를 넣고 [Deploy].

| 이름 | 넣을 값 (Firebase 설정값) |
| --- | --- |
| VITE_FIREBASE_API_KEY | apiKey |
| VITE_FIREBASE_AUTH_DOMAIN | authDomain |
| VITE_FIREBASE_PROJECT_ID | projectId |
| VITE_FIREBASE_STORAGE_BUCKET | storageBucket |
| VITE_FIREBASE_MESSAGING_SENDER_ID | messagingSenderId |
| VITE_FIREBASE_APP_ID | appId |

환경변수를 나중에 바꾸면 Vercel에서 **Redeploy**를 한 번 눌러야 반영됩니다.

## 문항 바꾸기

`src/questions.js` 한 파일만 고치면 설문·통계·보고서가 함께 바뀝니다.
(문항 개수를 늘리거나 연령대·참여 정도 보기를 바꿀 때는 Firestore 보안 규칙도 함께 고쳐야 합니다.)
