# Requirements and Specifications

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-10-06 | Dongkun Moon | Created the page: abstract, customer, competitive landscape, and the body analysis requirements (P9, P10): user stories, non-functional requirements, wireframe. |
| 0.2 | 2026-10-07 | Hyeon U Jeong | Added the wardrobe requirements: capture and measurement, analysis, editing, persistence, and screen flows with failure handling. |

---

## 1. Project Abstract

Choosing what to wear depends on more than finding nice clothes: people also consider their body shape, their taste, what they already own and how much they can spend, yet most fashion services recommend new products or generic outfits without knowing what is in the user's closet. StyleMate is an Android app that acts as a personal AI fashion partner built around the user's own wardrobe. From a front and a side photo and the user's height, AI estimates garment-relevant body measurements and body shape, which the user can review and correct together with their preferred fit and styles. The user then builds a digital wardrobe by photographing their clothes; AI identifies each item's name, category and color and measures the garment. Using this body profile and wardrobe, StyleMate recommends outfits from clothes the user actually owns, and lets them refine an outfit in conversation, for example "Keep these jeans" or "Make it more casual", keeping locked items and changing only what was asked. When something is genuinely missing, it recommends new products that match the user's style, budget and existing wardrobe, so users make better use of what they have and buy only what is useful.

## 2. Customer

**General audience:** smartphone users, mainly university students and young adults, who want to dress well with the clothes they already have and buy new items more carefully.

**Specific customer types:**

| Customer type | Situation | What StyleMate offers |
|---|---|---|
| **Students who struggle to combine their clothes** | Own enough clothes but wear the same few outfits; unsure what suits their proportions. | Outfit recommendations from their own wardrobe that take their body shape into account. |
| **Online shoppers unsure about size and fit** | Buy clothes online without trying them on; returns because of fit. | Garment-relevant body measurements (e.g., shoulder width, inseam) and fit preferences kept in one profile. |
| **Budget-conscious users** | Want to buy fewer, better items. | Product recommendations only for real gaps in the wardrobe. |
| **Users dressing for a specific occasion** | Need to adjust an outfit for a date or presentation without starting over. | Conversational editing that keeps the items they want and changes the rest. |

## 3. Competitive Landscape

