# Requirements and Specifications

## Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-10-06 | Dongkun Moon | Created the page: abstract, customer, competitive landscape, and the body analysis requirements (P9, P10): user stories, non-functional requirements, wireframe. |
| 0.2 | 2026-10-07 | Hyeon U Jeong | Added the wardrobe requirements: capture and measurement, analysis, editing, persistence, and screen flows with failure handling. |
| 0.3 | 2026-10-09 | Juhyeon Choi | Added outfit recommendation, conversational refinement, constraint preservation, style-profile, and product-recommendation requirements, including user stories, non-functional requirements, and interface specifications. |
| 0.4 | 2026-10-16 | Hyeon U Jeong | Added login, account isolation, manual guest-data import, style-profile editing and eight-step onboarding requirements and screen flows; updated existing body/profile and wardrobe descriptions for the implemented integration (PR #26). |
| 0.5 | 2026-10-19 | Dongkun Moon | Iteration 2: aligned the outfit-recommendation requirements with the implemented feature (PR #25). Added the implementation status of every US-O story, criteria for three outfits per request and the weather context, and new stories US-O6 (like/dislike feedback), US-O7 (코디북) and US-W6 (confirming the body-based garment labels); described the two-photo registration flow in §4.2; replaced the Today's Outfit / AI / Wardrobe / My Style navigation in §6.3 with the implemented 홈 / 옷장 / 코디북 / 마이프로필 tabs and their failure handling; updated the recommendation non-functional requirements and the server description (PR #27). |
| 0.6 | 2026-10-20 | Dongkun Moon | Iteration 2: replaced the optional-account requirements with the login-required app that PR #27 produced. Added the implementation status of every US-L and US-N story in §4.4 and a new NFR-L6 (authentication required for every service feature); rewrote the acceptance criteria that described guest wardrobes, guest drafts and a guest return state, keeping the user stories themselves unchanged; narrowed US-L4 to the legacy on-device snapshot that is still importable; updated the §4.2 wardrobe paragraph, NFR-W5, NFR-N1 and the §6.4 screen table. Named the branch wherever `origin/main` and `origin/develop` differ. |
| 0.7 | 2026-10-22 | Dongkun Moon | Removed member names from the section headings. |
| 0.8 | 2026-10-22 | Juhyeon Choi | Updated conversational editing requirements, implementation status, screen flows and lock semantics to match PR #28 on `develop`. |
| 0.9 | 2026-11-01 | Ki Hwan Kim | Added Iteration 3 matching-item recommendations and external shopping links (PR #36), in-chat satisfaction feedback (PR #37), and chat-intent evaluation criteria and results (PR #39). |
| 1.0 | 2026-11-05 | Dongkun Moon | Iteration 3: froze the five user stories used for user acceptance testing (UAT) in a new note at the top of §4; the test plan is in Testing Documentation §4. |
| 1.1 | 2026-11-05 | Ki Hwan Kim | Recorded that O5-1 to O5-4 are not implemented (UAT-5 covers O5-5 to O5-9), aligned the Given/When/Then formatting of O6-6 and O6-9 to O6-11. |
| 1.2 | 2026-11-05 | Juhyeon Choi | Added the PR #49 garment-analysis implementation note, skirt-over-trousers acceptance criteria, analysis concurrency and retry requirements, and analysis failure guidance. |
| 1.3 | 2026-11-05 | Hyeon U Jeong | Added the delivered virtual-fitting requirements, user stories, quality/resource/privacy limits and background/result/notification flows (issue #33, PR #66). |
| 1.4 | 2026-11-12 | Ki Hwan Kim | Iteration 4: added wardrobe gap analysis (PR #76) to US-O5 with O5-10 to O5-13, and updated the status of O5-1 to O5-4. |
| 1.5 | 2026-11-12 | Ki Hwan Kim | Iteration 4: recorded the measured latency of the recommendation API on the course server in NFR-O4 (PR #78). |
| 1.6 | 2026-11-12 | Dongkun Moon | Iteration 4: added O1-8 to O1-12 (swipe through three outfits with star ratings, home weather region, phone calendar, recommendation without a body profile) and O2-5 to O2-7 (dates and places in chat, cancelling a request, save toggle) from PR #72 and PR #74; updated the §4.3 status, NFR-O4 and NFR-O9, and the §6.3 screens, flows and failure handling. |
| 1.7 | 2026-11-12 | Dongkun Moon | Iteration 4: added NFR-O13 (rule compliance) and NFR-O14 (avoiding clearly bad outfits) with the results of the recommendation evaluation (PR #80). |
| 1.8 | 2026-11-19 | Juhyeon Choi | Iteration 4: added core-flow usability requirements from PR #82 for edit drafts, standalone garment photos, chat continuity and Codi Book browsing; updated MY, onboarding, fitting and shared UI descriptions. |
| 1.9 | 2026-11-19 | Dongkun Moon | Renamed the calendar entry in O1-10 to MY → 캘린더 연동, matching PR #82. |
| 1.10 | 2026-11-26 | Team 14 | Updated current account scope, save/rotation behavior and implemented UI requirements. |
| 1.11 | 2026-11-26 | Ki Hwan Kim | Iteration 5: added §4.7 in-app satisfaction ratings (US-R1) and §5.7 NFR-R1–NFR-R4 (issue #106). |
| 1.12 | 2026-12-03 | Dongkun Moon | Iteration 5: added W5-3/W5-4 (hanging rail, stored background-free photos), O1-13 to O1-16 (refresh rotation, styled looks, hold to spread, region map and place search), O2-8/O2-9 (reasons for each change, saving by asking), O7-4/O7-5 (one entry per combination, 홈 save state), F1-5, F2-5/F2-6 and F3-5/F3-6 (person check, loading and progress card, shared results, trying again), B2-8, B3-5/B3-6 and B5-4 (savable ranges, frame type and silhouette, the deletion notice from the 11/30 alpha) and US-U5 (offline and server-down screens); NFR-B8, NFR-W8, NFR-O15, NFR-F8 and NFR-U5; screen rows in §6.1–§6.5. Items from open PRs are marked *in review*. |
| 1.13 | 2026-12-03 | Hyeon U Jeong | Expanded virtual-fitting reference requirements to 49 bundled photographs, 5 cm height intervals and an additional very slender female build, including the 168 cm / 44 kg feedback case (PR #143). |

## 1. Project Abstract

Choosing what to wear depends on more than finding nice clothes: people also consider their body shape, their taste, what they already own and how much they can spend, yet most fashion services recommend new products or generic outfits without knowing what is in the user's closet. StyleMate is an Android app that acts as a personal AI fashion partner built around the user's own wardrobe. From a front and a side photo and the user's height, AI estimates garment-relevant body measurements and body shape, which the user can review and correct together with their preferred fit and styles. The user then builds a digital wardrobe by photographing their clothes; AI identifies each item's name, category and color; AR measures the garment. Using this body profile and wardrobe, StyleMate recommends outfits from clothes the user actually owns, and lets them refine an outfit in conversation, for example "Keep these jeans" or "Make it more casual", keeping locked items and changing only what was asked. Users can select a saved garment to receive matching clothing attributes, discover coordinating items in their wardrobe, and open a Musinsa search page using the predicted attributes. Virtual fitting previews selected outfits using original garment photos.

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

> **UAT stories (frozen at the end of Iteration 3).** These stories are tested in user acceptance testing and are not changed from now on: **US-B1** (with US-B2), **US-W2**, **US-W4**, **US-O1**, **US-O2**, **US-O3** and **US-O5**. They are grouped into five UAT tasks in [Testing Documentation](Testing-Documentation) §4. Every feature they specify must be built by the end of the project; US-O5-1 to O5-4 (suggesting what the wardrobe lacks) were implemented in Iteration 4 (PR #76) and are not part of UAT.

### 4.1 Body analysis

Body analysis is optional. A front photo, side photo and height let StyleMate estimate supported garment-relevant body measurements for review and correction. The shared schema defines 16 measurement types; available results depend on the input and clothing warnings. Without a body profile, wardrobe recommendations still use preferred fit, style, weather and taste, without body-size exclusion or silhouette rules.

**Measurements provided** (names follow ISO 8559-1, garment sizing):

| Group | Measurements |
|---|---|
| Lengths | shoulder width (어깨너비), sleeve length (소매길이), torso length (상체길이), rise (밑위길이), inseam (안쪽 다리길이), outseam (바깥 다리길이) |
| Circumferences | neck (목둘레), chest (가슴둘레), underbust (밑가슴둘레, female only), waist (허리둘레), hip (엉덩이둘레), armhole (암홀둘레), bicep (팔뚝둘레), wrist (손목둘레), thigh (허벅지둘레), calf (종아리둘레) |

#### US-B1 · Measure my body from two photos

*As a new user, I want to take a front and a side photo and enter my height, so that StyleMate knows my body measurements without a tape measure.*

| # | Acceptance criterion |
|---|---|
| B1-1 | **Given** I choose body analysis during onboarding or later from My Profile, **when** the capture guide or photo input screen opens, **then** instructions explain how to take the photos: underwear or tight clothing, A-pose, full body in frame, phone at waist height, plain background. |
| B1-2 | **Given** I am on the photo input screen, **when** I add a photo with 카메라 or 앨범, **then** I see its preview, and 분석하기 stays disabled until both a front and a side photo are added. |
| B1-3 | **Given** both photos are added, **when** my height is empty or outside 100–220 cm, **then** 분석하기 stays disabled and the height field shows the allowed range. Weight (30–200 kg) and gender are optional. |
| B1-4 | **Given** valid photos and height, **when** I tap 분석하기, **then** I see a progress screen and then the results. |
| B1-5 | **Given** a photo with no person, several people, a cut-off body, the wrong view, or an upside-down or sideways image, **when** I tap 분석하기, **then** I return to the input screen with a specific retake hint, and my photos are kept so I can replace only the wrong one. |
| B1-6 | **Given** I pick a file the app cannot read, **when** it fails to load, **then** a message asks me to choose another photo and my previous photo stays. |
| B1-7 | **Given** I do not want to analyse during onboarding, **when** I tap the upper-right 건너뛰기 on the body-input step, **then** I continue to wardrobe setup without a body profile and can start analysis later from My Profile. |

#### US-B2 · Review and correct my measurements

*As a user, I want to see each estimated measurement on a body figure and fix wrong ones, so that the measurements StyleMate uses are correct.*

| # | Acceptance criterion |
|---|---|
| B2-1 | **Given** the analysis succeeded, **when** the results screen opens, **then** a body figure matching my gender (female / male / neutral) shows shoulder width, chest, waist, hip and inseam, and every other measurement is a highlighted point on the figure. |
| B2-2 | **Given** the results screen, **when** I tap a body part, **then** a card shows its name, a short description and the value. **When** I tap 수정, **then** I can enter a new value (5–250 cm), which is marked 직접 수정함. |
| B2-3 | **Given** the results screen, **when** I open 전체 치수 보기, **then** all measurements are listed by group, and tapping a row opens the same editor. |
| B2-4 | **Given** I wore loose clothing in the photos, **when** the results open, **then** a warning names the affected measurements and suggests retaking in tight clothing. Results are still shown; I am never asked what I wore. |
| B2-5 | **Given** I did not enter my weight, **when** the results open, **then** a note says circumferences become more accurate with it. |
| B2-6 | **Given** the separate body re-analysis results screen, **when** I choose a preferred fit (slim / regular / loose) and styles, **then** I can select at most 3 styles; a 4th cannot be selected. Onboarding collects fit/mood choices separately in Steps 2–3 (§4.4). |
| B2-7 | **Given** I am done reviewing, **when** I confirm the measurements, **then** the profile is saved. 확인하고 계속하기 during onboarding moves to wardrobe setup (Step 6); 저장하기 during re-analysis returns to the main app. |
| B2-8 | **Given** I edit a measurement, **when** the editor opens, **then** it shows the range the server saves (for example 15~120 cm for the thigh) and accepts only values inside it; saving names any value that is out of range instead of failing silently. The ranges refuse only impossible values (a typo, a stray minus) and fit very thin, large, short and tall bodies. *In review: [PR #138](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/138), after an alpha tester's save was refused 26 times on 11/30.* |

#### US-B3 · Understand my body shape

*As a user, I want short styling insights about my body shape, so that I know which cuts suit me.*

| # | Acceptance criterion |
|---|---|
| B3-1 | **Given** the results or My Profile screen, **when** my measurements are clearly past a rule's threshold, **then** an insight card is shown, e.g. a body type (하체 볼륨형, 상체 볼륨형, 허리 라인형, 일자형), leg proportion or shoulder width, each with a styling tip. |
| B3-2 | **Given** a ratio close to a rule's threshold, **when** insights are built, **then** no insight is shown for that rule, rather than a possibly wrong one. |
| B3-3 | **Given** loose clothing was detected in a region an insight depends on, **when** insights are built, **then** that insight is hidden with a note to retake in tight clothing, unless I entered those values myself. |
| B3-4 | **Given** any insight, **when** it is displayed, **then** it uses neutral styling language only, with no weight, health or "obesity" terms. |
| B3-5 | **Given** chest, waist, hip, shoulder width and wrist that are not distorted by loose clothing, **when** the results or the body-details screen opens, **then** a 골격 타입 card shows the leading frame type (스트레이트, 웨이브, 내추럴) with the share of each, three traits and four styling tips, names two types when they are close ("웨이브 · 스트레이트"), and says it is a tendency from measurements, not a stylist's diagnosis. *In review: [PR #140](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/140).* |
| B3-6 | **Given** the same card, **when** it is shown, **then** it also names the front silhouette (모래시계형 X, 삼각형 A, 역삼각형 V, 직사각형 H, 원형 O) with one tip, next to an outline drawn from my own shoulder, chest, waist and hip widths. Ratios are compared with people of the same gender, so an average man is not called an inverted triangle. *In review: [PR #140](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/140).* |

#### US-B4 · See and redo my body profile

*As a user, I want to see my body profile in the My Profile tab and analyse it again, so that it stays up to date when my body changes.*

| # | Acceptance criterion |
|---|---|
| B4-1 | **Given** I confirmed a profile, **when** I open 체형 밸런스 참고 from My Profile, **then** a separate body-details screen shows the same body figure and insights (read-only), all measurements, my basic information including the detected clothing, and a note that values are styling estimates, not medical measurements. |
| B4-2 | **Given** the body-details screen opened from My Profile, **when** I tap 체형 다시 분석하기, **then** the flow opens with my height, weight, gender and preferences pre-filled, and my old profile stays until I confirm the new one. |
| B4-3 | **Given** the body-details screen opened from My Profile, **when** I tap 체형 프로필 삭제 and confirm, **then** the body profile is removed while style preferences remain. |

#### US-B5 · Keep my body photos private

*As a user, I want my body photos to be used only for measuring and then deleted, so that I can safely take photos in underwear or tight clothing.*

| # | Acceptance criterion |
|---|---|
| B5-1 | **Given** the capture guide or input screen, **when** I read the privacy note, **then** it says photos are used only for measurement, deleted right after analysis, and only numbers are kept. |
| B5-2 | **Given** an analysis request, **when** the server processes it, successfully or not, **then** the photos are handled in memory only and never written to disk, storage or logs. |
| B5-3 | **Given** an analysis, **when** it runs, **then** the photos are not sent to any third-party AI service. |
| B5-4 | **Given** the capture guide or the photo input screen, **when** I choose body photos, **then** the deletion notice is a high-contrast card, "사진은 분석 즉시 삭제돼요", right below the photo slots; the guide also shows the steps 전송 → 치수 분석 → 즉시 삭제. The analysing and result screens each confirm the deletion in one line. *In review: [PR #140](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/140).* |

### 4.2 Wardrobe

The wardrobe lets users photograph their clothes, estimate garment measurements without a reference object, review the suggested information, and save the item for later use.

The wardrobe supports garment capture, measurement, analysis, editing and browsing without requiring a body profile. A wardrobe always belongs to an account: since PR #27 every wardrobe screen is reachable only after signing in, each garment and its photo are stored in that account's backend records, and the device keeps only a cache of that account's wardrobe metadata plus the garment-editor draft. Wardrobe APIs use the signed-in account.

#### US-W1 · Measure a garment without a reference object

*As a user, I want to photograph a garment and check its measurement points, so that I can record its dimensions without placing a ruler or reference card beside it.*

| # | Acceptance criterion |
|---|---|
| W1-1 | **Given** camera permission and a supported phone, **when** I select a garment type and point the camera at a garment laid flat on the floor, **then** the app shows available automatic measurement points while it recognises the floor. |
| W1-2 | **Given** the floor is tracked, **when** I tap 촬영, **then** the image is frozen and I can review the proposed measurements or select points manually. 확인 is enabled only after at least one measurement is completed and no point selection is unfinished. |
| W1-3 | **Given** automatic points are missing or unsuitable, **when** I select measurement endpoints myself, **then** the app calculates the corresponding length. No fixed camera height or reference object is required. |

Automatic point detection supports short- and long-sleeved tops and outerwear, trousers, shorts and skirts. Not every garment produces every measurement. Shoes are a wardrobe category, but automatic shoe measurement is outside this iteration.

**Registration flow after PR #25.** Registering a top or outerwear now has two photos and one more
review step. The AR measurement is taken from the **back** of the garment, so the design cannot be read
from that photo; the user adds a **front photo** that is used for the AI analysis and as the wardrobe
thumbnail. The analysis therefore also suggests the subcategory, the styles and the visible design
details (pattern, neckline, collar, construction details, clearly visible materials), and the app shows a
내 몸 기준 라벨 (labels on my body) section that the user confirms before saving (US-W6). Trousers,
shorts, skirts and shoes keep the single-photo flow.

#### US-W2 · Get basic information from a garment photo

*As a user, I want the app to suggest a garment’s name, category and colors, so that I do not have to enter all basic information myself.*

| # | Acceptance criterion |
|---|---|
| W2-1 | **Given** I have confirmed a captured photo, **when** I tap 분석하기 and analysis succeeds, **then** an editable result shows a suggested name, category and one or two representative colors, together with the available measurements. |
| W2-2 | **Given** an unusable photo or a failed request, **when** analysis cannot finish, **then** the app shows an error and keeps the photo available for retry or retaking. It does not show the item as saved. |
| W2-3 | **Given** I measured a top or outerwear, **when** the editor opens, **then** it asks for a front photo from the camera or the gallery, and that photo is the one analysed and kept as the wardrobe thumbnail, because the measurement photo shows the back of the garment. |
| W2-4 | **Given** a successful analysis, **when** the result is shown, **then** it also suggests the garment kind within its category, up to two styles and the visible design details, each left empty when the photo does not show it clearly. The garment type I selected while measuring takes precedence for bottoms. |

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
| W5-1 | **Given** saved items, **when** I open the wardrobe, **then** I see the total item count and photo cards, with category filters for 전체, 상의, 하의 and 아우터. The 신발 filter is available when existing shoe records are present; those records remain accessible. |
| W5-2 | **Given** the wardrobe screen, **when** content is loading, empty or unavailable, **then** those states are distinguishable. An empty wardrobe and an empty selected category have different guidance, registration remains available, and a failed refresh retains previously loaded garments with retry guidance. Unsaved analysis drafts do not appear in the list. |
| W5-3 | **Given** saved garments, **when** I open 옷장, **then** they hang on a rail without their photo background, each on a hanger that suits it (wooden for tops, thick for outerwear, clips for bottoms). Dragging follows my finger and snaps to a garment; tapping a side garment centres it and tapping the centre one opens its details. Search, filters and sorting work on the rail, and 전체 보기 keeps the two-column grid ([PR #107](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/107)). |
| W5-4 | **Given** I save a garment by any registration path, **when** the save completes, **then** it returns at once and a transparent copy of the final photo is made in the background, so the rail loads stored images; the original photo is kept unchanged for details, outfits and fitting. Deleting the garment deletes both ([PR #109](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/109)). |


#### US-W6 · Confirm how a garment sits on my body

*As a user, I want to see how a garment I register compares with my own measurements and correct that
judgement, so that outfit recommendations use the fit, length, sleeve and season I agree with.*

| # | Acceptance criterion |
|---|---|
| W6-1 | **Given** a measured garment and a confirmed body profile, **when** the editor opens, **then** the 내 몸 기준 라벨 section shows the suggested fit, length, sleeve, season and the design details, each with the basis it was derived from (for example 가슴 여유 20 cm · 가슴둘레 84 cm 기준). |
| W6-2 | **Given** a suggested label I disagree with, **when** I choose another allowed value, **then** my value is the one saved and the garment is recommended on that basis. |
| W6-3 | **Given** the garment is smaller than my measurements, **when** the labels are computed, **then** the editor says so with the reason and the garment is excluded from outfit recommendations instead of being recommended as a bad fit. |
| W6-4 | **Given** I have no body profile, **when** the labels are computed, **then** the fit, length and "too small" judgements are left for me to choose and the remaining labels (season, colour, category, design details) are still filled. |
| W6-5 | **Given** the labels are being computed or the computation failed, **when** I try to save, **then** saving is blocked while it runs, and on failure I can retry or enter the labels myself and confirm them with 수동 입력 완료. |

#### US-W7 · Delete an item from my wardrobe

*As a user, I want to remove clothes I no longer own, so that my wardrobe and saved outfits remain up to date.*

| # | Acceptance criterion |
|---|---|
| W7-1 | **Given** a saved garment, **when** I open its details and choose 삭제 from the more menu, **then** a confirmation identifies the garment by photo and name and explains that outfits containing it will also be deleted. The available actions are 삭제 and 취소. |
| W7-2 | **Given** the confirmation dialog, **when** I select 취소 or dismiss it before deletion, **then** no delete request is sent and the garment and its outfits remain. |
| W7-3 | **Given** I confirm with 삭제, **when** the server succeeds, **then** the selected garment and every outfit containing it are removed from my account, while other garments, unrelated outfits and other accounts remain unchanged. The card and count update. |
| W7-4 | **Given** deletion is pending or fails, **then** repeated requests are blocked while pending; on failure the dialog and garment remain with an error and a retry option. |
| W7-5 | **Given** an unauthenticated request or another account's garment ID, **when** deletion is attempted, **then** the server rejects it without deleting data. |
| W7-6 | **Given** deletion succeeded, **when** I reopen the app, home or Codibook, **then** the deleted garment and related outfits are not restored from stale account caches. |
| W7-7 | **Given** a deleted garment's photos are no longer used by any garment or registration draft, **when** deletion succeeds and file storage is available, **then** its unused original, separated and generated photos are removed from storage. |
| W7-8 | **Given** a photo is still used by another garment, draft or account, **when** I delete my garment, **then** the remaining items keep their photos. A rolled-back deletion also keeps the original records and files. |

#### US-W8 · Register a skirt worn over trousers as separate items

*As a user, I want a visibly distinct skirt and trousers in my worn photo to be recognised separately, so that I can register both garments without photographing them again.*

**Implementation status:** implemented in [PR #49](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/49), correcting candidate validation in the worn-photo registration flow introduced by PR #46.

| # | Acceptance criterion |
|---|---|
| W8-1 | **Given** a photo of exactly one person with an independently visible skirt and trousers, **when** garment detection succeeds, **then** both are returned as separate bottom candidates, each with its own selection region and suggested information. At most three garments are returned in total. |
| W8-2 | **Given** a skirt and trousers returned as separate candidates, **when** I select both, review their information and approve their images before saving, **then** they are saved as separate garments in my wardrobe. |
| W8-3 | **Given** repeated or ambiguous bottom candidates, such as two trouser candidates, **when** the server validates the result, **then** it rejects the result instead of presenting duplicate items as a successful analysis. |

#### Garment photo analysis implementation note (PR #49)

Ordinary garment-photo analysis and worn-photo candidate detection now use OpenRouter to call the configured vision model. Suggestions describe the original photograph; image generation remains a separate step. The existing US-W2 and US-W4 acceptance criteria continue to apply. The analysis limits and failure guidance added by this change are recorded in §5.2 and §6.2.

### 4.3 Outfit recommendation and conversational styling

StyleMate builds outfit recommendations using clothing items registered in the user's wardrobe.
Recommendations may consider saved fit and style preferences, body-profile information when available,
and current context such as weather or occasion. Users can refine outfits through natural-language
conversation while preserving garments they lock by tapping them.

**Implementation status.** Wardrobe-based recommendation and conversational editing are implemented on `develop`. Iteration 3 adds matching-item recommendations and external shopping search links in PR #36, and in-chat satisfaction feedback in PR #37.

| Story | Implementation status | Notes |
|---|---|---|
| US-O1 · Outfit from my own wardrobe | **implemented** | 홈 (home) returns three outfits built only from saved garments, for the current weather and the body profile, shown side by side and swiped, each with its 어울림 star rating (PR #72). The weather region can be picked, today's outfit-related calendar events are shown once the phone calendar is connected, and outfits are recommended without a body profile too (PR #72). O1-3 (an outfit around a chosen garment) is implemented in the API (`anchor_id`) but is not yet reachable from a screen. Iteration 5: a different leading outfit on each refresh ([PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94)), styled looks with hold to spread ([PR #112](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/112), [PR #125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125)) and the region map with place search ([PR #125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125)). |
| US-O2 · Refine an outfit through conversation | **implemented** | 대화로 수정하기 opens from the current home outfit. Text or direction buttons revise it through `POST /api/outfits/chat/`; explicit save uses `source=chat`. A day and a place in the request use that day's forecast there (PR #74); the newest request can be cancelled after a confirmation, and 코디북에 저장 is a toggle (PR #72). Iteration 5: reasons for each changed garment ([PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94)); saving by asking is in review ([PR #137](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/137)). |
| US-O3 · Keep selected garments fixed | **implemented** | Tapping an outfit item toggles a persistent lock. A text request to keep an item applies only to the current edit and does not create a lock; the chat API supports multiple `locked_ids`. |
| US-O4 · Manage my style preferences | **implemented** | MY edits fit, moods and recorded colours. Recommendation requests use the primary fit and selected styles; saved colours remain profile data, not a separate scoring input. A body profile enables body-based scoring; no body-aware on/off switch exists. |
| US-O5 · Product recommendations for wardrobe gaps | **Matching-item/search-link flow implemented in PR #36; wardrobe gap analysis in PR #76** | Selecting a saved garment produces matching attributes, up to three matching owned garments, and a Musinsa search shortcut. 옷장 분석 recommends up to three garment types the whole wardrobe lacks. |
| US-O6 · Tell StyleMate what I think of an outfit | **Home feedback implemented; chat feedback added in PR #37** | Home and chat results support like/dislike feedback. Chat ratings are stored separately by account and garment combination. The server recalculates taste from recorded feedback and returns the updated weights for storage on the device. |
| US-O7 · Keep an outfit in my 코디북 | **implemented** | Saving, browsing and removing saved outfits in the 코디북 tab. PR #82 adds slide/list views, preserved browsing state, fitting-status actions and removal confirmation. Iteration 5: one entry per garment combination ([PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94)) and the 홈 save state re-checked on return ([PR #102](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/102)). |

Shoes are registered in the wardrobe but are not part of a recommended outfit in this iteration: the
training data contains no footwear (Design Documentation §5.2).

#### US-O1 · Get an outfit from my own wardrobe

*As a user, I want to receive outfit recommendations made from clothes I actually own, so that I can decide what to wear without buying additional items.*

| # | Acceptance criterion |
|---|---|
| O1-1 | **Given** I have enough registered clothing items, **when** I request an outfit recommendation, **then** every recommended garment corresponds to an item saved in my wardrobe. |
| O1-2 | **Given** relevant context such as weather, occasion, preferred fit, style, or body measurements is available, **when** an outfit is generated, **then** the system considers that information. |
| O1-3 | **Given** I select a particular registered garment, **when** I request an outfit around it, **then** the selected garment is included whenever a valid combination exists. |
| O1-4 | **Given** my wardrobe does not contain enough suitable items, **when** a complete outfit cannot be generated, **then** the system explains the limitation instead of presenting unregistered garments as owned. |
| O1-5 | **Given** enough registered clothes, **when** I open the home tab, **then** I receive **three** outfits rather than one, I can step through them, and asking again returns outfits that differ from the ones I have already been shown. |
| O1-6 | **Given** the weather service is reachable, **when** outfits are generated, **then** today's apparent temperature and precipitation are used to decide which garment combinations are suitable, and the temperature band is shown with the outfit. If the weather cannot be retrieved, recommendation still runs on a stated default temperature. |
| O1-7 | **Given** a recommended outfit, **when** I look at it, **then** each garment is shown with how it fits my body and the outfit is accompanied by the reasons it was chosen, so that a recommendation I disagree with is explained rather than opaque. |
| O1-8 | **Given** three recommended outfits, **when** I swipe between them, **then** each card shows its own 어울림 rating as 0.5–5 stars and the details below follow the card in view; 새로 추천 replaces all three, and a wardrobe too small for three different outfits shows one with a note to add clothes. |
| O1-9 | **Given** I pick a region from the weather line on 홈, **when** outfits are generated, **then** that region's weather is used and shown, and the choice is kept for my account on this device. |
| O1-10 | **Given** I connected the phone calendar in MY → 캘린더 연동, **when** I open 홈, **then** only today's events that name an occasion (출근, 데이트, 운동, 여행, 모임) are shown; event titles stay on the device and only the occasion word is sent. If the permission is denied, the switch links to the app settings. |
| O1-11 | **Given** I skipped body analysis in onboarding, **when** I open 홈 or the chat, **then** I still receive outfits based on my preferred fit and styles, nothing is filtered out by guessed measurements, the shown score does not count the missing body score, and a short row offers body analysis. |
| O1-12 | **Given** a request fails, **when** the error is shown, **then** it says what happened (no connection, slow response, busy or unavailable server, server error, unreadable response) and what to do next; a failed refresh keeps the outfits on screen and shows the reason. |
| O1-13 | **Given** I tap 새로 추천, **when** a new set arrives, **then** its first outfit differs from the previous first outfit whenever my wardrobe allows it; every outfit's shown score is unchanged by this ordering ([PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94)). |
| O1-14 | **Given** an outfit on 홈 or in 코디북, **when** it is shown, **then** its garments appear as one styled look without photo backgrounds: outerwear behind on the left, the top over it and the bottom under the top's hem, each at its real length and slightly tilted, so it reads as one person's outfit ([PR #112](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/112)). |
| O1-15 | **Given** a styled look, **when** I hold it, **then** its garments spread apart so layered details can be seen, and they return when I let go; a tap or a swipe works as before. After 5 s on one outfit a small tip ("꾹 눌러 옷을 펼쳐 보세요") appears briefly, at most four times per screen and session and once per outfit ([PR #125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125)). |
| O1-16 | **Given** I open the weather region, **when** the sheet appears, **then** it shows a map of South Korea with each listed region's live temperature; typing filters the list by name or initial consonants, and 찾기 searches places nationwide down to neighbourhoods. A searched place can be kept as my region and stays after a restart ([PR #125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125)). |

#### US-O2 · Refine an outfit through conversation

*As a user, I want to refine an outfit through natural-language conversation, so that I can adjust my styling without starting over.*

| # | Acceptance criterion |
|---|---|
| O2-1 | **Given** I have a current outfit, **when** I request a change such as "Make it more casual," **then** the system returns a revised outfit reflecting the request. |
| O2-2 | **Given** I ask to change only one part of an outfit, **when** the outfit is revised, **then** unrelated garments remain unchanged whenever possible. |
| O2-3 | **Given** I make multiple consecutive requests in an active chat, **when** each request is processed, **then** the system preserves the latest outfit, my tapped locks, and relevant conversation context. A text-only keep applies to the current edit only. |
| O2-4 | **Given** a requested change cannot be satisfied using registered garments, **when** I submit the request, **then** the current outfit remains available and the system explains the limitation. |
| O2-5 | **Given** I name a day and a place, such as "내일 부산 여행 가는데 뭐 입지?", **when** the outfit is revised, **then** that day's forecast for that place (minimum and maximum temperature, and the chance of rain when rain is expected) is used and stated, with a note about an outer layer when the day's range is 10 °C or more. |
| O2-6 | **Given** the newest result is not what I wanted, **when** I tap 요청 취소 next to the rating and confirm, **then** the outfit and locks from before that request come back, the request leaves the conversation and its text returns to the input. |
| O2-7 | **Given** a revised outfit, **when** I tap 코디북에 저장, **then** it is saved and the button shows 코디북에 저장됨; tapping it again removes the save. |
| O2-8 | **Given** a chat request changed the outfit, **when** the reply is shown, **then** 바뀐 이유 gives one line per changed garment tied to my request (for example "요청하신 더 밝은 색으로 바꿨어요 (블루 → 핑크)"); a garment is only called warmer if it got warmer ([PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94)). |
| O2-9 | **Given** an outfit in the chat, **when** I ask "코디북에 저장해줘" (or "이거 담아줘", "찜해줘"), **then** that outfit is saved to 코디북 through the same path as the star; "밝게 바꾸고 저장해줘" saves the edited outfit, a failed edit saves nothing, and taking a save back stays with the star. *In review: [PR #137](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/137).* |

#### US-O3 · Keep selected garments fixed

*As a user, I want to keep specific garments fixed while changing the rest of an outfit, so that StyleMate respects the clothing choices I have already made.*

| # | Acceptance criterion |
|---|---|
| O3-1 | **Given** a recommended outfit, **when** I tap a garment to lock it, **then** it stays fixed for subsequent revisions until I unlock it. Asking in text to keep a garment preserves it for that edit only and does not turn on the lock. |
| O3-2 | **Given** one or more garments are locked, **when** I request another outfit modification, **then** the locked garments remain unchanged unless I explicitly unlock them, including confirming an unlock before a requested replacement. |
| O3-3 | **Given** a new request conflicts with a locked garment, **when** both constraints cannot be satisfied, **then** the system asks before unlocking it rather than silently replacing the locked garment. |

#### Conversational editing implementation note

Conversational editing implements US-O2 and US-O3 on `develop`. The flow
starts from the current outfit on 홈 through 대화로 수정하기 and keeps a separate in-memory conversation
for each home outfit. It shows the current outfit, requests and responses, changed garments, and the
revised outfit. Users can select a direction button, type a request, undo a revision, or explicitly
save a result to 코디북. Loading and retry actions are shown for requests and saves.

The distinction between two kinds of “keep” is important for O3-1. **A text-only keep request applies
to the current edit only.** For example, “바지는 그대로,
상의만 밝게” keeps the pants for that edit but does not lock them for the next turn. A user **taps the
garment card to lock it persistently** and taps again to unlock it. If a later request would change a
locked garment, the app asks for explicit unlock confirmation; it never silently adds or removes a
lock based on the model's interpretation. This behavior follows the chat UI decision made during
implementation and is covered by the chat tests.

| Area | Behavior |
|---|---|
| Quick changes | Direction buttons such as brighter, warmer and more formal use the existing recommendation engine without a language-model call. |
| Free text | The backend uses Gemini or OpenRouter, selected by server configuration, to structure the current request into change/keep slots and styling directions. Model credentials stay on the backend. |
| Preview and errors | `POST /api/outfits/chat/` returns a revised outfit without saving it. If no suitable registered garment exists, the current outfit remains; model or network failures keep the request available for retry. |
| Save | `POST /api/outfits/` receives garment IDs, `source: "chat"`, and a stable `chat_save_id`. A repeated save with that ID returns the existing outfit instead of adding a duplicate. |
| Account and session | The API requires login and uses only the signed-in account's wardrobe. Chat history and locks stay in app memory during the active session and are not restored after app process termination. |

#### US-O4 · Manage my style preferences

*As a user, I want to review and update my styling preferences, so that future outfit recommendations reflect my current taste.*

| # | Acceptance criterion |
|---|---|
| O4-1 | **Given** saved preferences, **when** I open MY, **then** I can review and edit fit/mood choices and recorded colours through their preference editors. |
| O4-2 | **Given** I change fit or mood, **when** saving succeeds, **then** subsequent recommendation requests use the saved primary fit and selected styles. Recorded colours remain profile data rather than an additional recommendation input. |
| O4-3 | **Given** a saved body profile, **when** I request an outfit, **then** available body measurements can inform fit and silhouette scoring. There is no separate body-aware styling switch. |
| O4-4 | **Given** no body profile, **when** my wardrobe has suitable garments, **then** recommendations remain available using the other supported context; MY offers body analysis as an optional upgrade. |

#### US-O5 · Get product recommendations for wardrobe gaps

*As a budget-conscious user, I want product recommendations only when they meaningfully complement my existing wardrobe, so that I can avoid unnecessary purchases.*

| # | Acceptance criterion |
|---|---|
| O5-1 | **Given** a useful garment type is missing from my wardrobe, **when** the system identifies a meaningful wardrobe gap, **then** it may suggest a product that addresses the gap. |
| O5-2 | **Given** my budget, style preferences, body profile, and wardrobe information are available, **when** a product is recommended, **then** the system considers the relevant information. |
| O5-3 | **Given** a product is suggested, **when** I view the recommendation, **then** the system explains how the product coordinates with clothes I already own. |
| O5-4 | **Given** no meaningful wardrobe gap is identified, **when** I use StyleMate, **then** purchasing new clothing is not required or presented as necessary. |
| O5-5 | **Given** I select a saved top, bottom or outerwear item, **when** I choose Find matching items, **then** the system predicts the category, colour, fit and optional pattern of a matching garment. Tops lead to bottom recommendations; bottoms and outerwear lead to top recommendations. |
| O5-6 | **Given** suitable saved garments exist in my wardrobe, **when** the matching result is displayed, **then** it includes up to three matching garments from my account, ranked using the model's category, colour and fit predictions. |
| O5-7 | **Given** a matching result, **when** I press the Musinsa shortcut, **then** the app opens a search URL containing the predicted attributes as its keyword. |
| O5-8 | **Given** a matching result, **when** I read its explanation, **then** I can see the recommended attributes and the colour/fit probabilities among the allowed model candidates. |
| O5-9 | **Given** the matching request fails, **when** the error is displayed, **then** I can retry the request or close the popup. |
| O5-10 | **Given** my wardrobe has at least one top, one bottom and four tops, bottoms and outerwear in total, **when** I press 옷장 분석, **then** the system recommends up to three garment types that match several of my garments and that I do not already own. |
| O5-11 | **Given** a wardrobe gap is shown, **when** I read it, **then** I can see how many of my garments it matches, those garments, and a Musinsa search shortcut. |
| O5-12 | **Given** no garment type is missing or my wardrobe is too small, **when** the analysis finishes, **then** the system says so instead of suggesting a purchase. |
| O5-13 | **Given** the analysis fails, **when** the error is displayed, **then** I can retry or close the popup. |

**Status of O5-1 to O5-4.** Implemented in PR #76 through 옷장 분석 (O5-10 to O5-13): it finds garment types the whole wardrobe lacks (O5-1), shows the owned garments each one matches (O5-3), and does not suggest a purchase when nothing is missing (O5-4). O5-2 is partly covered: style and fit preferences and the wardrobe are used, but budget and the body profile are not. The result is a Musinsa search link, not a specific product. User acceptance testing of US-O5 (UAT-5) covers O5-5 to O5-9 only.

#### US-O6 · Tell StyleMate what I think of an outfit

*As a user, I want to mark a recommended outfit as liked or disliked, so that later recommendations move
towards the clothes and combinations I actually wear.*

| # | Acceptance criterion |
|---|---|
| O6-1 | **Given** a recommended outfit, **when** I tap 좋아요 or 별로예요, **then** the choice is recorded for that outfit and the attributes of all of its garments move my taste weights in that direction, so that similar outfits rise or fall together. |
| O6-2 | **Given** I have already marked an outfit, **when** I tap the same button again, **then** the mark is cleared and the taste weights stop being changed by it. |
| O6-3 | **Given** I tap 별로예요 on the home recommendation screen, **when** the feedback is recorded, **then** the next outfit of the current set is shown. |
| O6-4 | **Given** the request fails, **when** the feedback cannot be recorded, **then** the outfit keeps its previous mark and a message explains it; my earlier feedback is not lost. |
| O6-5 | **Given** a revised outfit in chat, **when** I tap like or dislike, **then** the feedback is stored for my account and garment combination and the updated taste weights are saved on the device. |
| O6-6 | **Given** an active feedback choice in chat, **when** I tap the same button again, **then** the feedback is cleared and taste is recalculated with that chat rating removed while preserving other recorded feedback. |
| O6-7 | **Given** a feedback request is running, **when** I tap again, **then** the app prevents duplicate submission. |
| O6-8 | **Given** a feedback request fails, **when** the error is shown, **then** the previous feedback and taste state are preserved. |
| O6-9 | **Given** an evaluation period and an explicit participant list, **when** chat satisfaction is aggregated, **then** the system calculates likes / (likes + dislikes) from each participant's latest in-chat rating per garment combination. Cancelled ratings, home/Codi Book ratings and ratings outside the selected scope are excluded. |
| O6-10 | **Given** I previously rated a garment combination in chat, **when** the same combination appears on a chat result card again, **then** the app retrieves its saved chat rating before enabling the feedback controls. A failed lookup provides a retry action. |
| O6-11 | **Given** I rate a chat outfit and then save it to the Codi Book, **when** saving or feedback is retried, **then** the outfit is reused and its chat rating is counted once. |

#### US-O7 · Keep an outfit in my 코디북

*As a user, I want to save an outfit I like, so that I can wear it again without asking for a new
recommendation.*

| # | Acceptance criterion |
|---|---|
| O7-1 | **Given** a recommended outfit, **when** I save it through the save control, **then** it appears in 코디북 with its garment photos and name, and remains saved after the app restarts. |
| O7-2 | **Given** a saved outfit, **when** I remove its saved state, **then** it leaves 코디북 without deleting wardrobe garments. Removal from the 코디북 tab requires confirmation; cancelling that confirmation keeps it saved. |
| O7-3 | **Given** the 코디북 is empty or cannot be loaded, **when** I open the tab, **then** it shows guidance to save an outfit from the home tab, or an error with 다시 불러오기 respectively. |
| O7-4 | **Given** the same garments are already saved, **when** I save them again from 홈 or chat, **then** the existing entry moves to the top instead of a copy being added; older duplicates are hidden, not deleted ([PR #94](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/94)). |
| O7-5 | **Given** I removed an outfit in 코디북, **when** I return to 홈, **then** its card shows it as not saved, so one tap saves it again ([PR #102](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/102)). |


---

Saving the same garment combination from Home or chat keeps one visible Codi Book entry. Unsaving clears its saved copies, and Home refreshes the save state when it returns.

### 4.4 Login and onboarding

An account is required to use StyleMate. The app restores its encrypted session at startup; when there is none it shows only the login screen with a link to registration, and onboarding, the wardrobe, outfit recommendation and 마이프로필 are all reached after signing in. Garment capture and body-measurement requirements remain in their respective sections, with the integrated account and onboarding behavior specified here.

On `develop`, a valid account session is required before onboarding or service screens. Logout revokes the current database token before clearing the local session.

| Story | Implementation status (`develop`) |
|---|---|
| US-L1 Create an account and sign in | Implemented. Full-screen login is the app's entry point, with a link to registration. |
| US-L2 Keep and end my login | Implemented. Expiry, revocation and logout return the app to the login screen instead of to guest data. |
| US-L3 Keep account data separate | Account isolation implemented through owner-filtered APIs and account-scoped local state. |

| US-L5 Edit my style and open body details | Implemented. MY provides the profile overview and explicit preference editors; account ID and logout are in account settings. |
| US-N1 Start with optional onboarding | Implemented, inside the signed-in account. The welcome screen no longer offers a login link. |
| US-N2 Resume and finish setup | Implemented, except that setup can no longer be finished without an account. |

#### US-L1 · Create an account and sign in

*As a user, I want to create an account with an app-specific ID and password, so that I can access my own saved information.*

| # | Acceptance criterion |
|---|---|
| L1-1 | **Given** no valid saved login, **when** I start the app, **then** the login screen is the only screen available and provides ID, masked password, login and a 회원가입 link. It has no close action, because the app cannot be used without an account. |
| L1-2 | **Given** the registration screen, **when** I provide a unique ID of 4–20 lowercase English letters, digits or underscores, a password of 8–64 characters and matching confirmation, **then** registration signs me in and continues to onboarding, or to 홈 if this account has already finished setup. No name, email or phone number is required. |
| L1-3 | **Given** invalid credentials or registration input, **when** I submit, **then** I receive an actionable error and can correct my input. Unknown IDs and wrong passwords use the same login error. Submission is disabled while a request is running. |

Social login, password recovery and account deletion are outside this feature.

#### US-L2 · Keep and end my login

*As a user, I want to remain signed in after reopening the app and be able to log out, so that I control when my account is used.*

| # | Acceptance criterion |
|---|---|
| L2-1 | **Given** a valid saved login, **when** I reopen the app, **then** my account is restored without entering the password again. Login expires 30 days after issuance; ordinary use does not extend that period. |
| L2-2 | **Given** an expired or revoked login, **when** the app checks it or an account request is rejected, **then** account screens are cleared and the app returns to the login screen with a re-login notice. A temporary connection failure alone does not log me out. |
| L2-3 | **Given** I select 로그아웃, **when** the server confirms it, **then** this login ends and the app returns to the login screen. If logout fails because of connectivity, I remain signed in and can retry. Other devices' logins are not ended. |

#### US-L3 · Keep account data separate

*As a user, I want my saved information and screen state to remain separate from another account's records.*

Account APIs and local caches are scoped to the signed-in user.

| # | Acceptance criterion |
|---|---|
| L3-1 | **Given** I am signed in, **when** I save preferences, reviewed body measurements, garments or outfits, **then** they are stored in my account on the backend, so they survive reinstalling the app and are not lost when device data is cleared. |
| L3-2 | **Given** I sign in, sign out or switch accounts, **when** the active identity changes, **then** displayed records belong to that account and the previous account’s screen state and ViewModels are discarded. |
| L3-3 | **Given** an offline device, **when** I open the cached profile, wardrobe metadata or garment-editor options of the account I am signed in to, **then** they can still be displayed. Login, new AI analysis and account saves require a server connection; account photos and saved outfits are not available offline. |



#### US-L5 · Edit my style and open body details

*As a user, I want my fit, mood and color choices together in My Profile, so that I can update my preferences even without a body analysis.*

| # | Acceptance criterion |
|---|---|
| L5-1 | **Given** MY, **when** I open the combined fit/mood editor and change selections, **then** the account values change only after a successful 저장하기. Leaving with unsaved changes offers 계속 수정 and 버리기; a failed save preserves the draft for retry. |
| L5-2 | **Given** a new profile, **when** I open favorite colors, **then** the list starts empty. I can explicitly save up to eight distinct colors; leaving with the back arrow discards edits. |
| L5-3 | **Given** the body-information entry in MY, **when** I open it, **then** a separate screen shows saved measurements with the onboarding reference figure, or offers analysis if no profile exists. The figure is identified as an example rather than a reconstruction of my body. Deleting body information does not delete style preferences. |

These requirements cover preference storage and editing. Recommendation behavior and conversational styling remain in §4.3.

#### US-N1 · Start with optional onboarding

*As a new user, I want a short setup that I can skip, so that I can enter the app before completing every profile and wardrobe detail.*

| # | Acceptance criterion |
|---|---|
| N1-1 | **Given** incomplete onboarding, **when** I sign in, **then** I see welcome, fit, mood, optional body input/results, wardrobe setup/registration and completion in an eight-step flow. The shared header has one skip action at the upper right. |
| N1-2 | **Given** the fit step, **when** it first opens, **then** nothing is selected and every choice can be deselected. Continuing with no selection confirms regular. Skipping body analysis also skips its result screen. |
| N1-3 | **Given** wardrobe setup, **when** I add clothes, **then** the app shows top, bottom and outerwear counts in equal-width columns with dividers. Two tops, two bottoms and one outerwear item are suggestions, not completion requirements. Registration repeats through Step 7 and returns to Step 6; shoe registration is not recommended in this onboarding flow. |

#### US-N2 · Resume and finish setup

*As a user, I want to continue an interrupted setup and finish it without filling in every detail, so that partial setup does not block use of the app.*

| # | Acceptance criterion |
|---|---|
| N2-1 | **Given** I close the app partway through setup, **when** I reopen it, **then** the last saved step, selections, numeric body input, analysis result and garment-editor draft can be restored. Body photos must be selected again; a missing temporary capture requires retaking the photo. |
| N2-2 | **Given** I skip all optional setup, **when** I finish, **then** onboarding does not repeat. Recommendations do not require body analysis; missing suitable tops/bottoms produce wardrobe guidance, while missing body data offers an optional analysis entry. |
| N2-3 | **Given** the completion screen, **when** I tap 홈으로 가기, **then** the entered account information is retained and onboarding is not shown again. The summary shows preferences, garment count and whether body information is saved, with guidance when a top or bottom is still needed. |
| N2-4 | **Given** an account with established profile information or registered garments and no onboarding draft in progress, **when** its setup state is resolved, **then** onboarding is not repeated unnecessarily. A new account's default regular fit alone does not count as completed setup. |
| N2-5 | **Given** onboarding in progress, **when** I save partial information or return to setup, **then** unfinished preference and garment-editor drafts remain available rather than being treated as completed onboarding. |

### 4.5 Virtual fitting

Delivered through [issue #33](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/33) and [PR #66](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/66). Virtual fitting produces a 2D outfit preview using Nano Banana 2.1 through OpenRouter. The selected-model design is in [[Design Documentation]] §7.2; model comparisons are in [[Testing Documentation]] §3.7.

#### US-F1 · Preview an outfit on a person

*As a signed-in user, I want to see recommended clothes worn on my photo or a representative virtual model, so that I can judge the outfit as a whole.*

| # | Acceptance criterion |
| --- | --- |
| F1-1 | **Given** an outfit in Today's Outfit or Codi Book, **when** I select Virtual fitting, **then** a full-screen modal offers a gallery photo and a virtual model with similar proportions. |
| F1-2 | **Given** I select a photo source, **when** I continue, **then** the screen explains photo transmission to OpenRouter/Google before any upload. Cancelling the picker creates no job. |
| F1-3 | **Given** a body profile with gender, height and weight, **when** I choose a virtual model, **then** the app selects from 49 bundled photos: 21 male references at 160–190 cm in 5 cm steps with three builds, and 28 female references at 150–180 cm in 5 cm steps with four builds, including a very slender category. It selects the nearest height, then the closest relative weight; a 168 cm / 44 kg female profile selects 170 cm / 45 kg. Missing inputs open the basic body form. These are representative silhouettes, not measured body reconstructions ([PR #143](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/143)). |
| F1-4 | **Given** valid person and original garment photos, **when** generation starts, **then** top-only, bottom-only and combined outfits are supported. Outerwear is included with a top and bottom. The API accepts open/closed-front instructions; the current app defaults to open. |
| F1-5 | **Given** I pick a gallery photo, **when** it shows no person (a garment photo, a screenshot), **then** no paid generation starts and I am asked for a photo with a person; when the outfit has bottoms and the photo does not show the legs, I am asked for a full-body photo ([PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114)). |

#### US-F2 · Continue using the app while fitting is generated

*As a user, I want generation to continue in the background and receive an optional completion notification, so that a long image request does not block other features.*

| # | Acceptance criterion |
| --- | --- |
| F2-1 | **Given** the app accepts my request, **when** photo preparation finishes, **then** generation continues in the background and a short message explains that fitting is being created. Reopening a pending job does not submit it again. |
| F2-2 | **Given** I have not saved an alert preference, **when** I open fitting, **then** completion alerts default to ON. A saved OFF choice persists across outfits and app restarts for the same account. |
| F2-3 | **Given** Android 13 or later needs notification permission, **when** I explicitly enable alerts in the fitting setup before generation, **then** the app requests system permission. Denial saves OFF. Opening a completed result does not request permission or show an alert-setting control. |
| F2-4 | **Given** an accepted job and a temporary connection failure, **when** the worker resumes, **then** it polls the saved job instead of paying for another generation. An expired or lost job shows a recoverable error. |
| F2-5 | **Given** a fitting started, **when** it runs, **then** the screen stays on a loading view with a scan line over the photo being dressed, a progress bar and the time left, and the result is revealed by the line from top to bottom. If I leave, a small card over the tabs follows every running or unopened fitting; a finished card can be swiped away. At most 3 fittings run at once per account ([PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114)). |
| F2-6 | **Given** an outfit on 홈 or in 코디북, **when** its fitting is running or done, **then** its fitting button shows 피팅 생성 중 or 피팅 결과 보기 on both screens ([PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114)). |

#### US-F3 · Reopen and save a completed preview

*As a user, I want to reopen a generated preview and save it to my gallery, so that I do not need to generate it repeatedly.*

| # | Acceptance criterion |
| --- | --- |
| F3-1 | **Given** a result for the same outfit and photo source, **when** I reopen fitting, **then** the stored result appears. Tapping a completion notification opens the corresponding result. |
| F3-2 | **Given** a completed result, **when** I select Save, **then** the image is published to my gallery; Confirm closes the modal while retaining the private cached result. |
| F3-3 | **Given** logout or an account change, **when** another account opens fitting, **then** the previous account's job, result and notification cannot reveal its image. |
| F3-4 | **Given** an invalid photo, incomplete outerwear outfit, server limit or provider failure, **when** fitting cannot finish, **then** the app shows actionable guidance and keeps the existing outfit actions available. |
| F3-5 | **Given** a fitting result for some garments and a photo source, **when** the same garments come back under another outfit (a new 홈 set, another 코디북 entry), **then** the result is found again; other garments, a replaced photo or another person never reuse it ([PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114)). |
| F3-6 | **Given** a result, **when** I choose 다른 사진이나 모델로 입혀보기, **then** I can pick another gallery photo or virtual model, and 이전 결과 보기 returns to the kept result ([PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114)). |

### 4.6 Core-flow usability

The following requirements describe the usability improvements merged into `develop` in PR #82. They supplement the frozen UAT criteria; the current implementation gaps and UI deviations are listed at the start of §4.

#### US-U1 · Keep unfinished input while navigating

*As a user, I want unfinished edits and selected photos to remain available during navigation, so that I can continue without entering them again.*

| # | Acceptance criterion |
|---|---|
| U1-1 | **Given** an unfinished garment or MY preference edit, **when** I switch tabs and return within the same signed-in account, **then** the entered values remain available. |
| U1-2 | **Given** unsaved changes, **when** I leave an editor through its back action, **then** I can continue editing or explicitly discard the changes. A failed save preserves the input for retry. |
| U1-3 | **Given** selected body photos, **when** I cancel a picker or open and return from the capture guide, **then** existing photos and numeric input remain. Removing one photo does not remove the other. |

#### US-U2 · Register garments without a wearer

*As a user, I want to register clearly visible clothes from a photo of the garments themselves, so that wearing them is not required for photo registration.*

| # | Acceptance criterion |
|---|---|
| U2-1 | **Given** a photo containing standalone garments or one person, **when** detection succeeds, **then** supported garment candidates are presented for selection and review under the existing category and candidate-count limits. |
| U2-2 | **Given** a photo containing no person, **when** candidates are detected, **then** no wearer-based fit, length or body measurements are inferred from that photo. |
| U2-3 | **Given** multiple people, no identifiable supported garment or an analysis failure, **when** registration cannot continue, **then** the app explains the problem and offers recovery without showing the garments as saved or automatically repeating a paid request. |

#### US-U3 · Continue a styling conversation

*As a user, I want follow-up answers to retain their context and revision results to be clear, so that I can refine an outfit without repeating my request.*

| # | Acceptance criterion |
|---|---|
| U3-1 | **Given** conditions grouped by brightness, warmth, formality and fit, **when** I select another condition in the same group, **then** it replaces the previous choice; selecting the active choice clears it. Selecting conditions or closing the selector does not send a request. |
| U3-2 | **Given** an unresolved clarification question, **when** I answer with a short response such as “anything,” **then** the original request and relevant clarification context remain available when interpreting my answer. |
| U3-3 | **Given** an outfit without outerwear and locked existing garments, **when** I explicitly request an outerwear addition, **then** suitable owned outerwear can be added while preserving those garments. If no candidate exists, the current outfit and locks remain; an unrelated garment does not need to be unlocked. |
| U3-4 | **Given** a revision response, **when** it is displayed, **then** changed garments and an unchanged result are distinguishable. Revision history, save state and recovery actions remain available. |

#### US-U4 · Keep my place in Codi Book

*As a user, I want to switch between an overview and a larger outfit preview, so that I can find and revisit saved outfits easily.*

| # | Acceptance criterion |
|---|---|
| U4-1 | **Given** saved outfits, **when** I open 코디북, **then** I can switch between slide and list views. Selecting a list item opens that outfit in slide view. |
| U4-2 | **Given** a selected outfit and view mode, **when** I change views or leave and return to the tab within the same account, **then** the selection and browsing state are preserved. |
| U4-3 | **Given** a fitting job or cached result for an outfit on this device, **when** I browse it, **then** its fitting action reflects the existing state. Switching views does not start another generation. |

#### US-U5 · Know when the connection is the problem

*As a user, I want to see whether my phone is offline or the server is down, so that I know whether to wait or check my connection.*

*In review: [PR #134](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/134) (issue #133).*

| # | Acceptance criterion |
|---|---|
| U5-1 | **Given** no internet connection, **when** 홈, 옷장 or 코디북 cannot load, **then** one clear state says "인터넷에 연결되어 있지 않아요" with a 다시 시도 button, instead of a failed message on every garment. |
| U5-2 | **Given** the phone is online but the server cannot be reached, **when** a screen fails, **then** it says "서버와 잠시 연결이 끊겼어요"; request-specific errors keep their own message. |
| U5-3 | **Given** a screen in that state, **when** the connection returns, **then** it retries by itself once; content already on screen stays, with a slim notice above it. |

### 4.7 In-app satisfaction ratings

Issue [#106](https://github.com/snuhcs-course/swpp-2026-project-team-14/issues/106). Users rate three core features right after using them, so that the beta evaluation has the users' own judgement next to the measured usage data (Testing Documentation §5.4).

#### US-R1 · Rate a feature I just used

*As a user, I want to rate the wait, quality and convenience of a feature right after I use it, so that the team improves what matters to me.*

| # | Acceptance criterion |
|---|---|
| R1-1 | **Given** the server allows a prompt, **when** an outfit refresh on 홈 succeeds, a new garment (camera or worn-photo batch) is saved to 옷장, or a virtual-fitting result is first displayed, **then** a rating dialog for that feature appears about 5 s, immediately or about 2 s later, respectively. The first automatic load of 홈, garment edits, failed or cancelled tasks and garment registration during onboarding do not show it. |
| R1-2 | **Given** the rating dialog, **when** I tap or drag across five stars, **then** 대기시간, 완성도 and 편의성 are each set from 0 to 5 in 0.5 steps. Each starts at 0 and shows its value. |
| R1-3 | **Given** the rating dialog, **when** I tap outside it or press Back, **then** it stays open. It closes only with 건너뛰기 or 제출. |
| R1-4 | **Given** I select 제출, **when** the rating is saved, **then** the same feature is not rated again on this account for 12 hours. **Given** I select 건너뛰기, **then** nothing is saved and the next use of the feature can ask again. |
| R1-5 | **Given** I check "같은 평가 다시 보지 않기", **when** I select 건너뛰기 or 제출, **then** that feature is never rated again on this account; the other features are unaffected. |
| R1-6 | **Given** a rating is waiting to be shown or is shown, **when** another feature finishes, **then** only one dialog appears. Leaving 홈 before the delay ends cancels its dialog; reopening the same fitting result does not ask again. |
| R1-7 | **Given** no connection, **when** I submit or skip, **then** the answer is queued for the signed-in account and sent once the connection returns. |

## 5. Non-functional Requirements

### 5.1 Body analysis

| ID | Requirement | Target | Iteration 1 status |
|---|---|---|---|
| NFR-B1 | **Response latency** | Results within 5 s of tapping 분석하기 (Wi-Fi, server path). | About 0.5 s of server time per analysis on a laptop CPU once the model is loaded. Not yet measured on the deployed server. |
| NFR-B2 | **Accuracy** | Lengths within 2.5 cm and chest/waist/hip within 4 cm of a tape measure, for photos in underwear or tight clothing. | Synthetic 3D bodies: mean error 0.55 cm (98.7 % accuracy). Validation with real photos and tape measurements is planned. |
| NFR-B3 | **Robustness** | Every unusable photo gets a specific retake hint; no input crashes the server. | Stress-tested with 11 image formats, sizes from 30×40 to 6000×8000, and broken or wrong photos: no server errors. |
| NFR-B4 | **Honest results** | Loose clothing never silently produces wrong numbers: it is detected and the user is warned. | Detection on held-out synthetic bodies: loose tops 100 %, loose bottoms 96 %, false alarms ≤ 1.1 %. |
| NFR-B5 | **Privacy** | Photos never persisted and never sent to third parties; HTTPS in production. | Photos are processed in memory only; the app strips photo metadata (EXIF) before upload. |
| NFR-B6 | **Cost** | No per-analysis cost; runs on the team's CPU-only server (the SNU course server since PR #27; an Azure for Students VM with 2 vCPU and 8 GiB before that). | Open-source models only; about 340 MiB memory per server process. |
| NFR-B7 | **Inclusive language** | Insights never use weight, health or "obesity" wording. | Checked by unit tests. |
| NFR-B8 | **Savable measurements** | Every value the edit dialog accepts is also accepted by the server; ranges refuse only impossible values. | *In review* ([PR #138](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/138)): server and app share one range table, checked by `tests/test_body_ranges.py` (four extreme but real bodies accepted; -5, 999, 0, 300 refused) and `SavableRangeTest`. |

### 5.2 Wardrobe

| ID | Requirement | Target | Iteration 1 status |
|---|---|---|---|
| NFR-W1 | **Responsive capture** | Keep the camera usable while point detection runs; avoid displaying points from an outdated camera position. | Detection runs asynchronously. Old or mismatched results are discarded. Near-real-time updates depend on the network and server; deployed latency has not been benchmarked. |
| NFR-W2 | **Reviewable measurements** | Let users inspect points and correct values before saving. | Automatic and manual point selection, editable cm values and measurement-source data are implemented. Accuracy against tape measurements has not been established. |
| NFR-W3 | **Recoverable failures** | A failed analysis or save must not silently appear successful or unnecessarily discard the current input. | Progress and error states are shown; photos or edited values remain available for retry. |
| NFR-W4 | **Consistent interaction** | Use the same typography, spacing, cards and primary actions as body analysis. | The wardrobe reuses the shared theme and screen components. |
| NFR-W5 | **Controlled image and credential handling** | Keep AI credentials on the backend and define photo processing and retention. | Landmark preview frames go to the backend. Original garment/worn-photo understanding uses OpenRouter (`OPENROUTER_VISION_MODEL`); optional flat-lay reconstruction uses its image API separately. Owner-linked drafts and normalized photos persist on server storage. The client may hold temporary capture/review files and per-account metadata caches. Stored-photo access requires the owner token; server-normalized photos have metadata removed. |

#### Photo analysis update (PR #49)

PR #49 introduced the OpenRouter understanding path described in NFR-W5. The following controls apply to that current path.

| ID | Requirement | Target | Current status |
|---|---|---|---|
| NFR-W6 | **Bounded analysis concurrency** | Bound simultaneous external analyses and reject excess requests without accumulating a queue; keep CPU landmark inference under a separate limit. | Implemented: ordinary and worn-photo analyses share a per-process limit of two by default, configurable from one to four. Excess requests return AI_BUSY. CPU landmark inference retains its separate one-request limit. |
| NFR-W7 | **Controlled paid requests** | A failed analysis must not trigger an automatic paid retry or a fallback call to another provider. | Implemented: OpenRouter failures are returned without automatic retries or provider fallback. Credit shortages, rate limits and configuration failures produce distinct error codes, with safe Android guidance (§6.2); provider details and credentials are not exposed to the user. |
| NFR-W8 | **Background-free photos off the save path** | Saving a garment must not wait for background removal, and a failed removal must not fail the save. | Implemented ([PR #109](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/109)): the save returns in about 0.02 s and the PNG appears about 1 s later on a single background worker; an unclear photo still saves. 47 garments were back-filled with `make_cutouts` in 15.6 s locally. |

### 5.3 Outfit recommendation and conversational styling

| ID | Requirement | Target | Implementation status |
|---|---|---|---|
| NFR-O1 | **Wardrobe grounding** | Every garment presented as owned must reference a saved wardrobe item. The system must not fabricate unregistered garments. | Implemented: outfits are assembled from the owner's `saved=true` garments only, each outfit member is a foreign key to a garment row, and a request whose garments changed category while being scored is rejected (`409`) instead of stored. |
| NFR-O2 | **Constraint preservation** | Tapped locks must remain unchanged until the user explicitly unlocks them. A request targeting one outfit slot should not unnecessarily modify other slots; text-only keep must not create a persistent lock. | Implemented: `locked_ids` constrain candidate selection and outfit construction; a conflicting change asks for unlock confirmation. Text keep applies to one edit. |
| NFR-O3 | **Conversation continuity** | The latest outfit, tapped locks, and relevant context must remain available throughout an active refinement session. | Implemented: chat sessions are kept per home outfit in app memory across navigation and rotation. They are not stored in the server database or restored after app process termination. |
| NFR-O4 | **Response latency** | A normal outfit recommendation or refinement request should complete within 10 seconds under stable network conditions. | Met on the course server (load test, Testing Documentation §2.3): p50 54 ms and p95 77 ms from 3 to 24 requests per second with no failed request. Of the 66 ms average at 1 request per second, the recommendation calculation takes about 9 ms. PR #72 also caches the weather (Open-Meteo took about 1.4 s per call; about 20 ms from the cache) and raises gunicorn from 2 to 8 threads so that a long garment analysis or chat call no longer blocks light requests. |
| NFR-O5 | **Recoverable failures** | Failed recommendation or chat requests must preserve the last valid outfit and active constraints, allowing the user to retry. | Implemented for recommendation, feedback, saving and chat: the outfit on screen is kept and failures are explained with a retry action (§6.3). |
| NFR-O6 | **Preference consistency** | Saved fit, style, and body-profile settings should be applied consistently unless overridden by an explicit request. | Implemented: the preferred fit and styles from 마이프로필 and the body profile are sent with every request and enter the score directly (fit match, silhouette rules, style context for the model). |
| NFR-O7 | **Purchase restraint** | Outfit recommendations must remain usable without purchasing new items. External shopping suggestions are optional and opened at the user's request from a selected wardrobe item. | Wardrobe-based outfit recommendations remain available. PR #36 adds user-triggered matching recommendations and a shopping search shortcut. |
| NFR-O8 | **Variety** | Repeated requests must not return the same outfits, and outfits within one response must differ. | `seen_keys`, MMR, recent-garment penalties and leading-card rotation diversify recommendations while keeping display scores unchanged. |
| NFR-O9 | **Explainability** | A recommendation must state why it was chosen and how each garment fits, without judging the user's body. | Implemented: each outfit carries a 0–100 score with its five components, Korean reasons and a per-garment fit note; wording about the body is styling-only, which unit tests check. The app shows the score as half-step stars, calibrated against 3,000 recommended outfits so a typical pick reads 4.5 (Design Documentation §5.4). |
| NFR-O10 | **Base recommendation cost** | Ordinary outfit recommendation must not depend on a paid language-model call. | Implemented: compatibility statistics and the 1.8 MB ONNX model run on the server's CPU. Free-text chat interpretation is a separate model call; direction buttons do not call a language model. The signed-in user's body profile is stored as account data, while chat previews are not saved as outfits. |
| NFR-O11 | **Chat-intent interpretation quality** | Fixed-case pass rate ≥ 80%, critical errors = 0, and format errors = 0. Cases and criteria are committed before evaluation. | PR #39 evaluates 34 fixed cases: 33 passed (97.06%), with 0 critical errors and 0 format errors. |
| NFR-O12 | **Chat recommendation satisfaction** | At least 20 valid participant–garment-combination ratings, with likes / (likes + dislikes) ≥50%. Fewer than 20 valid ratings produce INCOMPLETE. | PR #37 implements period and participant filtering, separate in-chat rating records and the chat_satisfaction aggregation command. |
| NFR-O13 | **Recommendation rule compliance** | On 30+ fixed wardrobes, ≥ 95 % of outfits use only owned garments, fit the weather band, keep locked garments, exclude garments that are too small and do not repeat an outfit already shown. | Met: 342 / 360 = 95.0 % on 40 fixed wardrobes ([PR #80](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/80), Testing Documentation §3.9). 17 of the 18 failures come from leaving out light outerwear under 9 °C. |
| NFR-O14 | **Avoiding clearly bad outfits** | The engine scores a real outfit above the same outfit with one rule broken in ≥ 90 % of fixed pairs. | Met: 95 / 100 (all 75 weather breaks, 20 / 25 style breaks), Testing Documentation §3.9. |
| NFR-O15 | **Fair use of the place search** | Place search follows the OpenStreetMap Nominatim usage policy. | Implemented ([PR #125](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/125)): searches only on 찾기 (no autocomplete), at most one request a second from the server, results cached for a day, the app named in the User-Agent and © OpenStreetMap contributors shown. |

---

### 5.4 Login and onboarding

| ID | Requirement | Target | Current status |
|---|---|---|---|
| NFR-L1 | **Account isolation** | Only the authenticated owner can read or modify account data; identity changes must clear previous screen state. | Owner-filtered APIs and account-scoped storage/ViewModels implemented; foreign records are hidden. |
| NFR-L2 | **Credential handling** | Do not persist plaintext passwords or return password hashes to the app. Protect the persisted login credential. | Django password hashing, server token hashes and Android Keystore encryption implemented. |
| NFR-L3 | **Bounded authentication attempts** | Limit repeated failures without exposing whether an ID exists. | Five failures within five minutes lock the ID for five minutes; login/registration share 20 requests per IP per minute. |
| NFR-L4 | **Recoverable storage and network failures** | Preserve existing account caches and user input on failure; prevent duplicate account operations. | Atomic local replacement, explicit errors and stable save/request IDs. |
| NFR-L5 | **Consistent data retrieval** | A large account must not fail simply because its whole list exceeds one response limit. | Bounded paginated lists; replace the wardrobe cache only after every page succeeds. |
| NFR-L6 | **Authentication required for every service feature** | No screen or API may serve wardrobe, body, recommendation or profile data without a valid account token. | Implemented on `develop`: without a session the app shows only login/registration, and every `/api/` route except `auth/register/`, `auth/login/` and `/healthz/` requires a Bearer token. The guest service endpoints have been removed. |
| NFR-N1 | **Optional and resumable setup** | Setup completion is independent of body analysis and garment targets. | Separate per-account local progress/completion state and reusable body/wardrobe screens implemented. Since PR #27 setup runs inside an account, so it is no longer independent of registration. |
| NFR-N2 | **Consistent interaction** | Reuse the shared white background, black emphasis, neutral gray palette, typography and headers; avoid duplicate skip actions. | Shared components, one upper-right skip action and the Step 6 count layout are retained in the common theme. |

### 5.5 Virtual fitting

| ID | Requirement | Implemented specification |
| --- | --- | --- |
| NFR-F1 | Image quality | Request 2K at a 2:3 aspect ratio. Prioritize recognizable garments and outerwear over a fixed ten-second deadline; show a visual preview rather than a promise of physical fit. |
| NFR-F2 | Server resources | Use the existing Django CPU backend and external image API. No school GPU, local model weights or separate fitting worker service is needed. |
| NFR-F3 | Bounded work | Default to two simultaneous provider calls, configurable from one to four; accept at most 20 active jobs and retain at most 40 total jobs/results. Job/result TTL is 900 seconds. |
| NFR-F4 | Photo lifecycle | Process server-side inputs/results in memory. Clear inputs after processing, failure, cancellation or expiry; delete server jobs after result retrieval. External-provider retention follows the provider's policy and is disclosed in the photo notice. |
| NFR-F5 | Ownership and credentials | Require a signed-in account plus a job token for job access. Keep results private per account and keep the OpenRouter key on the backend. |
| NFR-F6 | Cost and recovery | Use one provider request for the person and all garments. Do not automatically repeat a paid submission after provider failure or an ambiguous first response; resume an acknowledged job by polling. |
| NFR-F7 | Deployment | Run one backend process and one instance because the queue is in memory. A server restart loses pending jobs and unreceived results; an updated APK uses the deployed API endpoint. |
| NFR-F8 | No paid generation for unusable photos | Before a paid request, the server checks the photo with the wardrobe's SegFormer clothes model: a head of at least 0.4 % and head plus limbs of at least 1 % of the picture, and legs or shoes when bottoms are fitted (422 `PERSON_REQUIRED` / `FULL_BODY_REQUIRED`). On 71 photos, 31 of people had at least 0.7 % head and 40 garment photos or screenshots at most 0.2 %. If the model is unavailable the check does not block fitting ([PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114)). |

### 5.6 Shared usability

| ID | Requirement | Target |
|---|---|---|
| NFR-U1 | **Consistent presentation** | Authentication, onboarding and service screens share the white background, black emphasis, neutral gray palette, typography and navigation conventions. Garment photos, selected color values and meaningful measurement overlays retain their colors. |
| NFR-U2 | **Accessible controls** | Primary and icon actions provide touch targets of at least 48 dp. Essential content and actions remain reachable on narrow or short screens and with enlarged text. Selected, saved and locked states have accessible descriptions. |
| NFR-U3 | **Account-scoped interaction state** | Edit drafts and browsing state belong to the signed-in account. Logout, expiry and account changes discard the previous account's service screen state and ViewModels. |
| NFR-U4 | **Correct action targets** | Home actions apply to the settled selected outfit and are blocked during an unsettled swipe. Recommendation ratings are read-only and separate from feedback and save controls. |
| NFR-U5 | **Connection failures are named** | An offline phone and an unreachable server are told apart on 홈, 옷장 and 코디북, each with one retry and an automatic retry when the connection returns. *In review* ([PR #134](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/134)). |

### 5.7 Satisfaction ratings

| ID | Requirement | Implemented specification |
|---|---|---|
| NFR-R1 | **Never blocks the feature** | Deciding whether to prompt is a read-only check added to the existing responses; if it fails, the response is returned unchanged without a prompt. Answers are queued on the device and uploaded in the background. |
| NFR-R2 | **Retention** | Ratings remain after account deletion, with the account ID kept (no database foreign-key constraint). "Don't show again" choices are deleted with the account. |
| NFR-R3 | **Privacy** | Ratings contain only the account ID, feature, three scores and time. The CSV export has no login name, photo or text, and there is no HTTP read endpoint. |
| NFR-R4 | **No duplicates** | A rating re-sent after a lost response is stored once; invalid scores or fields reject the whole batch. |

## 6. User Interface Requirements

### 6.1 Body analysis

![Body analysis wireframe](images/body-analysis-wireframe.png)

This wireframe illustrates the earlier body-analysis subflow. The current photo-input behavior is specified below and in §4.6; the integrated eight-step onboarding and MY layout are in §6.4. Body analysis remains optional during onboarding.

| Screen | What it does | Allowed inputs | Not allowed / failure handling | What happens on click |
|---|---|---|---|---|
| **1 Capture guide** | Shows how to take the photos (front and side figures, 5 rules, privacy note). | 사진 찍으러 가기, 건너뛰기 | — | 사진 찍으러 가기 → photo input. 건너뛰기 → main app (profile can be created later). |
| **2 Photo input** | Collects front and side photos, height, optional weight and gender, with a capture-example entry. | Photos from 카메라 or 앨범; height 100–220 cm; weight 30–200 kg (optional); gender 여성 / 남성 / 선택 안 함. | 분석하기 is disabled without both photos and valid inputs. Picker cancellation and returning from the guide preserve existing input. An unreadable replacement keeps the previous photo and shows guidance. | 분석하기 → analyzing. 촬영 예시 → guide → same input. Removing a photo affects only that photo. |
| **3 Analyzing** | Progress indicator while the server analyses the photos. | — | Rejected photo → back to input with a specific hint (2b). No connection or server error → back to input with a retry message. | — |
| **4 Results (AI가 추정한 체형)** | Body figure with 5 pinned values, tappable body parts, warnings, insight cards and full measurements. Re-analysis also shows the existing fit/style controls. | Tap a body part; 수정 (5–250 cm); 전체 치수 보기. Outside onboarding: one of 3 fits and at most 3 styles. | An edit outside 5–250 cm cannot be saved. Onboarding uses the separate fit/mood steps. | Body part → detail card (4a). 수정 → edit dialog. 다시 찍기 or ← → photo input. 확인하고 계속하기 → onboarding Step 6; 저장하기 after re-analysis → main app. |
| **5 MY / body details** | MY summarizes the profile; the body-information entry opens saved measurements, a reference figure, insights, basic information and the estimate disclaimer. | Open body details; 체형 다시 분석하기; 체형 프로필 삭제. | The reference figure is not a reconstruction of the user. Delete asks for confirmation and retains style preferences. | Body entry → details. Re-analysis → flow with values pre-filled. Delete → confirm → body profile removed. |
| **Iteration 5 additions** | Results and body details add the 골격 타입 card with the silhouette (B3-5, B3-6); the photo input shows the deletion card below the photo slots (B5-4). | The edit dialog shows the savable range (B2-8). | Out-of-range values are named and not saved. | — *(in review: [PR #138](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/138), [PR #140](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/140))* |

### 6.2 Wardrobe

The wireframe shows the earlier capture, analysis and saving flow. PR #82 uses separate garment-details, editing and matching screens, as described in the table below. Loading, empty content and errors are distinct; failed refreshes retain existing content. The deletion images below show the earlier entry point; current deletion starts from the details more menu.

![Wardrobe screen flow and failure handling](images/wardrobe-wireframe.png)

**Deleting a garment**

| Wardrobe card | Confirmation | After deletion |
|---|---|---|
| <img src="images/wardrobe-delete-list.png" width="220"> | <img src="images/wardrobe-delete-confirmation.png" width="220"> | <img src="images/wardrobe-delete-result.png" width="220"> |


| Screen | What it does | Allowed inputs | Not allowed / failure handling | What happens on click |
|---|---|---|---|---|
| **1 Wardrobe** | Shows the saved-item count, photo grid and category filters, with analysis and registration actions at the bottom. | Filter, open a photo card, analyze the wardrobe, register garments or retry a failed load. | Permission denial does not block browsing. Initial loading, initial error, an empty wardrobe and an empty category are distinct. A refresh failure retains existing items. | Card → read-only details. Details → information editor, matching screen or more menu. Registration → AR measurement or photo registration. |
| **2 Capture** | Shows the live camera and available points. | Garment type and 촬영. | Capture requires usable AR tracking. Unsupported AR or missing permission prevents capture. | 촬영 → frozen measurement review. |
| **3 Measurement review** | Shows points and calculated lengths on the frozen image. | Measurement selection, manual endpoints, 재촬영, 확인. | 확인 is disabled without a completed measurement, during detection, or with an unfinished point pair. | 확인 → photo confirmation. 재촬영 → live camera. |
| **4 Photo confirmation** | Shows the photo and measurement summary. | 다시 촬영 and 분석하기. | While analyzing, duplicate analysis is disabled. Failure keeps the photo and shows a retry or retake message. | 분석하기 → progress, then editor on success. |
| **5 Garment editor** | Edits basic information, optional details, measurements, labels and notes separately from the read-only details screen. | Edit fields; use selection sheets; save or return. | Invalid values prevent saving. Tab changes retain the account draft; leaving with changes asks whether to discard. Saving blocks duplicate submissions; a failed save keeps the input. Estimates remain identified separately from measured values. | 옷장에 추가 or 저장하기 → save and update the wardrobe on success. Back → continue editing or discard when changed. |
| **옷장 rail (Iteration 5)** | Hanging rail of background-free garments; the centre garment faces front and neighbours turn away. 전체 보기 opens the grid. | Drag, tap a side garment, tap the centre garment, search, filter, sort. | Offline or server down: one connection state with 다시 시도 (U5, in review). | Tap centre → garment details ([PR #107](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/107), [PR #109](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/109)). |

#### Analysis failure guidance (PR #49)

| Scenario | Expected behavior | Status |
|---|---|---|
| Analysis credit is exhausted | Explain that the garment-analysis service has insufficient credit and ask the user to contact the administrator for a top-up. Do not automatically repeat the analysis. | implemented |
| Analysis capacity or provider rate limit is reached | Explain that requests are busy or limited and ask the user to try again later. | implemented |
| Analysis credentials or model configuration are invalid | Show guidance to check the server's garment-analysis API configuration without displaying credentials or raw provider messages. | implemented |

### 6.3 Outfit recommendation and conversational styling

The styling interface lets users receive outfit recommendations from their registered wardrobe,
give feedback on them, keep the ones they like and refine an outfit through conversation.
PR #36 introduced matching-item recommendations and a Musinsa search shortcut. PR #82 presents them in a separate matching screen reached from garment details.

The primary navigation is a four-tab bottom bar: **홈** (home · 오늘의 코디), **옷장** (wardrobe),
**코디북** (lookbook) and **MY**. Conversational editing opens from the home tab
rather than becoming a fifth tab.

#### Screen descriptions

| Screen | What it does | Allowed inputs | Not allowed / failure handling | What happens on click |
|---|---|---|---|---|
| **1 홈 · 오늘의 코디** (implemented) | Shows a swipeable outfit board, a separate read-only 어울림 star rating, weather and region, connected calendar events and reasons for the selected outfit. | Swipe or select a page; fitting, chat, save and feedback; refresh; region and wardrobe/body-analysis entries. | Actions follow the settled selected outfit and are blocked during swipes or pending actions. A failed refresh retains existing outfits and explains recovery. | Fitting/chat → selected outfit. Save → outlined/filled star and saved state. Feedback → existing account taste update. Refresh → a new set. |
| **2 옷장** (implemented) | Wardrobe browsing, analysis and registration, including label confirmation (§4.2, §6.2). | See §6.2. | See §6.2. | Card → garment details. Details → editing or matching; more menu → deletion confirmation. |
| **3 코디북** (implemented) | Shows saved outfits in slide or list view using the shared outfit preview, with name, count and local fitting state. | Change view; select an outfit; previous/next; fitting action; filled-star removal; retry. | View mode, selection and browsing state are retained across tab/view changes. Empty and error states are distinct. Removal asks for confirmation and remains retryable on failure. | List item → that outfit in slide view. Filled star → remove confirmation. Fitting → start, progress, result or recovery for that outfit. Garments remain after removal. |
| **4 MY** (implemented) | Summarizes body information and fit/mood preferences; provides the calendar switch, account settings. | Open combined fit/mood editing; body details; calendar connection; account settings. | Fit/mood changes require explicit saving; failure retains the draft. Body deletion asks for confirmation. | Editor → save or discard confirmation. Account settings → ID and logout confirmation. Calendar switch → existing permission/connection flow. |
| **5 대화로 수정하기 (AI conversation)** (implemented) | Shows the current outfit, persistent garment locks, conversation and header actions for saving and revision history. | Lock/unlock; grouped conditions; text; send/retry/cancel; expand/collapse photos; save; restore a revision. | Conditions do not send automatically. Clarification answers retain context. Locks are preserved; changing a locked garment requires confirmation. An explicit outerwear addition can keep all existing garments locked. Photo expansion preserves input focus and leaves messages and input reachable with the keyboard or enlarged text. | Send → revised outfit, unchanged explanation or clarification. Lock icon → toggle that garment. Header star → save/unsave. History → select and restore a revision. |
| **6 Refined outfit** (implemented) | Shows changed garments or an unchanged-result explanation; the current outfit is the basis for the next request. | Continue editing, cancel the newest request or use the header save toggle. | Invalid/foreign IDs and unauthorized lock changes are rejected. A preview is not saved automatically. Save failures remain retryable and duplicate submissions are blocked. | Header star → save with the existing stable chat save ID, or remove saved state. Continue → another chat request. |
| **7 Matching-item recommendation** (PR #36; screen revised in PR #82) | Shows the source garment, matching owned garments and predicted attributes, followed by optional shopping search. | Open a matching owned garment; open the Musinsa search link; retry or go back. | Shoes are unsupported. Failures keep recovery available. The search link does not promise product-level stock, price or sizing results. | Owned garment → its details. 무신사에서 더 알아보기 → Musinsa search. Back → previous screen. |

#### Outfit recommendation flow (implemented)

1. The user opens 홈. The app reads the body profile and the taste weights from the device and asks the
   backend for the current weather of the region picked on 홈 (Seoul by default; no location permission
   is used). Without a body profile it sends only the preferred fit and styles.
2. The app requests three outfits. The backend uses only garments saved in that account's wardrobe,
   together with the weather, the preferred fit and styles, the body profile and the taste weights.
3. The user swipes between outfits. The read-only star rating, reasons and actions follow the settled
   selection; actions are blocked while the carousel is moving.
4. 좋아요 / 별로예요 records feedback for that outfit and updates the taste weights kept on the device;
   별로예요 moves on to the next card.
5. 코디북에 저장 keeps the outfit in the 코디북 tab; tapping again removes it.
6. 새로 추천 (or pulling down) asks for a new set and sends the outfits already shown so that they are not
   repeated.

If a recommendation cannot be produced, the app keeps whatever outfit is on screen and explains the
limitation in Korean instead of inventing a garment: too few garments that fit, no garment suitable for
today's weather in a slot (in which case the closest garment is used and the app says so), or a network
or server failure.

#### Conversational flow (implemented)

1. The user opens 대화로 수정하기 from the home tab with the current outfit as the starting point.
2. The user toggles garment locks, selects grouped conditions, types a request or combines both.
   Selecting a condition does not send it; sending conditions alone does not call a language model.
3. For free text, the backend structures the current request into changes, one-edit keep constraints
   and styling directions. The recommendation engine selects only registered garments while keeping
   every tapped lock. A request targeting a locked garment asks for unlock confirmation.
4. A clarification answer is interpreted with the unresolved request context. The response identifies
   changed garments or explains an unchanged result. The user can continue, cancel the newest request
   after confirmation, restore a revision from history or use the header save toggle.
5. Save uses `POST /api/outfits/` with `source=chat` and a stable `chat_save_id` so retrying after a lost
   response does not create a duplicate.

#### Chat Satisfaction
1. Read the revised outfit and its recommendation reasons.
2. The app retrieves the saved chat rating for the garment combination before enabling feedback controls.
3. Tap 좋아요 or 별로예요 to save the rating and update taste.
4. Tapping the active choice again clears the rating and recalculates taste while preserving other recorded feedback.
5. Saving the outfit to the Codi Book reuses the existing chat outfit.
6. A failed lookup provides a retry action. A failed submission preserves the previous feedback and taste state.

#### Matching Items
1. Open a saved garment in the wardrobe.
2. Choose 어울리는 옷 찾기 from its details.
3. The separate matching screen shows loading, then matching owned garments and attributes.
4. Select an owned match to open its details.
5. Optionally use 무신사에서 더 알아보기 to open the search page, or return to garment details.

#### Failure handling

| Scenario | Expected behavior | Status |
|---|---|---|
| No body profile | Recommend from the preferred fit and styles without guessed measurements, and offer body analysis in a short row. | implemented (PR #72) |
| Insufficient wardrobe items | Explain which garment categories are missing instead of generating an invalid outfit. | implemented |
| No garment suitable for today's weather in a slot | Use the closest garment, lower its score and say so in a note. | implemented |
| Weather service unavailable | Recommend with a default 18 °C and state on screen that the weather was not available. | implemented |
| A garment's category changed while outfits were being scored | Reject the request rather than storing an outfit whose slots no longer match. | implemented |
| Network or recommendation failure | Keep the latest valid outfit; say what happened and what to do next, and provide a retry option. | implemented |
| Calendar permission denied | The 캘린더 연동 switch stays off and links to the app settings; 홈 works without events. | implemented (PR #72) |
| Forecast for a named day or place unavailable | Recommend with the current weather and say so. | implemented (PR #74) |
| Feedback or save request fails | Keep the previous state of that outfit and show a message. | implemented |
| Conflict with a locked garment | Preserve the locked garment and ask before removing its lock; proceed only after explicit confirmation. | implemented |
| Chat model or network failure | Keep the current outfit and tapped locks, show an error and allow retrying the request. | implemented |
| Chat request with no suitable registered garment | Keep the current outfit and explain that no matching change can be made. | implemented |
| Chat save fails or its response is lost | Keep the revised outfit available and retry with the same `chat_save_id` to avoid duplicates. | implemented |
| Unavailable product recommendation | Keep wardrobe-based outfit recommendation usable without requiring a purchase. | with US-O5 |

### 6.4 Login and onboarding

The table describes the current login-required and onboarding flows. The earlier login and onboarding images are historical wireframes.

![Login and profile wireframe](images/login-account-flow.png)

![Eight-step onboarding screens](images/login-onboarding-flow.png)

| Screen | What it does | Allowed inputs | Not allowed / failure handling | What happens on click |
|---|---|---|---|---|
| **MY** | Summarizes body information and fit/mood preferences, with calendar connection, account settings. | Open fit/mood editing or body details; change calendar connection; account settings. | No guest entry is offered. Unsaved fit/mood changes ask for discard confirmation; failed saves retain the draft. | Fit/mood or body → separate screen. Account settings → signed-in ID and logout confirmation.  |
| **Fit/mood editor** | Edits fit and mood together. | Select values, clear supported selections, 저장하기, back. | Only explicit successful saving changes account values. Saving blocks duplicate actions; failure preserves input. Tab changes retain the account draft. | Save → updated MY summary. Back with changes → 계속 수정 / 버리기. |
| **Account settings** | Shows the signed-in ID and logout. | Back; 로그아웃. | Logout requires confirmation. A failed logout keeps the session and permits retry. | Confirm logout → existing authenticated-session teardown → login screen. |
| **Login screen** | The app's entry point when there is no session: accepts ID/password and links to registration. | ID, password, visibility toggle, login, registration. | There is no close and no guest action. Wrong credentials keep the screen and show one common error. Requests and links are disabled while busy; a rate-limit countdown blocks resubmission. | Login success → onboarding, or 홈 for an account that finished setup; 회원가입 → registration. |
| **Registration** | Collects only ID, password and confirmation. | Required credentials, password visibility, back, register. | ID/password rules, mismatch, duplicate ID and connectivity failures are shown without discarding the form. | Success → signed in, then onboarding; back → login screen. |
| **1 Welcome** | Introduces StyleMate, after signing in. | 시작하기, upper-right skip. | The login link was removed; onboarding is reached only with an account. | Start → 2; skip → main app. |
| **2 Fit / 3 Mood** | Collects multiple preferences. | Toggle choices, next, back, upper-right skip. | Fit starts unselected; continue with no fit → regular. | Continue → next step; back preserves the saved draft. |
| **4 Body input / 5 Results** | Reuses the body-photo input and editable measurement results. | Front/side photos, height, optional weight/gender; review/edit; skip. | Analysis needs both photos and valid inputs. Invalid photos/server failures keep input for retry. Analysis in progress prevents duplicate requests and navigation. | Analyze → 5; confirm → 6; skip body → 6. Body measurement details remain in §6.1. |
| **6 Wardrobe setup / 7 Registration** | Shows top, bottom and optional outerwear counts and repeats garment registration. | Add/edit a garment; next, back or skip; existing registration/editor controls. | Targets are optional. Failures preserve drafts; no extra lower skip action is added. | Add/edit → 7; save/cancel → 6; next/skip → 8. Capture/measurement details remain in §6.2. |
| **8 Completion** | Summarizes preferences, garment count and whether body information is saved. | 홈으로 가기, back. | Missing tops/bottoms prompt wardrobe guidance. Existing accounts with established data avoid unnecessary onboarding; unfinished drafts remain resumable. | 홈으로 가기 → main app. |

### 6.5 Virtual fitting

The fitting modal uses the shared white background, black emphasis and neutral gray controls. Completion-alert preferences are shared across outfits within an account and configured before generation; completed results provide image actions without another permission prompt.

| Screen/state | Main controls | Result or recovery |
| --- | --- | --- |
| Photo source | Gallery photo or a representative virtual model; notification control before generation; shared header back arrow. | Gallery opens the picker. Virtual-model selection uses saved body inputs or a basic gender/height/weight form. Back closes the fitting screen. |
| Photo preparation | Short preparation text and progress indicator. | Decode/validation errors return to photo selection with guidance. |
| Background generation | Transfer, waiting, generating and done stages; estimated progress/time remaining; confirmation/back to continue using the app. | Existing pending work is reused. Progress remains an estimate below completion until the actual result exists. |
| Completed result | Large preview; gallery-save and confirmation controls; close/back. | Save writes to the gallery. Confirm closes the modal. Reopening the outfit or tapping its notification shows the cached result. No notification setting or permission prompt is shown here. |
| Failure | Concise error and the existing selection controls where retry is possible. | Explain invalid inputs, queue limits, authentication, provider availability, credits or expired jobs without exposing provider credentials. |
| Scan loading and reveal (Iteration 5) | The photo being dressed with a moving scan line, progress bar and time left; the result is revealed from the top. | The same panel becomes the result view with 저장, 확인 and 다른 사진이나 모델로 입혀보기 ([PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114)). |
| Progress card (Iteration 5) | A card over the tabs with the model's face and a progress ring, or the result picture when done; counts several fittings. | Tap opens the fitting; a finished card closes with X or a swipe down ([PR #114](https://github.com/snuhcs-course/swpp-2026-project-team-14/pull/114)). |

Results are generated outfit previews. Representative model photos approximate proportions; they do not reconstruct a user's body or establish garment measurements.
