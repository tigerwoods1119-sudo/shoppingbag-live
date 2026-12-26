# 쇼핑백라이브 주문 페이지 (GitHub Pages)

- 손님용 주소: https://tigerwoods1119-sudo.github.io/shoppingbag-live/
- 상품 데이터: `products.json` (544개)
- 사진: `images/` (327개 상품에 연결 — 스마트스토어 URL 283 + 실물 사진 44장)

## 상품 정보 고치기

1. `products.json`에서 해당 상품의 `price`(판매가), `soldOut`(true/false), `visible`(true/false), `image`(사진 경로)를 고칩니다.
2. GitHub에서 Commit(저장)합니다.
3. 손님 화면은 열 때마다·화면으로 돌아올 때마다·1분마다 `products.json`을 새로 불러오므로, 저장 후 곧바로 최신 가격·품절이 반영됩니다.

## 상품 항목 형식

    {"id":472,"barcode":"8809787160981","name":"핸드크림","price":2000,"stock":null,"visible":true,"soldOut":false,"image":"./images/8809787160981.jpg"}

- `stock`: `null`이면 재고 미관리(무제한)
- `soldOut`: `true`면 손님 화면에 품절 표시
- 입고가(원가)는 공개 파일에 넣지 않습니다.

## 주문 저장 API (나중에 연결)

`index.html` 맨 위 `window.ORDER_API_URL`에 Firebase/Supabase/Apps Script 주소를 넣으면
`주문 접수하기` 버튼이 나타나고 주문 JSON이 그 주소로 POST됩니다.
비어 있으면 손님은 장바구니 → `주문서 복사하기` → 카톡·문자로 보내기로 주문합니다.
