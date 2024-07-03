# root

`.eslintrc.json`

- ESLint 설정 파일

`.env`, `.env.local`

- Secret key 등 노출시키지 않는 변수 관리

## /public

### /font

- 폰트 파일, ttf
    - 웹폰트는 woff도 지원하지만, Next는 컴파일 속도가 빠른 ttf, otf를 권장함.

### /images

- 이미지 파일, png, jpg

### /svgs

- SVG 파일
- `index.ts`
    - 저장된 svg 파일을 component 처리

## /src

### /app

- 라우팅 관련 파일만 정의
    - `page.tsx`, `layout.tsx`, `opengraph-image.tsx` 등

### /containers

- app 폴더에서 정의한 라우터 폴더 별로 정리
- page.tsx에서 보여줄 컨텐츠
- 해당 페이지에 관련된 tsx, css, state, hooks
- `states.ts`로 작은 단위의 상태관리 사용해도 됨
- `use~.ts`로 한 영역 안에서 사용하는 훅은 가까운 곳에 만들어도 됨

### /components

- app 폴더에서 정의한 라우터 폴더 별로 정리
- 폴더 지정이 없으면, 여러 페이지에서 공통으로 사용할 수 있는 공통 컴포넌트
    - 표준으로 사용하는 button, loading 등

### /hooks

- 페이지 곳곳에서 사용되는 공통 훅
- 특정 container 안에 넣어두기 애매한 것들

### /apis

- 각종 API 요청
- 페이지 또는 도메인 별 ts 파일

### /styles

**tailwind에 적용될 수 있는 지 체크하기**

- 스타일 시트 관련 공통 요소들

`global.scss`

- app/layout.tsx에서 import 하여 전체에 적용
- 웹폰트 선언 파일, 주로 쓰는 컬러값, CSS 리셋 등

`levels.scss`

- z-index 값 정리

`variable.scss`

- 그 외 CSS variable
- 컬러, 수치 정보 등

`animations.scss`

- @keyframes
- 키프레임 값을 한 곳에 모아두면 중복 사용을 줄일 수 있음
- 또한 키프레임들은 css 파일의 맨 마지막에 들어가야 제대로 작동하기 때문에 컴포넌트 css에서 관리하면 지저분해짐

### /types

- 각종 타입스크립트 타입 정의

### /utils

- 곳곳에서 사용하는 유틸성 함수 관리