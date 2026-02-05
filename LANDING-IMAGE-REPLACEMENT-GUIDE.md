# Landing Page 이미지 교체 가이드

> **목적**: Keeper(한화비전) 브랜드 이미지를 Ghost Direct 자체 이미지로 교체
> **생성 도구**: Gemini Nano Banana Pro / Gemini 2.5 Flash
> **프롬프트 작성 기준**: [Google 공식 Gemini 2.5 Flash 프롬프트 가이드](https://developers.googleblog.com/en/how-to-prompt-gemini-2-5-flash-image-generation-for-the-best-results/)

---

## 프롬프트 엔지니어링 원칙 (Gemini 공식 가이드 기반)

1. **서술형으로 장면을 묘사** — 키워드 나열 X, 내러티브 문단 O
2. **초구체적 디테일** — 카메라 앵글, 렌즈, 조명, 질감, 배경까지 명시
3. **포토리얼리스틱 = 사진작가처럼** — "85mm portrait lens", "soft three-point lighting", "shallow depth of field"
4. **제품 목업** — 표면/배경, 3점 조명, 45도 앵글, 포커스 포인트, 종횡비 명시
5. **반복 대화로 정제** — 첫 결과물에서 follow-up으로 미세 조정

---

## 교체 대상 총정리

### 분류 요약

| 분류 | 파일 수 | 설명 |
|------|---------|------|
| **🔴 필수 교체** (경쟁사 브랜딩) | 12개 | keeper/한화비전/Hanwha 로고가 포함된 이미지 |
| **🟢 유지 가능** (브랜딩 없음) | 3개 | 추상 일러스트/비교 사진으로 브랜드 무관 |
| **합계** | 15개 | 코드에서 참조되는 이미지 기준 |

---

## 🔴 필수 교체 이미지 (12개)

---

### 1. `top_background_251030.png`
**히어로 섹션 배경**

| 항목 | 값 |
|------|-----|
| **위치** | `HeroSection.tsx` line 69 |
| **용도** | 히어로 섹션 풀너비 배경 (opacity 40%, 다크 그라디언트 오버레이) |
| **원본 크기** | 3840 × 1280px |
| **출력 사이즈** | **3840 × 1280px** (4K 와이드, 3:1 비율) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/top_background_251030.png` |
| **교체 이유** | 카메라 본체에 "keeper" 로고 각인 |
| **원본 묘사** | 흰색 돔형 CCTV 카메라가 천장에 설치됨. 배경은 초록 나뭇잎이 보케로 흐릿하게 보이는 창가. 밝고 깨끗한 실내 환경. |

**Gemini 프롬프트:**
```
A professional commercial photograph of a modern white dome CCTV security camera mounted on a clean white ceiling, viewed from slightly below at a low angle. The camera has a sleek, minimalist design with a transparent dome cover revealing a dark lens assembly inside. Through a large window in the soft-focused background, lush green foliage creates a beautiful natural bokeh effect. The scene is lit with bright, natural daylight streaming through the window, giving the image a fresh, contemporary feel. The overall mood is clean, secure, and premium. Shot with a 35mm wide-angle lens, shallow depth of field focused on the camera, the background pleasantly blurred. Ultra-wide panoramic composition with 3:1 aspect ratio (3840x1280 pixels). No text, no logos, no brand names anywhere on the camera or in the scene. The camera body is pure matte white with no markings.
```

---

### 2. `banner_background.png`
**브랜드 신뢰 배너 배경**

| 항목 | 값 |
|------|-----|
| **위치** | `BrandTrustBanner.tsx` line 19 |
| **용도** | 다크 배너 배경 (opacity 30%, 그라디언트 오버레이 `#1A1A2E`) |
| **원본 크기** | 3840 × 921px |
| **출력 사이즈** | **3840 × 920px** (약 4:1 와이드) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/banner_background.png` |
| **교체 이유** | 카메라에 "keeper" 로고 |
| **원본 묘사** | 흰색 불릿형(원통형) 실외 CCTV 카메라가 건물 외벽에 설치됨. 배경에 초록 나뭇잎 보케. 자연광 환경. |

**Gemini 프롬프트:**
```
A professional commercial photograph of a modern white bullet-style outdoor CCTV security camera mounted on a light gray building wall with a sturdy metal mounting bracket. The camera is cylindrical with a clean, industrial design — no logos, no text, no brand markings anywhere on the body. Behind the camera, out of focus, lush green trees and foliage create a soft, natural bokeh backdrop. The lighting is bright and natural, suggesting a clear daytime setting. The composition emphasizes the camera's solid, weather-resistant build quality. Shot with an 85mm lens, f/2.8 aperture for a pleasing shallow depth of field that isolates the camera from the background. Ultra-wide panoramic format, approximately 4:1 aspect ratio (3840x920 pixels). The overall tone is professional, trustworthy, and premium.
```

---

### 3. `price_cctv.png`
**가격 섹션 — CCTV 제품 카드**

| 항목 | 값 |
|------|-----|
| **위치** | `PricingSection.tsx` line 40 |
| **용도** | 제품 카드 이미지 (max-width 180px, 1:1 비율) |
| **원본 크기** | 655 × 764px |
| **출력 사이즈** | **800 × 800px** (1:1 정사각) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/price_cctv.png` |
| **교체 이유** | 카메라와 NVR 본체에 "keeper" 로고 다수 |
| **원본 묘사** | 어두운 스튜디오 배경. 검은 NVR(녹화기) 위에 흰색 돔 카메라와 흰색 불릿 카메라가 함께 놓여 있음. 무드 있는 따뜻한 스튜디오 조명. |

**Gemini 프롬프트:**
```
A professional product photography shot of a CCTV security camera set displayed in a dark studio environment. Two white security cameras sit on top of a sleek black NVR (Network Video Recorder) box: one is a dome camera with a transparent hemisphere cover showing the lens, and the other is a bullet camera with a cylindrical body angled upward on a mounting bracket. The NVR is a slim, rectangular black device with small LED indicator lights on the front panel. The scene is lit with warm, dramatic studio lighting from the upper left, creating soft shadows and gentle highlights that give the products a premium, high-end feel. The background is very dark, almost black, with subtle warm amber reflections. All devices are completely unbranded — no logos, no text, no markings. The composition is centered, shot with a 50mm macro lens at f/4 for sharp detail across all three products. Square 1:1 aspect ratio (800x800 pixels). Dark, moody product photography aesthetic.
```

---

### 4. `price_storage.png`
**가격 섹션 — NVR 저장장치 카드**

| 항목 | 값 |
|------|-----|
| **위치** | `PricingSection.tsx` line 54 |
| **용도** | 제품 카드 이미지 (max-width 180px, 1:1 비율) |
| **원본 크기** | 655 × 764px |
| **출력 사이즈** | **800 × 800px** (1:1 정사각) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/price_storage.png` |
| **교체 이유** | NVR 전면에 "keeper" 로고 |
| **원본 묘사** | 흰색 선반 위에 검은 NVR 장치가 놓여 있음. 뒤로 비 오는 유리창과 나무가 보이는 밝은 자연광. 미니멀하고 깔끔한 구도. |

**Gemini 프롬프트:**
```
A clean, minimalist product photograph of a sleek black NVR (Network Video Recorder) device sitting on a white shelf or ledge. The NVR is a slim, flat rectangular box with a matte black finish, subtle ventilation grilles on top, small LED status lights, and two USB ports visible on the front panel. Behind the device, through a rain-speckled window, out-of-focus green trees and foliage are visible, creating a soft, atmospheric bokeh background. Natural daylight illuminates the scene from behind, giving the NVR a gentle rim light effect. The composition is centered and calm, emphasizing the device's understated, modern industrial design. No logos, no text, no brand markings on the device. Shot with a 50mm lens, f/2.8, with the focus sharply on the NVR while the rainy window background is pleasantly blurred. Square 1:1 aspect ratio (800x800 pixels). The mood is serene, modern, and professional.
```

---

### 5. `cctv_indoor.png`
**제품 특장점 — 고용량 저장장치 섹션 이미지**

| 항목 | 값 |
|------|-----|
| **위치** | `ProductFeaturesSection.tsx` line 101 |
| **용도** | 피처 카드 이미지 (max 400px, 1:1 정사각) |
| **원본 크기** | 1024 × 1024px |
| **출력 사이즈** | **1024 × 1024px** (1:1 정사각) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/cctv_indoor.png` |
| **교체 이유** | 카메라 본체에 "Hanwha" 로고 |
| **원본 묘사** | 흰색 돔형 CCTV 카메라 정면 클로즈업. 깨끗한 흰색 배경. 투명 돔 커버 안에 검은 렌즈 모듈과 IR LED가 보임. 전형적인 제품 컷. |

**Gemini 프롬프트:**
```
A professional product shot of a white dome CCTV security camera, viewed from the front at a slightly elevated angle. The camera has a clean, round white housing with a transparent polycarbonate dome cover. Inside the dome, a dark lens assembly with a small circular lens in the center and several IR LED illuminators arranged around it is clearly visible. The camera body is smooth matte white with fine horizontal ventilation lines along the bottom edge. The background is a pure, clean white, creating a high-key product photography look. The lighting is soft and even, using a three-point studio setup with fill lights to minimize harsh shadows while still showing the camera's three-dimensional form. No logos, no text, no brand markings anywhere on the camera. Shot with a 100mm macro lens at f/5.6 for razor-sharp detail. Square 1:1 aspect ratio (1024x1024 pixels). This is a clean e-commerce style product photograph.
```

---

### 6. `strength2.png`
**기술 강점 — 내구성 카드**

| 항목 | 값 |
|------|-----|
| **위치** | `TechStrengthsSection.tsx` line 58 |
| **용도** | 강점 카드 이미지 (16:9 비율) |
| **원본 크기** | 1056 × 469px |
| **출력 사이즈** | **1056 × 470px** (약 16:9, 또는 2.25:1) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/strength2.png` |
| **교체 이유** | 카메라에 "keeper" 로고 |
| **원본 묘사** | 흰색 불릿 CCTV 카메라 클로즈업, 빗물에 젖어 물방울이 맺혀 있음. 흑백 톤. 방수 내구성을 강조하는 이미지. |

**Gemini 프롬프트:**
```
A dramatic black-and-white close-up photograph of a white bullet-style outdoor CCTV security camera completely covered in rain droplets. Water beads are visible across the camera's cylindrical body and lens housing, emphasizing its weather-resistant, waterproof construction. The camera is mounted on a wall bracket, pointing slightly to the right. The background is blurred and dark, with rain visible in the atmosphere. The monochrome treatment gives the image a rugged, industrial feel that communicates durability and reliability. The lighting is moody and dramatic, with a single directional light source from the upper left creating highlights on the water droplets. No logos, no text, no brand markings on the camera body. Shot with a 100mm macro lens, shallow depth of field, wide cinematic aspect ratio approximately 2.25:1 (1056x470 pixels). The mood is powerful and resilient.
```

---

### 7. `compare_rental.png`
**비교표 — 렌탈 CCTV 아이콘**

| 항목 | 값 |
|------|-----|
| **위치** | `ComparisonTableSection.tsx` line 50 |
| **용도** | 비교 카드 헤더 작은 아이콘 (32 × 32px 표시, 원본은 더 큼) |
| **원본 크기** | 324 × 225px |
| **출력 사이즈** | **400 × 400px** (1:1, 작은 아이콘용) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/compare_rental.png` |
| **교체 이유** | 저품질 + 일반적인 검은색 돔 카메라 (우리 브랜드 느낌과 안 맞음) |
| **원본 묘사** | 검은색 저가 돔 카메라. 흰 배경. 저렴해 보이는 구형 디자인. |

**Gemini 프롬프트:**
```
A product photograph of a cheap-looking, old-fashioned black dome CCTV security camera on a plain white background. The camera has a dated, rounded plastic housing with a dark semi-transparent dome cover. It looks like a generic, budget surveillance camera you would find in a discount electronics store — slightly glossy black plastic, simple construction, no advanced features visible. The lighting is flat and basic, intentionally making the product look unremarkable and commoditized. No logos or text. Shot with even studio lighting, square 1:1 aspect ratio (400x400 pixels). The aesthetic should contrast with premium white cameras — this represents the "old way" of CCTV rental.
```

---

### 8. `define1_phone.png`
**제품 특장점 — QHD 400만 화소 섹션**

| 항목 | 값 |
|------|-----|
| **위치** | `ProductFeaturesSection.tsx` line 93 |
| **용도** | 피처 카드 이미지 (max 400px, 1:1) |
| **원본 크기** | 488 × 695px |
| **출력 사이즈** | **800 × 1000px** (4:5 세로형) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/define1_phone.png` |
| **교체 이유** | 스마트폰 화면에 "keeper" 앱 UI 표시 |
| **원본 묘사** | 스마트폰 목업 안에 CCTV 앱 화면. 카페, 헬스장 등 여러 매장의 실시간 CCTV 영상이 그리드로 표시됨. |

**⚠️ 권장: AI 생성보다 Figma/디자인 툴로 제작 권장** (UI 텍스트 정확도 문제)

**Gemini 프롬프트 (폴백용):**
```
A modern smartphone mockup showing a CCTV monitoring app on its screen. The phone has a black bezel with rounded corners, displayed at a slight 3D angle. On the screen, a clean mobile app interface shows a grid of four live camera feeds: a bright cafe interior with wooden tables and an espresso machine, a fitness gym with exercise equipment, a modern office space with desks, and a retail store entrance. Each camera feed has a small timestamp overlay. The app has a clean white header bar at the top. The phone floats on a pure white background with a very subtle drop shadow. No brand names, no logos on the phone or in the app. The UI style is minimal and modern with rounded corners. Vertical portrait composition, 4:5 aspect ratio (800x1000 pixels). Clean, professional app showcase aesthetic.
```

---

### 9. `define3_phone.png`
**제품 특장점 — 전용 앱 섹션**

| 항목 | 값 |
|------|-----|
| **위치** | `ProductFeaturesSection.tsx` line 118 |
| **용도** | 피처 카드 이미지 (max 400px, 1:1) |
| **원본 크기** | 532 × 709px |
| **출력 사이즈** | **800 × 1000px** (4:5 세로형) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/define3_phone.png` |
| **교체 이유** | "keeper" 앱 UI, 한국어 텍스트 포함 |
| **원본 묘사** | 스마트폰에 Keeper 앱 메인 화면. 오렌지색 헤더에 매장명, 서비스 아이콘 그리드, 공지사항 카드 등이 표시. |

**⚠️ 권장: Figma/디자인 툴로 제작 권장**

**Gemini 프롬프트 (폴백용):**
```
A modern smartphone mockup displaying a clean, professional CCTV management app home screen. The phone has thin black bezels and rounded corners, shown in a straight front-facing view. The app interface features: a blue-themed header banner showing a store location with an address, below it a row of four service menu icons in a grid layout (each icon is a rounded square with a simple line icon inside), and further below a notification card section. The overall app design is minimal, modern, with plenty of white space, rounded UI elements, and a blue accent color scheme. The phone is displayed on a clean white background with a subtle shadow. No specific brand names or logos visible. Vertical portrait composition, 4:5 aspect ratio (800x1000 pixels). Professional app UI showcase style.
```

---

### 10. `define4_phone.png`
**제품 특장점 — 영상 클립 저장/전송 섹션**

| 항목 | 값 |
|------|-----|
| **위치** | `ProductFeaturesSection.tsx` line 126 |
| **용도** | 피처 카드 이미지 (max 400px, 1:1) |
| **원본 크기** | 1056 × 800px |
| **출력 사이즈** | **1056 × 800px** (약 4:3) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/define4_phone.png` |
| **교체 이유** | 앱 UI에 오렌지색 keeper 브랜딩 요소 |
| **원본 묘사** | 스마트폰 화면에 CCTV 영상 재생 화면. 카페 실내 영상이 재생 중이고, 하단에 타임라인 슬라이더(오렌지색 클립 구간 표시)와 날짜/시간 정보. 하단 토스트 메시지 "영상 클립 저장이 완료되었습니다." |

**⚠️ 권장: Figma/디자인 툴로 제작 권장**

**Gemini 프롬프트 (폴백용):**
```
A smartphone mockup showing a CCTV video playback and clip-saving interface. The phone displays: at the top, a live camera feed of a bright, modern cafe interior with wooden chairs, tables, and large windows letting in natural light; in the middle area, a date stamp reading "2024.02.02" and a time indicator showing "15:19:38"; below the video, a timeline scrubber bar with a blue highlighted clip selection region bounded by two markers, with time markings at 14:55, 15:00, and 15:05; at the very bottom, a semi-transparent gray notification banner. The phone has rounded corners and thin black bezels. The overall aesthetic is clean and functional. No brand names or logos. Displayed on a white background, landscape-oriented composition, 4:3 aspect ratio (1056x800 pixels).
```

---

### 11. `promotion_card.png`
**프로모션 CTA 섹션**

| 항목 | 값 |
|------|-----|
| **위치** | `PromotionCTASection.tsx` line 52 |
| **용도** | CTA 섹션 우측 폰 목업 (9:16 세로형, max 350px) |
| **원본 크기** | 2160 × 961px |
| **출력 사이즈** | **800 × 1400px** (약 9:16 세로형) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/promotion_card.png` |
| **교체 이유** | 전체가 keeper 브랜딩 (오렌지 배경, keeper 앱 UI, keeper 로고) |
| **원본 묘사** | 오렌지 배경에 왼쪽 텍스트("설치비 없이, 딱 한 달만 써보고 결정하세요")와 오른쪽 스마트폰에 keeper 앱 메인 화면. 하단에 원형 배지 아이콘. |

**⚠️ 권장: Figma/디자인 툴로 제작이 가장 좋음. 아래는 AI 대체 프롬프트.**

**Gemini 프롬프트 (폴백용):**
```
A modern smartphone floating at a slight angle against a transparent or white background, displaying a professional CCTV security monitoring app. The phone screen shows a clean, minimal dashboard with: a blue-themed header with a store name, a grid of four security camera live feeds showing various commercial spaces (cafe, office, store, warehouse), status indicators showing "all cameras online," and navigation icons at the bottom. The phone is a modern design with thin bezels and rounded corners. A small circular badge icon floats near the bottom-right of the phone showing a blue shield with a checkmark. The phone casts a soft, subtle shadow. No brand names or logos anywhere. Vertical portrait composition, approximately 9:16 aspect ratio (800x1400 pixels). Clean, modern tech promotional aesthetic with the phone as the hero element.
```

---

### 12. `insurance_card1.png`
**지원 혜택 — 자동 경비모드 카드**

| 항목 | 값 |
|------|-----|
| **위치** | `SupportBenefitsSection.tsx` line 38 |
| **용도** | 혜택 카드 이미지 (16:10 비율) |
| **원본 크기** | 1056 × 1121px |
| **출력 사이즈** | **1056 × 1120px** (약 1:1, 실사용 16:10) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/insurance_card1.png` |
| **교체 이유** | "한화비전" 텍스트, "k" 로고, keeper 브랜딩 전반 |
| **원본 묘사** | 연살구색 배경. 상단에 푸시 알림 카드("한화비전 문열림 감지 — 문열림이 감지되었어요. 녹화된 영상을 확인해보세요."), 하단에 스마트폰 화면에 "경비 설정" 앱 UI — 큰 원형 프로그레스 링에 "보안 시스템 작동중" 표시, 하단 탭에 "상시 경비 / 스케줄 경비 / 경비 해제". |

**⚠️ 권장: Figma/디자인 툴로 제작 권장 (UI + 한국어 텍스트 정확도)**

**Gemini 프롬프트 (폴백용):**
```
A modern app UI showcase illustration on a soft peach/salmon-colored background. At the top, a push notification card with rounded corners on a white background shows: a small blue shield icon on the left, followed by bold text reading "Door opening detected" with smaller gray subtext below. Below the notification, a smartphone screen displays a security guard mode interface featuring: a large circular progress ring in gradient blue tones with text in the center reading "Security System: Active", and three tab buttons at the bottom labeled with shield icons. The overall design aesthetic is clean, minimal, and modern with soft rounded corners throughout. The illustration uses a limited color palette of peach, white, and soft blue. No brand names or logos. Approximately 1:1 aspect ratio (1056x1120 pixels). The style is a flat UI illustration, not photorealistic.
```

---

### 13. `insurance_card2_251208.png`
**지원 혜택 — 안심케어 보험 카드**

| 항목 | 값 |
|------|-----|
| **위치** | `SupportBenefitsSection.tsx` line 61 |
| **용도** | 혜택 카드 이미지 (16:10 비율) |
| **원본 크기** | 1056 × 1120px |
| **출력 사이즈** | **1056 × 1120px** (약 1:1, 실사용 16:10) |
| **원본 파일** | `data/landing-reverse-keeper/keeper.ceo-security-1770289877696/images/insurance_card2_251208.png` |
| **교체 이유** | "keeper" 로고, "한화손해보험 Carrot" 파트너 로고 |
| **원본 묘사** | 연살구색 배경. 상단에 "keeper" + "한화손해보험 Carrot" 로고 배지. 아래에 3개 혜택 카드: 🔧 "매장비품 파손 수리 비용 (특약)", 👤🔒 "개인정보유출 피해 보장 (특약)", 🛡️ "영업 시 일어난 사고 보장". 각 카드에 아이콘. |

**⚠️ 권장: Figma/디자인 툴로 제작 권장 (한국어 텍스트 정확도)**

**Gemini 프롬프트 (폴백용):**
```
A clean UI illustration on a soft peach/salmon-colored background showcasing an insurance benefit package. At the top, two rounded pill-shaped badges side by side: one blue badge and one white badge (representing two partner companies, no specific text needed). Below the badges, three horizontal white cards stacked vertically with generous spacing between them. Each card has: a small circular icon on the left (first card: orange wrench icon, second card: blue person-with-lock icon, third card: teal shield-with-plus icon) followed by bold dark text describing a benefit. The cards have soft rounded corners and subtle shadows. The overall style is flat, modern, minimal UI design with a warm color palette of peach, white, orange, blue, and teal accents. No specific brand names or logos. Approximately 1:1 aspect ratio (1056x1120 pixels). Clean flat illustration style, not photorealistic.
```

---

## 🟢 유지 가능 이미지 (3개)

> 아래 이미지들은 경쟁사 브랜딩이 없어 그대로 사용 가능합니다.
> 다만, 품질 향상이나 브랜드 통일감을 위해 **선택적으로** 교체할 수 있습니다.

---

### A. `strength1.png` — 사이버 보안 (유지 가능 ✅)

| 항목 | 값 |
|------|-----|
| **위치** | `TechStrengthsSection.tsx` line 53 |
| **크기** | 1056 × 469px (16:9) |
| **묘사** | 3D 렌더링된 파란색 네온 자물쇠 아이콘이 유리 질감의 사각 버튼 위에 빛나고 있음. 추상적인 사이버 보안 일러스트. |
| **브랜딩** | 없음 — 추상 일러스트 |

---

### B. `strength3.png` — 영상 보정 (유지 가능 ✅)

| 항목 | 값 |
|------|-----|
| **위치** | `TechStrengthsSection.tsx` line 63 |
| **크기** | 1056 × 357px (약 3:1) |
| **묘사** | WDR(역광 보정) 전/후 비교 사진. 왼쪽은 역광으로 어두운 실내, 오른쪽은 보정 후 밝고 선명한 동일 장면. 천장 돔 카메라와 큰 창문이 보이는 실내. |
| **브랜딩** | 없음 — 순수 기술 비교 사진 |

---

### C. `strength4.png` — 영상 압축 (유지 가능 ✅)

| 항목 | 값 |
|------|-----|
| **위치** | `TechStrengthsSection.tsx` line 68 |
| **크기** | 1056 × 357px (약 3:1) |
| **묘사** | 좌/우 2분할 비교. 사무실 CCTV 영상(위)과 대역폭 사용량 그래프(아래). 왼쪽은 일반 모드, 오른쪽은 AI 압축 모드에서 객체 감지 녹색 박스가 표시되고 대역폭이 더 효율적. |
| **브랜딩** | 없음 — 기술 비교 스크린샷 |

---

## 제작 우선순위 추천

### Phase 1: AI 이미지 생성 (Gemini로 바로 가능)
> 순수 사진/일러스트 — 텍스트가 없거나 최소인 이미지

| 순위 | 파일 | 난이도 | 이유 |
|------|------|--------|------|
| 1 | `top_background_251030.png` | ⭐ 쉬움 | 단순 제품 사진, 배경으로만 사용(40% opacity) |
| 2 | `banner_background.png` | ⭐ 쉬움 | 단순 제품 사진, 배경으로만 사용(30% opacity) |
| 3 | `price_cctv.png` | ⭐⭐ 보통 | 스튜디오 제품 사진 |
| 4 | `price_storage.png` | ⭐⭐ 보통 | 스튜디오 제품 사진 |
| 5 | `cctv_indoor.png` | ⭐ 쉬움 | 흰배경 제품 컷 |
| 6 | `strength2.png` | ⭐⭐ 보통 | 빗물 맺힌 카메라 분위기 사진 |
| 7 | `compare_rental.png` | ⭐ 쉬움 | 작은 아이콘용 (32px 표시) |

### Phase 2: 디자인 툴 제작 권장 (Figma/Sketch)
> 앱 UI 목업 — 정확한 텍스트/레이아웃 필요

| 순위 | 파일 | 난이도 | 이유 |
|------|------|--------|------|
| 8 | `define1_phone.png` | ⭐⭐⭐ 어려움 | 스마트폰 + 4분할 CCTV 화면 |
| 9 | `define3_phone.png` | ⭐⭐⭐ 어려움 | 스마트폰 + 앱 메인 화면 UI |
| 10 | `define4_phone.png` | ⭐⭐⭐ 어려움 | 스마트폰 + 비디오 타임라인 UI |
| 11 | `promotion_card.png` | ⭐⭐⭐ 어려움 | 스마트폰 + 전체 앱 대시보드 |
| 12 | `insurance_card1.png` | ⭐⭐⭐ 어려움 | 푸시알림 + 앱 UI 일러스트 |
| 13 | `insurance_card2_251208.png` | ⭐⭐ 보통 | UI 카드 일러스트 (텍스트 비중 높음) |

---

## 색상 가이드 (브랜드별)

생성 시 accent color를 브랜드에 맞춰 조정해야 합니다.

| 브랜드 | Primary | 적용 포인트 |
|--------|---------|------------|
| **KT** | `#1e40af` (Blue) | 앱 UI 액센트, 배지, 버튼 |
| **LG U+** | `#E6007E` (Magenta) | 앱 UI 액센트, 배지, 버튼 |
| **SK** | `#E40046` (Red) | 앱 UI 액센트, 배지, 버튼 |

> 💡 **Tip**: Phase 1 이미지(제품 사진)는 브랜드 중립적이므로 1벌만 생성하면 됩니다.
> Phase 2 UI 목업만 브랜드별로 3벌 필요할 수 있습니다. (또는 브랜드 중립 UI로 1벌)

---

## 파일명 & 경로 규칙

- **저장 경로**: `public/images/landing/`
- **파일명**: 기존 파일명 그대로 덮어쓰기 (코드 수정 불필요)
- **포맷**: PNG (투명 배경 필요 시) 또는 WebP (성능 최적화)
- **최적화**: 배경 이미지(top_background, banner_background)는 WebP + quality 85%로 변환 시 용량 70% 절약 가능

---

## Sources

- [Google Gemini 2.5 Flash Image Generation Guide](https://developers.googleblog.com/en/how-to-prompt-gemini-2-5-flash-image-generation-for-the-best-results/)
- [Nano Banana Pro Prompting Tips](https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/)
- [Google Gemini App Image Generation Tips](https://blog.google/products-and-platforms/products/gemini/image-generation-prompting-tips/)
- [Vertex AI Image Prompt Guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/image/img-gen-prompt-guide)
