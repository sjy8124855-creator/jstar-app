# J.STAR GYM 트레이닝 앱

J.STAR GYM 트레이닝 포스터(상체 01·02, 하체 01·02)를 옮긴 모바일 웹앱(PWA)입니다.
안드로이드에서는 홈 화면에 설치할 수 있고, PWABuilder를 쓰면 Play 스토어용 앱으로 만들 수 있습니다.

## 파일 구성
- `index.html` — 앱 전체. 운동 데이터는 파일 안의 `PROGRAMS` 부분에 있습니다.
- `manifest.json` — 앱 이름, 아이콘, 색상
- `sw.js` — 오프라인 지원. 내용을 수정한 뒤에는 `jstar-v1` 숫자를 올려 주세요.
- `icon-*.png` — 앱 아이콘

## 1단계: GitHub Pages에 올리기 (무료)
1. GitHub에서 **New repository**를 누르고, 이름을 `jstar-app`으로 정하고, **Public**을 고른 뒤 Create를 누릅니다.
2. **uploading an existing file**을 누르고, 압축을 푼 파일 7개를 전부 드래그한 뒤 **Commit changes**를 누릅니다.
3. **Settings → Pages**에서 Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 정하고 Save를 누릅니다.
4. 1~2분 뒤 `https://<내아이디>.github.io/jstar-app/` 주소로 접속하면 앱이 열립니다.

## 2단계: 안드로이드 폰에 설치
크롬으로 위 주소를 연 뒤 메뉴(⋮)에서 **홈 화면에 추가** 또는 **앱 설치**를 누릅니다.

## 3단계: Play 스토어용 앱 파일 만들기 (선택)
1. **https://www.pwabuilder.com** 에 1단계 주소를 넣고 Start를 누릅니다.
2. **Package for stores → Android**를 고르면 `.aab`(스토어 업로드용)와 `.apk`(테스트 설치용), 서명 키 파일이 생성됩니다.
3. 서명 키 파일(`signing.keystore`, 비밀번호 메모)은 **반드시 안전하게 보관**하세요. 잃어버리면 앱을 업데이트할 수 없습니다.
4. 생성된 `assetlinks.json`을 저장소에 `.well-known/assetlinks.json` 경로로 올리면, 앱 상단의 주소창이 사라집니다.
5. Google Play Console에 개발자 등록을 하고 `.aab`를 업로드합니다.

## 운동 내용 수정
`index.html`의 `PROGRAMS` 부분을 GitHub 웹에서 연필 아이콘으로 바로 고치면 됩니다.
- `S("운동명")` → ★ 체질개선 표시
- `D("운동명")` → ● 주황 테두리 표시
- `{n:"운동명", t:"IO"}` → IO/EO 표기