| Feature | Digital closet apps (e.g., Acloset) | Online fashion stores (e.g., Musinsa) | Photo body-measurement services (e.g., 3DLOOK) | General AI chatbots (e.g., ChatGPT) | **StyleMate** |
|---|---|---|---|---|---|
| Body measurements from phone photos | X | X | O | X | **O** |
| Digital wardrobe with AI tagging of each item | O | X | X | X | **O** |
| Garment measurements from a photo of the item | X | X | X | X | **O** |
| Outfit recommendations from clothes the user owns | O | X | X | △ (only if the user describes their clothes) | **O** |
| Conversational outfit editing that keeps chosen items | X | X | X | △ (no structured wardrobe) | **O** |
| Product recommendations based on body, style, budget and existing wardrobe | △ | △ (body/style, not the user's wardrobe) | △ (size only) | X | **O** |

O = supported, X = not supported, △ = partly. Based on publicly described features at the time of writing; the team should re-check each entry.

**How StyleMate differs:** existing services cover one piece each — a closet, a store, a body scan or a chat. StyleMate connects them: the body profile, the actual wardrobe and the conversation feed into the same recommendations, so suggestions fit both the user's body and what they already own.

---

## 4. Functional Requirements

### 4.1 Body analysis (owner: Dongkun Moon · P9 screen, P10 AI integration)

StyleMate needs the user's body measurements to recommend clothes that fit. Instead of asking for a tape measure, the user takes two photos (front and side) and enters their height. The app then returns 16 garment measurements, which the user can check and correct.

**Measurements provided** (names follow ISO 8559-1, garment sizing):

| Group | Measurements |
|---|---|
| Lengths | shoulder width (어깨너비), sleeve length (소매길이), torso length (상체길이), rise (밑위길이), inseam (안쪽 다리길이), outseam (바깥 다리길이) |
| Circumferences | neck (목둘레), chest (가슴둘레), underbust (밑가슴둘레, female only), waist (허리둘레), hip (엉덩이둘레), armhole (암홀둘레), bicep (팔뚝둘레), wrist (손목둘레), thigh (허벅지둘레), calf (종아리둘레) |

#### US-B1 · Measure my body from two photos

*As a new user, I want to take a front and a side photo and enter my height, so that StyleMate knows my body measurements without a tape measure.*

| # | Acceptance criterion |
|---|---|
| B1-1 | **Given** I open the app for the first time, **when** the body-analysis flow starts, **then** a capture guide explains how to take the photos: underwear or tight clothing, A-pose, full body in frame, phone at waist height, plain background. |
| B1-2 | **Given** I am on the photo input screen, **when** I add a photo with 카메라 or 앨범, **then** I see its preview, and 분석하기 stays disabled until both a front and a side photo are added. |
| B1-3 | **Given** both photos are added, **when** my height is empty or outside 100–220 cm, **then** 분석하기 stays disabled and the height field shows the allowed range. Weight (30–200 kg) and gender are optional. |
| B1-4 | **Given** valid photos and height, **when** I tap 분석하기, **then** I see a progress screen and then the results. |
| B1-5 | **Given** a photo with no person, several people, a cut-off body, the wrong view, or an upside-down or sideways image, **when** I tap 분석하기, **then** I return to the input screen with a specific retake hint, and my photos are kept so I can replace only the wrong one. |
| B1-6 | **Given** I pick a file the app cannot read, **when** it fails to load, **then** a message asks me to choose another photo and my previous photo stays. |
| B1-7 | **Given** I do not want to analyse now, **when** I tap 건너뛰기 on the capture guide, **then** I enter the main app and can start the analysis later from My Profile. |

#### US-B2 · Review and correct my measurements

*As a user, I want to see each estimated measurement on a body figure and fix wrong ones, so that the measurements StyleMate uses are correct.*

| # | Acceptance criterion |
|---|---|
| B2-1 | **Given** the analysis succeeded, **when** the results screen opens, **then** a body figure matching my gender (female / male / neutral) shows shoulder width, chest, waist, hip and inseam, and every other measurement is a highlighted point on the figure. |
| B2-2 | **Given** the results screen, **when** I tap a body part, **then** a card shows its name, a short description and the value. **When** I tap 수정, **then** I can enter a new value (5–250 cm), which is marked 직접 수정함. |
| B2-3 | **Given** the results screen, **when** I open 전체 치수 보기, **then** all measurements are listed by group, and tapping a row opens the same editor. |
| B2-4 | **Given** I wore loose clothing in the photos, **when** the results open, **then** a warning names the affected measurements and suggests retaking in tight clothing. Results are still shown; I am never asked what I wore. |
| B2-5 | **Given** I did not enter my weight, **when** the results open, **then** a note says circumferences become more accurate with it. |
| B2-6 | **Given** the results screen, **when** I choose a preferred fit (slim / regular / loose) and styles, **then** I can select at most 3 styles; a 4th cannot be selected. |
| B2-7 | **Given** I am done reviewing, **when** I tap 옷장 등록하고 시작하기, **then** the profile is confirmed and the main app opens. |

#### US-B3 · Understand my body shape

*As a user, I want short styling insights about my body shape, so that I know which cuts suit me.*

| # | Acceptance criterion |
|---|---|
| B3-1 | **Given** the results or My Profile screen, **when** my measurements are clearly past a rule's threshold, **then** an insight card is shown, e.g. a body type (하체 볼륨형, 상체 볼륨형, 허리 라인형, 일자형), leg proportion or shoulder width, each with a styling tip. |
| B3-2 | **Given** a ratio close to a rule's threshold, **when** insights are built, **then** no insight is shown for that rule, rather than a possibly wrong one. |
| B3-3 | **Given** loose clothing was detected in a region an insight depends on, **when** insights are built, **then** that insight is hidden with a note to retake in tight clothing, unless I entered those values myself. |
| B3-4 | **Given** any insight, **when** it is displayed, **then** it uses neutral styling language only, with no weight, health or "obesity" terms. |

#### US-B4 · See and redo my body profile

*As a user, I want to see my body profile in the My Profile tab and analyse it again, so that it stays up to date when my body changes.*

| # | Acceptance criterion |
|---|---|
| B4-1 | **Given** I confirmed a profile, **when** I open the My Profile tab, **then** I see the same body figure and insights (read-only), all measurements, my basic information including the detected clothing, and a note that values are styling estimates, not medical measurements. |
| B4-2 | **Given** My Profile, **when** I tap 체형 다시 분석하기, **then** the flow opens with my height, weight, gender and preferences pre-filled, and my old profile stays until I confirm the new one. |
| B4-3 | **Given** My Profile, **when** I tap 체형 프로필 삭제 and confirm, **then** the profile is removed. |

#### US-B5 · Keep my body photos private

*As a user, I want my body photos to be used only for measuring and then deleted, so that I can safely take photos in underwear or tight clothing.*

| # | Acceptance criterion |
|---|---|
| B5-1 | **Given** the capture guide or input screen, **when** I read the privacy note, **then** it says photos are used only for measurement, deleted right after analysis, and only numbers are kept. |
| B5-2 | **Given** an analysis request, **when** the server processes it, successfully or not, **then** the photos are handled in memory only and never written to disk, storage or logs. |
| B5-3 | **Given** an analysis, **when** it runs, **then** the photos are not sent to any third-party AI service. |

### 4.2 Wardrobe — Hyeon U Jeong

The wardrobe lets users photograph their clothes, estimate garment measurements without a reference object, review the suggested information, and save the item for later use.

Iteration 1 supports garment capture, measurement, analysis, editing and browsing. A body profile is not required to use the wardrobe. The current prototype has no account-based separation: devices connected to the same backend share its saved wardrobe.

#### US-W1 · Measure a garment without a reference object

*As a user, I want to photograph a garment and check its measurement points, so that I can record its dimensions without placing a ruler or reference card beside it.*

| # | Acceptance criterion |
|---|---|
| W1-1 | **Given** camera permission and a supported phone, **when** I select a garment type and point the camera at a garment laid flat on the floor, **then** the app shows available automatic measurement points while it recognises the floor. |
| W1-2 | **Given** the floor is tracked, **when** I tap 촬영, **then** the image is frozen and I can review the proposed measurements or select points manually. 확인 is enabled only after at least one measurement is completed and no point selection is unfinished. |
| W1-3 | **Given** automatic points are missing or unsuitable, **when** I select measurement endpoints myself, **then** the app calculates the corresponding length. No fixed camera height or reference object is required. |

Automatic point detection supports short- and long-sleeved tops and outerwear, trousers, shorts and skirts. Not every garment produces every measurement. Shoes are a wardrobe category, but automatic shoe measurement is outside this iteration.

#### US-W2 · Get basic information from a garment photo

*As a user, I want the app to suggest a garment’s name, category and colors, so that I do not have to enter all basic information myself.*

| # | Acceptance criterion |
|---|---|
| W2-1 | **Given** I have confirmed a captured photo, **when** I tap 분석하기 and analysis succeeds, **then** an editable result shows a suggested name, category and one or two representative colors, together with the available measurements. |
| W2-2 | **Given** an unusable photo or a failed request, **when** analysis cannot finish, **then** the app shows an error and keeps the photo available for retry or retaking. It does not show the item as saved. |

#### US-W3 · Correct the result before saving

*As a user, I want to edit the suggested information and add my own notes, so that the saved item reflects the garment I actually own.*

| # | Acceptance criterion |
|---|---|
| W3-1 | **Given** the result screen, **when** I edit the name, category, optional details or measurements, **then** the edited values are used when saving. Changing category clears incompatible measurements. |
| W3-2 | **Given** the color selector, **when** I choose from the palette or tap a point in the photo, **then** the selected color can be added, up to five distinct colors. |
| W3-3 | **Given** an empty name, an invalid measurement or an overlong note, **when** I try to save, **then** the invalid input cannot be submitted. Names allow 1–80 characters, entered measurements must be positive numbers, and notes allow up to 2,000 characters. Measurements are displayed to two decimal places in cm. |

#### US-W4 · Save and update a wardrobe item

*As a user, I want to save a reviewed garment and edit it later, so that I can maintain my wardrobe without registering the same item again.*

| # | Acceptance criterion |
|---|---|
| W4-1 | **Given** valid information, **when** I tap 옷장에 추가 and saving succeeds, **then** the item appears in the wardrobe and remains available after reopening the app and reconnecting to the same backend. |
| W4-2 | **Given** a saved item, **when** I open it, change its information and tap 저장하기, **then** the existing item is updated. If saving fails, my entered values remain available for retry. |

#### US-W5 · Browse registered clothes

*As a user, I want to browse my saved clothes by category, so that I can find an item and review its information.*

| # | Acceptance criterion |
|---|---|
| W5-1 | **Given** saved items, **when** I open the wardrobe, **then** I see the item count and photo cards. Selecting 전체, 상의, 하의, 아우터 or 신발 filters the displayed cards. |
| W5-2 | **Given** an empty wardrobe or a loading failure, **when** the screen opens, **then** it shows an empty state with 촬영하기, or an error with 다시 불러오기, respectively. Unsaved analysis drafts do not appear in the list. |

### 4.3 Other features

> **TODO (owners):** outfit recommendation, conversational editing, product recommendation.

---

## 5. Non-functional Requirements

### 5.1 Body analysis

| ID | Requirement | Target | Iteration 1 status |
|---|---|---|---|
| NFR-B1 | **Response latency** | Results within 5 s of tapping 분석하기 (Wi-Fi, server path). | About 0.5 s of server time per analysis on a laptop CPU once the model is loaded. Not yet measured on the deployed VM. |
| NFR-B2 | **Accuracy** | Lengths within 2.5 cm and chest/waist/hip within 4 cm of a tape measure, for photos in underwear or tight clothing. | Synthetic 3D bodies: mean error 0.55 cm (98.7 % accuracy). Validation with real photos and tape measurements is planned. |
| NFR-B3 | **Robustness** | Every unusable photo gets a specific retake hint; no input crashes the server. | Stress-tested with 11 image formats, sizes from 30×40 to 6000×8000, and broken or wrong photos: no server errors. |
| NFR-B4 | **Honest results** | Loose clothing never silently produces wrong numbers: it is detected and the user is warned. | Detection on held-out synthetic bodies: loose tops 100 %, loose bottoms 96 %, false alarms ≤ 1.1 %. |
| NFR-B5 | **Privacy** | Photos never persisted and never sent to third parties; HTTPS in production. | Photos are processed in memory only; the app strips photo metadata (EXIF) before upload. |
| NFR-B6 | **Cost** | No per-analysis cost; runs on the team's CPU-only server (2 vCPU, 8 GiB). | Open-source models only; about 340 MiB memory per server process. |
| NFR-B7 | **Inclusive language** | Insights never use weight, health or "obesity" wording. | Checked by unit tests. |

### 5.2 Wardrobe

| ID | Requirement | Target | Iteration 1 status |
|---|---|---|---|
| NFR-W1 | **Responsive capture** | Keep the camera usable while point detection runs; avoid displaying points from an outdated camera position. | Detection runs asynchronously. Old or mismatched results are discarded. Near-real-time updates depend on the network and server; deployed latency has not been benchmarked. |
| NFR-W2 | **Reviewable measurements** | Let users inspect points and correct values before saving. | Automatic and manual point selection, editable cm values and measurement-source data are implemented. Accuracy against tape measurements has not been established. |
| NFR-W3 | **Recoverable failures** | A failed analysis or save must not silently appear successful or unnecessarily discard the current input. | Progress and error states are shown; photos or edited values remain available for retry. |
| NFR-W4 | **Consistent interaction** | Use the same typography, spacing, cards and primary actions as body analysis. | The wardrobe reuses the shared theme and screen components. |
| NFR-W5 | **Controlled image and credential handling** | Keep AI credentials on the backend and define how garment photos are processed and retained. | Preview frames are sent to the backend for point detection. The confirmed photo is sent to Gemini on analysis and stored on the server after successful analysis. Metadata is removed from the stored photo. User-specific access control is not implemented. |

### 5.3 Other features

> **TODO (owners)**

---

## 6. User Interface Requirements

### 6.1 Body analysis

![Body analysis wireframe](images/body-analysis-wireframe.png)

| Screen | What it does | Allowed inputs | Not allowed / failure handling | What happens on click |
|---|---|---|---|---|
| **1 Capture guide** | Shows how to take the photos (front and side figures, 5 rules, privacy note). | 사진 찍으러 가기, 건너뛰기 | — | 사진 찍으러 가기 → photo input. 건너뛰기 → main app (profile can be created later). |
| **2 Photo input** | Collects front and side photos, height, weight and gender. Says tight clothing gives the best result. | Photos from 카메라 or 앨범; height 100–220 cm; weight 30–200 kg (optional); gender 여성 / 남성 / 선택 안 함 | 분석하기 disabled without both photos and a valid height. Out-of-range values are shown in red. An unreadable photo shows a banner and keeps the previous photo (2a). | 분석하기 → analyzing. ← → capture guide. ✕ on a photo removes it. |
| **3 Analyzing** | Progress indicator while the server analyses the photos. | — | Rejected photo → back to input with a specific hint (2b). No connection or server error → back to input with a retry message. | — |
| **4 Results (AI가 추정한 체형)** | Body figure with 5 pinned values, tappable body parts, warnings, insight cards, full list, fit and style preferences. | Tap a body part or chip; 수정 (5–250 cm); 전체 치수 보기; fit (one of 3); styles (at most 3) | A 4th style chip is disabled. An edit outside 5–250 cm cannot be saved. | Body part → detail card (4a). 수정 → edit dialog. 다시 찍기 or ← → photo input. 옷장 등록하고 시작하기 → main app, My Profile. |
| **5 My Profile** | The confirmed profile: figure, insights, full list, basic info, disclaimer. | 체형 다시 분석하기, 체형 프로필 삭제 | Delete asks for confirmation first. | 체형 다시 분석하기 → flow with values pre-filled. 체형 프로필 삭제 → confirm → profile removed. |

### 6.2 Wardrobe

The wireframe shows garment capture, review, analysis and saving. Red branches show three failure paths: opening the wardrobe when the server is unreachable, analyzing a photo without a garment, and entering 0 cm in a measurement field. Each error screen includes the next action for recovery.

![Wardrobe screen flow and failure handling](images/wardrobe-wireframe.png)

| Screen | What it does | Allowed inputs | Not allowed / failure handling | What happens on click |
|---|---|---|---|---|
| **1 Wardrobe** | Shows saved items, count and category filters. | Filter, photo card, 촬영하기; retry after a load error. | Camera permission denial does not block browsing. Loading failures show 다시 불러오기. | Card → editor. 촬영하기 → permission check and capture. |
| **2 Capture** | Shows the live camera and available points. | Garment type and 촬영. | Capture requires usable AR tracking. Unsupported AR or missing permission prevents capture. | 촬영 → frozen measurement review. |
| **3 Measurement review** | Shows points and calculated lengths on the frozen image. | Measurement selection, manual endpoints, 재촬영, 확인. | 확인 is disabled without a completed measurement, during detection, or with an unfinished point pair. | 확인 → photo confirmation. 재촬영 → live camera. |
| **4 Photo confirmation** | Shows the photo and measurement summary. | 다시 촬영 and 분석하기. | While analyzing, duplicate analysis is disabled. Failure keeps the photo and shows a retry or retake message. | 분석하기 → progress, then editor on success. |
| **5 Garment editor** | Edits basic information, optional details, measurements and notes. | Name, category, colors, applicable details, positive cm values, notes. | Invalid values prevent saving. Category changes clear measurements; subtype changes remove inapplicable fields. Saving disables duplicate submissions. | 옷장에 추가 or 저장하기 → wardrobe after success. |

### 6.3 Other screens

> **TODO (owners):** wireframes for home and outfit editing.
