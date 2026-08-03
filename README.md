# GitHub Pages 돌잔치 초대장

## 수정 방법

1. `assets/js/config.js`를 열어 이름, 날짜, 장소, 연락처, 계좌번호를 수정합니다.
2. `assets/images` 폴더의 사진을 실제 사진으로 교체합니다.
3. 사진 파일명이 다르면 `config.js`의 경로도 함께 수정합니다.
4. `site.shareUrl`에는 배포 후 생성된 GitHub Pages 주소를 입력합니다.

## GitHub Pages 배포

1. GitHub에서 새 저장소를 만듭니다.
2. 이 폴더 안의 파일과 폴더를 저장소 최상위에 업로드합니다.
3. 저장소 `Settings` → `Pages`로 이동합니다.
4. `Build and deployment`에서 `Deploy from a branch`를 선택합니다.
5. Branch는 `main`, 폴더는 `/(root)`로 지정하고 저장합니다.
6. 생성된 주소로 접속합니다.

예시 주소:
https://GitHub아이디.github.io/저장소이름/

## 참고

- GitHub Pages는 PHP를 실행하지 않으므로 모든 파일은 HTML, CSS, JavaScript로 구성되어 있습니다.
- 계좌번호 등 개인정보가 포함된 페이지는 공개 웹페이지라는 점을 고려하세요.
- 카카오톡 공유 미리보기 이미지는 실제 JPG/PNG 파일로 교체하는 것이 좋습니다.
