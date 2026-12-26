# 쇼핑백라이브 주문 페이지 (GitHub Pages + Supabase 실시간 DB)

- 손님용 주소: https://tigerwoods1119-sudo.github.io/shoppingbag-live/
- 관리자 전용 주소: https://tigerwoods1119-sudo.github.io/shoppingbag-live/admin.html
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
- 목록 순서: **최근에 노출(체크)한 상품이 맨 위** — `updated_at` 내림차순, 같으면 `id` 오름차순
  (관리자 화면에서 상품 노출을 켜면 `admin_save_product`가 `updated_at = now()`를 갱신).
- 이 페이지에는 관리자 진입(로고 5회 터치 · `#admin` · `?admin=1`)이 없습니다. 관리자 화면은 `admin.html`에서만.

## 관리자 (`admin.html` — 검색엔진 noindex, nofollow)
- 입장: `admin.html` → 관리자 비밀번호 입력 (기본 `1234` — **꼭 바꿔 주세요**)
  - **`이 기기에서 자동 로그인`**(기본 켜짐)을 체크하고 로그인하면, 다음부터는 비밀번호 창 없이 바로 관리자 화면이 열립니다.
  - 상단 **`로그아웃 (자동 로그인 해제)`** → 저장된 비밀번호 삭제 + 로그인 화면.
  - 상단 **`손님 화면 보기 ↗`** → 손님 페이지를 새 탭으로 엽니다 (관리자 탭은 그대로 유지 → 탭 전환으로 바로 복귀).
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
- `index.html` — 손님 주문 페이지 (v6.3, Supabase 연결 · 관리자 진입 없음)
- `admin.html` — 관리자 전용 페이지 (v7, 로그인 + 이 기기 자동 로그인 · 상품/주문/설정)
- `products.json` — 상품 544개 백업 데이터 (Supabase 장애 시 자동 대체)
- `images/` — 실물 사진 43장
