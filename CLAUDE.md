# CLAUDE.md — nano-banana-bulk

## 프로젝트 목적

Ghost Direct CCTV 랜딩페이지(`cctv-platform` 레포)에서 사용 중인 **Keeper(한화비전) 브랜드 이미지**를 **브랜드 중립적 자체 이미지**로 교체하기 위한 AI 이미지 생성 작업 리포지토리.

**생성 도구**: Google Gemini (Nano Banana Pro / 2.5 Flash) 이미지 생성
**최종 목적지**: `cctv-platform/public/images/landing/` 에 동일 파일명으로 덮어쓰기

---

## 디렉토리 구조

```
nano-banana-bulk/
├── CLAUDE.md                          # 이 파일 (작업 지시서)
├── LANDING-IMAGE-REPLACEMENT-GUIDE.md # 상세 이미지 교체 가이드 (프롬프트 포함)
├── reference-originals/               # 원본 Keeper 이미지 (교체 대상)
│   ├── top_background_251030.png
│   ├── banner_background.png
│   ├── price_cctv.png
│   ├── price_storage.png
│   ├── cctv_indoor.png
│   ├── strength2.png
│   ├── compare_rental.png
│   ├── define1_phone.png
│   ├── define3_phone.png
│   ├── define4_phone.png
│   ├── promotion_card.png
│   ├── insurance_card1.png
│   ├── insurance_card2_251208.png
│   └── ... (유지 가능 이미지 포함)
├── output/                            # 생성된 이미지 저장 (동일 파일명으로)
│   └── (여기에 생성 결과물 저장)
└── prompts/                           # 실제 사용한 프롬프트 기록
    └── (파일별 프롬프트 로그)
```

---

## 작업 순서 (반드시 이 순서를 따를 것)

### Phase 1: AI 이미지 생성 (순수 사진 — Gemini로 직접 생성)

아래 7개 이미지는 텍스트/UI가 없는 순수 제품 사진이므로 Gemini 이미지 생성으로 충분합니다.
**우선순위 순서대로 작업하세요.**

| # | 파일명 | 용도 | 출력 사이즈 | 난이도 |
|---|--------|------|------------|--------|
| 1 | `top_background_251030.png` | Hero 배경 (40% opacity) | 3840×1280 | 쉬움 |
| 2 | `banner_background.png` | 브랜드신뢰 배경 (30% opacity) | 3840×920 | 쉬움 |
| 3 | `cctv_indoor.png` | 돔 카메라 제품컷 | 1024×1024 | 쉬움 |
| 4 | `compare_rental.png` | 구형 카메라 아이콘 | 400×400 | 쉬움 |
| 5 | `price_cctv.png` | 카메라+NVR 세트 | 800×800 | 보통 |
| 6 | `price_storage.png` | NVR 단독 | 800×800 | 보통 |
| 7 | `strength2.png` | 빗물 맺힌 카메라 | 1056×470 | 보통 |

### Phase 2: 디자인 제작 (앱 UI 목업 — Figma 권장, Gemini 폴백)

아래 6개는 앱 UI 스크린샷/목업이 포함되어 있어 텍스트 정확도가 중요합니다.
**Figma/Sketch로 제작하는 것이 최선**이며, Gemini는 폴백 옵션입니다.

| # | 파일명 | 용도 | 출력 사이즈 | 난이도 |
|---|--------|------|------------|--------|
| 8 | `define1_phone.png` | QHD 화질 폰 목업 | 800×1000 | 어려움 |
| 9 | `define3_phone.png` | 전용 앱 폰 목업 | 800×1000 | 어려움 |
| 10 | `define4_phone.png` | 영상 클립 UI | 1056×800 | 어려움 |
| 11 | `promotion_card.png` | CTA 폰 목업 | 800×1400 | 어려움 |
| 12 | `insurance_card1.png` | 경비모드 UI 일러스트 | 1056×1120 | 어려움 |
| 13 | `insurance_card2_251208.png` | 보험 혜택 UI 일러스트 | 1056×1120 | 보통 |

---

## 각 이미지별 상세 지시

### 1. `top_background_251030.png` — Hero 배경

**원본 확인**: `reference-originals/top_background_251030.png`
- 흰색 돔 CCTV 카메라가 천장에 설치, 배경에 초록 나뭇잎 보케
- 문제: 카메라에 "keeper" 로고 각인

**출력 사양**: 3840 × 1280px, PNG, 3:1 와이드 파노라마
**사용 컨텍스트**: 히어로 배경으로 40% opacity + 어두운 그라디언트 오버레이 위에 깔림 → 디테일보다 **분위기가 중요**

