# Phase 2: 미교체 이미지 6개 — 생성 프롬프트

> Phase 1 (제품 사진 7개)은 완료됨. 아래는 아직 Keeper 브랜딩이 남아있는 6개 이미지.
> 모두 앱 UI / 일러스트 계열이라 텍스트 정확도가 중요함.

---

## 미교체 이미지 현황

| # | 파일명 | 현재 상태 | 출력 사이즈 | 용도 |
|---|--------|----------|------------|------|
| 1 | `define1_phone.png` | keeper 앱 UI (카페/헬스장 4분할) | 800×1000 | QHD 400만 화소 피처 카드 |
| 2 | `define3_phone.png` | keeper 앱 메인 화면 | 800×1000 | 전용 앱 피처 카드 |
| 3 | `define4_phone.png` | keeper 영상 클립 재생 UI | 1056×800 | 영상 전송 피처 카드 |
| 4 | `promotion_card.png` | keeper 오렌지 프로모션 배너 전체 | 1200×1600 | CTA 섹션 폰 목업 (세로형) |
| 5 | `insurance_card1.png` | keeper+한화비전 경비모드 UI | 1056×1120 | 자동 경비모드 혜택 카드 |
| 6 | `insurance_card2_251208.png` | keeper+Carrot 보험 혜택 | 1056×1120 | 안심케어 보험 혜택 카드 |

---

## 공통 스타일 가이드

- **브랜드 액센트**: 블루 `#1e40af` (KT 기본)
- **폰 베젤**: 모던 블랙, 라운드 코너, 얇은 베젤
- **한국어 텍스트**: 필요 시 포함하되, 잘못 생성될 경우 텍스트 없이 UI만
- **로고/브랜드명**: "keeper", "한화비전", "Hanwha", "Carrot" 절대 없음
- **배경**: 깨끗한 흰색 또는 연한 색상

---

## 1. `define1_phone.png` — QHD 400만 화소

**원본 참조**: `reference-originals/define1_phone.png`
**원본 내용**: 스마트폰에 CCTV 앱 화면 — 카페, 헬스장, 사무실 등 여러 매장의 실시간 CCTV 영상이 세로 그리드로 표시
**출력 사이즈**: 800 × 1000px (4:5 세로형)

```
A sleek modern smartphone mockup displayed on a clean white background, showing a CCTV security camera monitoring application on its screen. The phone has thin black bezels with rounded corners. On the screen, a vertical scrolling feed displays three live camera views stacked vertically: the top view shows a bright, modern cafe interior with wooden tables, an espresso machine, and warm lighting; the middle view shows a gym interior with exercise equipment and mirrors; the bottom view shows a clean office space with desks and monitors. Each camera feed has crisp, sharp QHD-quality imagery with vivid colors and fine detail. A small blue status bar at the top of the app indicates "Live" with a blue dot. The app has a minimal white UI with a blue (#1e40af) accent color. No text, no logos, no brand names anywhere. The phone casts a very subtle drop shadow. Portrait composition, 4:5 aspect ratio (800x1000 pixels). Professional app showcase photography with clean, editorial feel.
```

