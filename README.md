# 쇼핑백라이브 주문 페이지 (GitHub Pages + Supabase 실시간 DB)

- 손님용 주소: https://tigerwoods1119-sudo.github.io/shoppingbag-live/
- Supabase 프로젝트 `shoppingbag-live` (서울 ap-northeast-2, Free plan)
  - 대시보드: https://supabase.com/dashboard/project/fwtdkszceklibgxdvcbd
  - 테이블: `products`(상품 544개) · `orders`(주문) · `settings`(설정)
- 상품 사진: `images/` (327개 상품에 연결 — 스마트스토어 URL 283 + 실물 사진 44장)

## 손님 화면
- 페이지를 열면 Supabase `products` 테이블에서 보이는 상품(`visible = true`)을 불러옵니다.
  (Supabase 연결이 안 되면 `products.json`으로 자동 대체)
- 상품을 담고 [내 정산서 보기] → [주문 접수하기] → DB `orders` 저장 + 주문번호 `YYYYMMDD-NNN` 발급.
- [주문서 복사하기]·[문자 앱으로 보내기] 보조 기능도 그대로 있습니다.
- 상품 가격·품절이 바뀌면 Realtime 구독 + 30초 자동 새로고침으로 손님 화면에 반영됩니다.

## 관리자
- 입장: 상단 로고 **5회 터치** → 비밀번호 입력 (기본 `1234` — **꼭 바꿔 주세요**)
  - 주소 끝에 `#admin`을 붙여도 인증 창이 열립니다 (비밀번호는 그대로 필요).
- **상품 관리**: 가격·품절·노출·사진·추가·삭제 → Supabase에 즉시 저장 → 손님 화면에 반영
- **주문/정산 내역**: 손님 주문이 자동 표시 → [입금확인 처리] 클릭 시 DB에 저장 (30초마다 자동 새로고침)
- **설정**: 상점 이름·안내 문구·택배비·무료배송 기준·입금 계좌·관리자 비밀번호

## 보안 (Supabase RLS)
- anon 키로는 `orders`·`settings`(adminPin 포함)를 직접 조회·수정·삭제할 수 없습니다.
- 주문은 `submit_order` RPC로만 접수 — 서버(DB)가 실제 상품 `price`·`sold_out`·배송비로 합계를 재계산 후 저장.
- 관리자 기능은 `admin_*` RPC + PIN 검증(다르면 예외).
- `products`는 `visible = true` 상품만 SELECT 허용. 입고가(원가) 필드는 없습니다.

## 가격 고치기 (SQL 예시 — Supabase SQL Editor)
```
update public.products set price = 2500, sold_out = false where id = 472;
```
(또는 관리자 화면 → 상품 관리 → 사진/수정)

## 파일
- `index.html` — 주문 페이지 (v6, Supabase 연결)
- `products.json` — 상품 544개 백업 데이터 (Supabase 장애 시 자동 대체)
- `images/` — 실물 사진 43장