**Gemini 프롬프트**:
```
A professional commercial photograph of a modern white dome CCTV security camera mounted on a clean white ceiling, viewed from slightly below at a low angle. The camera has a sleek, minimalist design with a transparent dome cover revealing a dark lens assembly inside. Through a large window in the soft-focused background, lush green foliage creates a beautiful natural bokeh effect. The scene is lit with bright, natural daylight streaming through the window, giving the image a fresh, contemporary feel. The overall mood is clean, secure, and premium. Shot with a 35mm wide-angle lens, shallow depth of field focused on the camera, the background pleasantly blurred. Ultra-wide panoramic composition with 3:1 aspect ratio (3840x1280 pixels). No text, no logos, no brand names anywhere on the camera or in the scene. The camera body is pure matte white with no markings.
```

**검수 기준**:
- [ ] 카메라에 로고/텍스트 없음
- [ ] 3840×1280 사이즈
- [ ] 밝고 깨끗한 분위기 (어두워도 OK — 오버레이가 씌워짐)
- [ ] CCTV 카메라가 주 피사체로 인식 가능

---

### 2. `banner_background.png` — 브랜드 신뢰 배경

**원본 확인**: `reference-originals/banner_background.png`
- 흰색 불릿형 실외 CCTV가 건물 벽면에 설치, 초록 배경 보케
- 문제: "keeper" 로고