**검수**:
- [ ] 3개 이상의 CCTV 라이브 뷰가 표시
- [ ] 선명한 고화질 (QHD 느낌)
- [ ] 블루 액센트 (#1e40af)
- [ ] keeper/한화 텍스트 없음

---

## 2. `define3_phone.png` — 전용 앱

**원본 참조**: `reference-originals/define3_phone.png`
**원본 내용**: 스마트폰에 Keeper 앱 메인 화면 — 오렌지 헤더에 매장명, 서비스 아이콘 그리드, 공지사항 카드
**출력 사이즈**: 800 × 1000px (4:5 세로형)

```
A modern smartphone mockup on a clean white background, displaying a professional CCTV management app home screen. The phone has thin black bezels and rounded corners. The app interface shows: at the top, a blue (#1e40af) gradient banner card with rounded corners displaying a location pin icon and a store address in white text; below the banner, a section with four square service menu icons arranged in a 2x2 grid — each icon is a rounded square with a soft pastel background and a simple line icon inside (camera icon, storage icon, settings gear icon, support headset icon); further below, a notification card with a rounded border showing a small announcement. The overall app design is minimal, clean, with generous white space and a blue (#1e40af) primary color scheme. The phone has a subtle shadow beneath it. No specific brand names or logos. Portrait composition, 4:5 aspect ratio (800x1000 pixels). Modern, premium app UI showcase style.
```

**검수**:
- [ ] 블루 (#1e40af) 헤더 배너
- [ ] 아이콘 그리드 (2x2 또는 1x4)
- [ ] 깔끔한 앱 레이아웃
- [ ] keeper/한화 텍스트 없음

---

## 3. `define4_phone.png` — 영상 클립 저장/전송

**원본 참조**: `reference-originals/define4_phone.png`
**원본 내용**: 스마트폰 화면에 카페 CCTV 영상 재생 + 타임라인 슬라이더(오렌지 클립 구간) + "영상 클립 저장 완료" 토스트
**출력 사이즈**: 1056 × 800px (약 4:3 가로형)

```
A smartphone mockup showing a CCTV video playback and clip-saving interface, displayed on a white background. The phone has thin black bezels and rounded corners, shown at a slight angle. On the screen: the upper portion shows a live camera feed of a bright, modern cafe interior with natural light streaming through large windows, wooden furniture and green plants visible; below the video feed, a clean playback interface with a date display and timestamp; at the bottom of the video area, a horizontal timeline scrubber bar with a blue (#1e40af) highlighted clip selection region between two draggable markers, with small time markings below; at the very bottom of the screen, a semi-transparent notification banner with rounded corners. The overall app UI uses blue (#1e40af) as the accent color instead of orange. No brand names or logos anywhere on the screen. The composition is slightly wider than tall, 4:3 aspect ratio (1056x800 pixels). Professional, clean tech product showcase style.
```

**검수**:
- [ ] 카페 CCTV 영상이 재생 중
- [ ] 블루 클립 구간 표시가 있는 타임라인
- [ ] 가로형 구도 (1056×800)
- [ ] keeper 텍스트 없음

---

## 4. `promotion_card.png` — CTA 프로모션 폰 목업

**원본 참조**: `reference-originals/promotion_card.png`
**원본 내용**: 오렌지 배경에 "설치비 없이, 딱 한 달만 써보고 결정하세요" + 스마트폰에 keeper 앱 + 하단 원형 배지
**출력 사이즈**: 1200 × 1600px (3:4 세로형)
**사용 컨텍스트**: CTA 섹션 우측에 세로로 표시 (max-width 350px). 실제 코드에서는 brand.colors.primary 배경색 위에 올라가므로, **투명 또는 흰색 배경에 폰만** 있으면 됩니다.

```
A floating modern smartphone displayed vertically against a transparent or pure white background, showing a professional CCTV security monitoring dashboard app. The phone has slim black bezels with elegant rounded corners and a slight 3D perspective tilt to the right. On the screen: a blue (#1e40af) status bar at the top, below it a clean white dashboard showing a 2x2 grid of four live security camera feeds — a cafe, a retail store entrance, a parking area, and an office hallway — each feed in a rounded card with a small "Live" indicator. Below the camera grid, a large blue (#1e40af) circular button labeled with a shield icon. The phone casts a soft, realistic drop shadow suggesting it is floating. A small circular badge icon with a blue checkmark floats near the bottom-right corner of the phone. No brand names or logos. The overall style is premium, modern, and trustworthy. Portrait composition, 3:4 aspect ratio (1200x1600 pixels). Clean promotional tech photography with depth.
```

**검수**:
- [ ] 세로형 폰 목업이 중심
- [ ] 블루 (#1e40af) 대시보드 앱
- [ ] 4개 라이브 카메라 피드
- [ ] 배경이 깨끗 (투명 or 흰색)
- [ ] keeper 텍스트 없음

---

## 5. `insurance_card1.png` — 자동 경비모드

**원본 참조**: `reference-originals/insurance_card1.png`
**원본 내용**: 연살구색 배경, 상단 푸시알림("한화비전 문열림 감지"), 하단 스마트폰에 "경비 설정" 앱 (원형 프로그레스 링 "보안 시스템 작동중")
**출력 사이즈**: 1056 × 1120px (약 1:1)

```
A clean flat UI illustration on a soft light blue (#EBF3FF) background. At the top of the image, a push notification card with a white background and rounded corners, featuring: a small blue (#1e40af) shield icon on the left, a bold notification title, and a smaller gray subtext line below. A small downward-pointing triangle connects the notification to the phone below. In the lower portion, a smartphone screen (with thin bezels and rounded corners) displays a security guard mode interface: at the center, a large circular progress ring rendered in gradient blue tones (from light sky blue to deep blue #1e40af) with a glowing effect, containing centered text inside the ring; at the bottom of the phone screen, three tab buttons in a row with small icons (a lock icon, a clock icon, and an X icon). The overall design style is modern, flat, minimal with soft shadows and rounded elements. Color palette: light blue background, white cards, blue (#1e40af) accents. No brand names, no Korean text needed — keep it visual only. Square-ish composition, approximately 1:1 aspect ratio (1056x1120 pixels).
```

**검수**:
- [ ] 연한 블루 배경 (#EBF3FF 또는 유사)
- [ ] 상단 푸시 알림 카드 + 하단 폰 화면
- [ ] 원형 프로그레스 링 (블루 그라디언트)
- [ ] keeper/한화 텍스트 없음

---

## 6. `insurance_card2_251208.png` — 안심케어 보험

**원본 참조**: `reference-originals/insurance_card2_251208.png`
**원본 내용**: 연살구색 배경, "keeper" + "한화손해보험 Carrot" 로고, 3개 혜택 카드 (수리/개인정보/사고 보장)
**출력 사이즈**: 1056 × 1120px (약 1:1)

```
A clean flat UI illustration on a soft light blue (#EBF3FF) background showing an insurance benefits overview. At the top, two rounded pill-shaped badges side by side on a white banner: the left badge is blue (#1e40af) with a white shield icon, and the right badge is white with a gray border showing a small heart or plus icon. Below the badges, three horizontal white benefit cards are stacked vertically with comfortable spacing between them. Each card has generous padding, rounded corners (16px radius), and a subtle shadow. Card details: First card has an orange wrench icon in a light orange circle on the left, with two lines of dark text placeholder to the right. Second card has a blue person-with-shield icon in a light blue circle, with text to the right. Third card has a teal medical-cross-shield icon in a light teal circle, with text to the right. The cards float on the light blue background with soft depth. The overall style is modern, friendly, minimal flat design with a calming blue color palette. No specific brand names or Korean text — purely visual icons and layout. Square-ish composition, approximately 1:1 aspect ratio (1056x1120 pixels).
```

**검수**:
- [ ] 연한 블루 배경
- [ ] 상단에 2개 배지 (블루 + 화이트)
- [ ] 3개 혜택 카드 (각각 다른 색 아이콘)
- [ ] keeper/Carrot 텍스트 없음

---

## 생성 후 처리

1. 생성된 이미지를 `output/` 폴더에 **원본 파일명과 동일하게** 저장
2. 사이즈가 다르면 Pillow LANCZOS로 리사이즈/크롭
3. `cctv-platform/public/images/landing/`에 복사하여 덮어쓰기
4. `npm run dev`로 육안 확인

```bash
# 사이즈 조정 예시 (Python)
from PIL import Image
img = Image.open("output/define1_phone.png")
img = img.resize((800, 1000), Image.LANCZOS)
img.save("output/define1_phone.png")
```
