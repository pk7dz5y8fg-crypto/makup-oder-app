# ÉCLAT BEAUTY — 화장품 주문 앱

브라우저에서 바로 열리는 단일 HTML 기반 화장품 주문 앱입니다.

## 주요 기능
- 파운데이션, 마스카라, 블러셔, 쉐딩, 립스틱, 아이섀도우 상품
- 카테고리별 상품 필터
- 장바구니 및 상품 수량 변경
- 주문자 이름·연락처·배송 주소를 입력하는 주문 접수
- 관리자 주문 내역 및 주문 상태 관리
- 관리자 상품 등록·수정·삭제 및 재고 관리

## 실행
`index.html`을 브라우저에서 열면 됩니다.

## GitHub Pages 배포
저장소의 **Settings → Pages → Build and deployment → Source**에서 **GitHub Actions**를 선택하세요. 이후 `main` 브랜치에 변경 사항이 올라오면 `.github/workflows/pages.yml`이 자동으로 정적 사이트를 배포합니다.

예상 주소: https://pk7dz5y8fg-crypto.github.io/makup-oder-app/

## 데이터 저장 안내
이 버전은 학습 및 시연용 정적 웹 앱입니다. 주문·재고 데이터는 현재 브라우저의 localStorage에 저장되므로 다른 기기와 자동으로 공유되지 않습니다. 로그인 및 결제 기능, 서버 데이터베이스 연동은 포함하지 않습니다.