**출력 사양**: 3840 × 920px, PNG, 약 4:1 와이드
**사용 컨텍스트**: 다크 배너(#1A1A2E) 위 30% opacity 배경 → **분위기만 전달하면 충분**

**Gemini 프롬프트**:
```
A professional commercial photograph of a modern white bullet-style outdoor CCTV security camera mounted on a light gray building wall with a sturdy metal mounting bracket. The camera is cylindrical with a clean, industrial design — no logos, no text, no brand markings anywhere on the body. Behind the camera, out of focus, lush green trees and foliage create a soft, natural bokeh backdrop. The lighting is bright and natural, suggesting a clear daytime setting. The composition emphasizes the camera's solid, weather-resistant build quality. Shot with an 85mm lens, f/2.8 aperture for a pleasing shallow depth of field that isolates the camera from the background. Ultra-wide panoramic format, approximately 4:1 aspect ratio (3840x920 pixels). The overall tone is professional, trustworthy, and premium.
```

**검수 기준**:
- [ ] 카메라에 로고/텍스트 없음
- [ ] 3840×920 사이즈
- [ ] 실외 환경 (자연광, 녹색 배경)

---

### 3. `cctv_indoor.png` — 돔 카메라 제품컷

**원본 확인**: `reference-originals/cctv_indoor.png`
- 흰색 돔 카메라 정면 클로즈업, 깨끗한 흰 배경
- 문제: "Hanwha" 로고

**출력 사양**: 1024 × 1024px, PNG, 1:1 정사각
**사용 컨텍스트**: "고용량 저장장치" 피처 카드 이미지 (max 400px 표시)

**Gemini 프롬프트**:
```
A professional product shot of a white dome CCTV security camera, viewed from the front at a slightly elevated angle. The camera has a clean, round white housing with a transparent polycarbonate dome cover. Inside the dome, a dark lens assembly with a small circular lens in the center and several IR LED illuminators arranged around it is clearly visible. The camera body is smooth matte white with fine horizontal ventilation lines along the bottom edge. The background is a pure, clean white, creating a high-key product photography look. The lighting is soft and even, using a three-point studio setup with fill lights to minimize harsh shadows while still showing the camera's three-dimensional form. No logos, no text, no brand markings anywhere on the camera. Shot with a 100mm macro lens at f/5.6 for razor-sharp detail. Square 1:1 aspect ratio (1024x1024 pixels). This is a clean e-commerce style product photograph.
```

**검수 기준**:
- [ ] 로고 없는 깨끗한 흰색 돔 카메라
- [ ] 1024×1024 사이즈
- [ ] 흰색 배경, 제품이 중앙 배치
- [ ] IR LED와 렌즈가 돔 안에 보임

---

### 4. `compare_rental.png` — 구형 카메라 아이콘

**원본 확인**: `reference-originals/compare_rental.png`
- 검은색 저가 돔 카메라, 32px 아이콘 크기로 표시됨
- 문제: 저품질, 브랜드 느낌과 안 맞음

**출력 사양**: 400 × 400px, PNG, 1:1 정사각
**사용 컨텍스트**: 비교표 "렌탈 CCTV" 카드 헤더 아이콘 (32×32 표시) — 작게 보이므로 디테일 덜 중요

**Gemini 프롬프트**:
```
A product photograph of a cheap-looking, old-fashioned black dome CCTV security camera on a plain white background. The camera has a dated, rounded plastic housing with a dark semi-transparent dome cover. It looks like a generic, budget surveillance camera you would find in a discount electronics store — slightly glossy black plastic, simple construction, no advanced features visible. The lighting is flat and basic, intentionally making the product look unremarkable and commoditized. No logos or text. Shot with even studio lighting, square 1:1 aspect ratio (400x400 pixels). The aesthetic should contrast with premium white cameras — this represents the "old way" of CCTV rental.
```

**검수 기준**:
- [ ] 검은색/구형 느낌의 돔 카메라
- [ ] 400×400 사이즈
- [ ] 흰색 배경
- [ ] "저렴해 보이는" 인상 (프리미엄 카메라와 대비용)

---

### 5. `price_cctv.png` — 카메라+NVR 제품 세트

**원본 확인**: `reference-originals/price_cctv.png`
- 어두운 스튜디오 배경, 검은 NVR 위에 흰색 돔+불릿 카메라
- 문제: 모든 장치에 "keeper" 로고

**출력 사양**: 800 × 800px, PNG, 1:1 정사각
**사용 컨텍스트**: 가격 섹션 제품 카드 (max 180px 표시)

**Gemini 프롬프트**:
```
A professional product photography shot of a CCTV security camera set displayed in a dark studio environment. Two white security cameras sit on top of a sleek black NVR (Network Video Recorder) box: one is a dome camera with a transparent hemisphere cover showing the lens, and the other is a bullet camera with a cylindrical body angled upward on a mounting bracket. The NVR is a slim, rectangular black device with small LED indicator lights on the front panel. The scene is lit with warm, dramatic studio lighting from the upper left, creating soft shadows and gentle highlights that give the products a premium, high-end feel. The background is very dark, almost black, with subtle warm amber reflections. All devices are completely unbranded — no logos, no text, no markings. The composition is centered, shot with a 50mm macro lens at f/4 for sharp detail across all three products. Square 1:1 aspect ratio (800x800 pixels). Dark, moody product photography aesthetic.
```

**검수 기준**:
- [ ] 돔 카메라 + 불릿 카메라 + NVR 3개 제품이 모두 보임
- [ ] 800×800 사이즈
- [ ] 어두운 스튜디오 배경
- [ ] 모든 장치에 로고/텍스트 없음
- [ ] 프리미엄 무드 조명

---

### 6. `price_storage.png` — NVR 저장장치

**원본 확인**: `reference-originals/price_storage.png`
- 흰 선반 위 검은 NVR, 비 오는 유리창 배경
- 문제: "keeper" 로고

**출력 사양**: 800 × 800px, PNG, 1:1 정사각
**사용 컨텍스트**: 가격 섹션 저장장치 카드 (max 180px 표시)

**Gemini 프롬프트**:
```
A clean, minimalist product photograph of a sleek black NVR (Network Video Recorder) device sitting on a white shelf or ledge. The NVR is a slim, flat rectangular box with a matte black finish, subtle ventilation grilles on top, small LED status lights, and two USB ports visible on the front panel. Behind the device, through a rain-speckled window, out-of-focus green trees and foliage are visible, creating a soft, atmospheric bokeh background. Natural daylight illuminates the scene from behind, giving the NVR a gentle rim light effect. The composition is centered and calm, emphasizing the device's understated, modern industrial design. No logos, no text, no brand markings on the device. Shot with a 50mm lens, f/2.8, with the focus sharply on the NVR while the rainy window background is pleasantly blurred. Square 1:1 aspect ratio (800x800 pixels). The mood is serene, modern, and professional.
```

**검수 기준**:
- [ ] 검은 NVR 장치 하나가 중앙
- [ ] 800×800 사이즈
- [ ] 밝은 자연광 + 비 오는 창문 배경 보케
- [ ] 로고/텍스트 없음

---

### 7. `strength2.png` — 내구성 (빗물 카메라)

**원본 확인**: `reference-originals/strength2.png`
- 흰색 불릿 카메라 클로즈업, 빗물 방울 맺힘, 흑백 톤
- 문제: "keeper" 로고

**출력 사양**: 1056 × 470px, PNG, 약 2.25:1 와이드
**사용 컨텍스트**: "튼튼한 내구성" 기술 강점 카드 이미지

**Gemini 프롬프트**:
```
A dramatic black-and-white close-up photograph of a white bullet-style outdoor CCTV security camera completely covered in rain droplets. Water beads are visible across the camera's cylindrical body and lens housing, emphasizing its weather-resistant, waterproof construction. The camera is mounted on a wall bracket, pointing slightly to the right. The background is blurred and dark, with rain visible in the atmosphere. The monochrome treatment gives the image a rugged, industrial feel that communicates durability and reliability. The lighting is moody and dramatic, with a single directional light source from the upper left creating highlights on the water droplets. No logos, no text, no brand markings on the camera body. Shot with a 100mm macro lens, shallow depth of field, wide cinematic aspect ratio approximately 2.25:1 (1056x470 pixels). The mood is powerful and resilient.
```

**검수 기준**:
- [ ] 빗물 맺힌 불릿 카메라 클로즈업
- [ ] 1056×470 사이즈 (와이드)
- [ ] 흑백 또는 모노톤 처리
- [ ] 로고 없음
- [ ] "방수/내구성" 느낌 전달

---

### 8~13: Phase 2 (앱 UI 목업)

> Phase 2 이미지들은 `LANDING-IMAGE-REPLACEMENT-GUIDE.md` 파일에 상세 프롬프트가 있습니다.
> **Figma로 제작하는 것이 최선**이지만, Gemini 폴백 프롬프트도 포함되어 있습니다.
>
> 핵심 요구사항:
> - 모든 UI에서 "keeper", "한화비전", "Hanwha", "Carrot" 텍스트 제거
> - 브랜드 액센트 색상은 **블루(#1e40af)**를 기본으로 (KT 기본 브랜드)
> - 한국어 텍스트가 필요한 경우 정확하게 표현해야 함
> - 스마트폰 베젤은 모던한 검정 라운드 디자인

---

## 작업 규칙

### 파일명 규칙
- **반드시 원본과 동일한 파일명으로 `output/` 폴더에 저장**
- 예: `output/top_background_251030.png`
- 이유: cctv-platform 레포에 그대로 복사해서 덮어씌울 예정

### 이미지 품질 규칙
- 포맷: PNG (투명 배경 필요 시) 또는 고품질 JPEG
- 해상도: 각 이미지별 지정된 출력 사이즈 준수
- 배경 이미지(#1, #2)는 WebP로도 추가 저장 권장 (용량 최적화)

### 프롬프트 로그
- 각 이미지 생성 시 실제 사용한 프롬프트를 `prompts/` 폴더에 기록
- 파일명: `prompts/{이미지파일명}.txt`
- 내용: 최종 사용 프롬프트 + 몇 번째 시도에서 성공했는지 메모

### 검수 체크리스트 (모든 이미지 공통)
- [ ] **로고/브랜드 텍스트 완전 제거** — "keeper", "한화", "Hanwha", "Carrot" 등 없음
- [ ] **지정 사이즈와 정확히 일치**
- [ ] **원본과 동일한 파일명으로 output/ 에 저장**
- [ ] **원본 reference-originals/ 이미지와 시각적으로 비교하여 같은 용도/분위기 확인**

---

## 최종 배포 방법

모든 이미지 생성 완료 후:

```bash
# output/ 폴더의 이미지를 cctv-platform에 복사
cp output/*.png /path/to/cctv-platform/public/images/landing/

# cctv-platform에서 확인
cd /path/to/cctv-platform
npm run dev
# http://localhost:3000/landing 에서 육안 검증
```

---

## Gemini 프롬프트 엔지니어링 팁 (공식 가이드 기반)

> 출처: [Google Gemini 2.5 Flash 공식 가이드](https://developers.googleblog.com/en/how-to-prompt-gemini-2-5-flash-image-generation-for-the-best-results/)

1. **서술형 문장**으로 장면을 묘사하라 — 키워드 나열보다 내러티브가 더 좋은 결과
2. **초구체적 디테일** — 카메라 앵글, 렌즈(85mm, 50mm 등), 조명, 질감까지 명시
3. **포토리얼리스틱** = 사진작가처럼 생각 — "shallow depth of field", "three-point lighting"
4. **제품 목업** — 표면/배경, 3점 조명, 45도 앵글, 포커스 포인트 명시
5. **반복 대화로 정제** — 첫 결과에서 "make the camera slightly larger" 식으로 조정
6. **부정형 피하기** — "no logos" 보다는 "clean unbranded surface" 가 더 효과적 (하지만 둘 다 쓰는 것이 안전)
7. **종횡비 명시** — "square 1:1 aspect ratio (800x800 pixels)" 처럼 비율+픽셀 모두 기재

---

## 참고 링크

- 본 프로젝트 메인 레포: https://github.com/shinjadong/cctv-platform
- 이미지가 사용되는 랜딩 컴포넌트: `cctv-platform/components/landing/sections/`
- 상세 교체 가이드: 이 레포의 `LANDING-IMAGE-REPLACEMENT-GUIDE.md`
