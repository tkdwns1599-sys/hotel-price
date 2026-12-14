# 내 카드 기준 호텔 진짜 결제가 — 공개 배포 순서

이 폴더는 `index.html` 파일 하나로 된 사이트예요. 데이터베이스(Supabase)나 로그인이 필요 없어서
책 2편의 도구 중 **GitHub + Vercel**만 있으면 공개할 수 있어요.

## 1. GitHub에 올리기 (10분)

1. https://github.com 에 가입하고 로그인해요.
2. 오른쪽 위 `+` → `New repository`를 눌러요.
3. Repository name에 `hotel-price`를 넣고, Public을 고른 뒤 `Create repository`를 눌러요.
4. 다음 화면에서 `uploading an existing file`을 눌러요.
5. 이 폴더의 `index.html`을 끌어다 놓고 `Commit changes`를 눌러요.

## 2. Vercel로 공개하기 (5분)

1. https://vercel.com 에 GitHub 계정으로 가입해요.
2. `Add New…` → `Project`를 눌러요.
3. 목록에서 `hotel-price` 옆 `Import`를 눌러요.
4. 설정은 건드리지 말고 `Deploy`를 눌러요.
5. 1분쯤 지나면 `https://hotel-price-xxxx.vercel.app` 같은 주소가 생겨요. 이게 공개 주소예요.

## 3. (선택) 내 도메인 연결

1. 가비아 등에서 도메인을 사요. 보통 1년에 1~2만 원대예요.
2. Vercel 프로젝트 → `Settings` → `Domains`에 도메인을 넣어요.
3. Vercel이 보여주는 값을 도메인 구입처의 DNS 설정에 그대로 넣어요.

## 4. 수정할 때

GitHub에서 `index.html`을 새 파일로 다시 올리면 Vercel이 1분 안에 자동으로 바꿔줘요.

## 매달 할 일

- 카드사 할인 정보 확인: 대부분 월말·분기말에 끝나요.
- `index.html` 안의 `PROMOS` 목록과 상단의 "확인 기준" 날짜를 고쳐요.
- 이 작업은 Claude에게 "이번 달 할인 정보로 업데이트해줘"라고 하면 돼요.
