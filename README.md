# 김해람 연구자 홈페이지

한림대학교 컴퓨터공학과 차세대항법연구실(NNL) 김해람의 개인 홈페이지입니다. Jekyll과 [al-folio v0.16.3](https://github.com/alshedivat/al-folio/tree/v0.16.3)의 기본·소개·일반 페이지 레이아웃을 바탕으로 구성했습니다.

## 콘텐츠 수정

- 소개와 연구 분야는 `_pages/about.html`, `_layouts/about.liquid`, `_pages/research.html`에서 수정합니다.
- 이름과 소속, 연구실 주소는 `_data/profile.yml`에서 관리합니다. 본인 계정의 공개 주소가 생기면 `scholar_url`과 `github_url`에 입력합니다.
- 논문은 `_data/publications.yml`에 추가합니다. `category`에는 `_data/categories.yml`의 분류 ID를 사용합니다. IPNT 참석 기록은 소개 페이지의 학술활동에 있습니다.

## 미리보기와 배포

Ruby 3.3에서 `bundle install`과 `bundle exec jekyll serve`를 차례로 실행하고 브라우저에서 `http://localhost:4000`을 엽니다. `bundle exec jekyll build`로 생성한 `_site/index.html`은 파일로도 열 수 있습니다.

개인 GitHub Pages 주소를 쓰려면 본인 계정에 `사용자명.github.io` 저장소를 만들고 Settings → Pages → Source에서 GitHub Actions를 선택합니다. 이 프로젝트를 main 브랜치에 올리면 `.github/workflows/pages.yml`이 사이트를 빌드하고 배포합니다.

## 출처

현재 소속은 [연구실 구성원 명단](https://sites.google.com/view/nextnav/members)과 대조했습니다. 석사과정 학년 및 영문 표시명은 본인이 제공한 표기를 사용합니다.

논문의 저자 순서와 권·호·쪽수는 [항법시스템학회 발행 공지](https://ipnt.or.kr/notice/276) 및 [논문 원문 정보](https://koreascience.or.kr/article/JAKO202627436149739.page?lang=en)에서 확인했습니다. 국내 학술지 분류는 [공동저자의 연구 이력](https://gitboseong.github.io/index.html)과 일치합니다.

al-folio의 MIT 라이선스는 `LICENSE`에 있습니다. 영문 제목 글꼴 Instrument Serif의 라이선스는 `assets/fonts/OFL.txt`에 있습니다.
