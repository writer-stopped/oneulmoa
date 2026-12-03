# 오늘모아 · 매일 한 장 사진 타임랩스

사육장, 화분, 반려동물처럼 매일 남기고 싶은 대상을 하루 한 장씩 찍어 모으고, 1주부터 1년까지 원하는 기간을 타임랩스 영상으로 만들어 주는 무료 웹앱입니다.
사진은 쓰는 사람의 기기 안에만 저장되고, 서버로는 아무것도 전송되지 않습니다.

## 들어 있는 파일

| 파일 | 역할 |
|---|---|
| index.html | 앱 본체 (화면, 촬영, 영상 만들기, 백업 전부 들어 있음) |
| manifest.webmanifest | 홈 화면에 추가했을 때 보이는 앱 이름과 아이콘 정보 |
| sw.js | 인터넷이 끊겨도 앱이 열리게 해 주는 파일 |
| icon-192.png, icon-512.png, apple-touch-icon.png | 앱 아이콘 |

## 인터넷에 올리는 법 (GitHub Pages, 무료)

PC로 하면 15분 정도 걸려요. 아이폰만으로도 할 수 있어요.

### 1. GitHub 가입하고 2단계 인증 켜기
1. https://github.com 에서 회원가입해요. 이때 정한 아이디가 사이트 주소에 들어가요.
2. 오른쪽 위 프로필 사진 → **Settings** → 왼쪽 **Password and authentication** → **Enable two-factor authentication**을 눌러요.
3. 휴대폰 인증 앱이나 패스키로 설정해요. 계정을 뺏기면 누군가 사이트 코드를 바꿔치기할 수 있어서, 이 설정만큼은 꼭 켜 두세요.

### 2. 저장소 만들기
1. 오른쪽 위 **+** → **New repository**를 눌러요.
2. Repository name에 `oneulmoa`를 입력해요. 원하는 영어 이름 아무거나 써도 되고, 이 이름이 주소에 들어가요.
3. **Public**을 선택하고, 아래 체크박스는 건드리지 말고 **Create repository**를 눌러요.

### 3. 파일 올리기
1. 받은 zip 파일의 압축을 풀어요. 아이폰은 파일 앱에서 zip을 한 번 탭하면 풀려요.
2. 저장소 화면의 **uploading an existing file** 링크를 눌러요.
3. 압축 푼 폴더 **안의 파일들**(index.html 등 7개)을 전부 끌어다 놓아요. 아이폰은 "찾아보기" → 폴더 열기 → "선택"으로 전부 고르면 돼요. 폴더째 올리면 안 돼요.
4. 아래 **Commit changes**를 눌러요.

### 4. 사이트 켜기
1. 저장소 위쪽 **Settings** → 왼쪽 **Pages**로 가요.
2. Build and deployment에서 Source는 **Deploy from a branch**를 골라요.
3. Branch는 **main**, 폴더는 **/ (root)**로 맞추고 **Save**를 눌러요.
4. 1~2분 뒤 같은 화면 위쪽에 주소가 떠요: `https://아이디.github.io/oneulmoa/`

### 5. 아이폰에서 쓰기
1. 아이폰 **Safari**로 그 주소를 열어요.
2. 아래 공유 버튼 → **홈 화면에 추가**를 눌러요.
3. 앞으로는 홈 화면 아이콘으로만 열어 주세요. 사파리와 홈 화면 앱은 저장 공간이 따로라서, 섞어 쓰면 사진이 나뉘어 보여요.

이 주소를 블로그나 커뮤니티에 공유하면 다른 사람들도 바로 쓸 수 있어요.

## 수정한 버전을 다시 올릴 때
1. 저장소에서 **Add file → Upload files**로 바뀐 파일을 다시 올리면 덮어써져요.
2. `sw.js` 맨 위의 버전 이름(예: `oneulmoa-v4`)을 `v5`, `v6`처럼 올려 주면, 쓰는 사람들 폰에도 새 버전이 빨리 반영돼요.
3. 사진은 각자 폰에 저장돼 있어서, 사이트를 업데이트해도 지워지지 않아요.

## 알아둘 점
- 영상 만들기는 아이폰 iOS 14.3 이상에서 돼요.
- 영상은 실제 영상 길이만큼 시간이 걸려요. 만드는 동안 다른 앱으로 넘어가면 중단되니 화면을 켜 두세요.
- 촬영 알림은 앱이 직접 보내지 못해요. 앱 안 "사용 안내"에 미리 알림 앱으로 매일 알림 받는 법이 있어요.
- 폰을 바꾸거나 앱 데이터가 지워지면 사진도 사라져요. 앱 안 백업 기능으로 한 달에 한 번 백업 파일을 저장해 두세요.
- 이전 이름(테라로그) 시절에 만든 백업 파일도 그대로 복원할 수 있어요.

## 저작권

© 2026 오늘모아 (writer-stopped). All rights reserved.

- 이 저장소의 코드, 화면 디자인, 아이콘, 그리고 '오늘모아'라는 이름에 대한 권리는 writer-stopped에게 있습니다.
- 이 저장소에는 오픈소스 라이선스가 없습니다. 허락 없이 복제, 수정, 재배포하거나 앱 스토어 등에 앱으로 출시하는 것을 금지합니다.
- 웹사이트(https://writer-stopped.github.io/oneulmoa/)를 개인적으로 사용하는 것은 자유롭게 하실 수 있습니다.
- 사용 허락이나 문의가 필요하면 이 저장소의 Issues로 연락해 주세요.

This repository is not open source. No license is granted to copy, modify, redistribute, or publish this code, design, icons, or the name "오늘모아" as an app without written permission.
