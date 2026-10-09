# Requirements and Specifications

Team 0103 | Software Development Principles and Practice

## Document Revision History

| **Version** | **Date**   | **Author**    | **Changes**                                                                                                                                                                                                                                     |
|-------------|------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0.1         | 2026-10-06 | Dongkun Moon  | Created the page: abstract, customer, competitive landscape, and body-analysis requirements (P9, P10), including user stories and non-functional requirements.                                                                                  |
| 0.2         | 2026-10-07 | Hyeon U Jeong | Added wardrobe requirements covering garment capture, measurement, analysis, editing, persistence, browsing, and failure handling.                                                                                                              |
| 0.3         | 2026-10-07 | Juhyeon Choi  | Added outfit recommendation, conversational refinement, constraint preservation, style-profile, and product-recommendation requirements; added related non-functional and user-interface requirements.                                          |
| 0.4         | 2026-10-09 | Juhyeon Choi  | Added onboarding user stories and non-functional requirements; rebuilt the UI specification around the updated mockups, screen transitions, input restrictions, and failure handling while preserving existing body and wardrobe flow diagrams. |
| 0.5         | 2026-10-09 | Juhyeon Choi  | Replaced low-resolution composite UI figures with clean, enlarged crops of the supplied onboarding and core-feature mockups; kept all functional requirements, acceptance criteria, screen transitions and failure cases.                       |

## 1. Project Abstract

Choosing what to wear depends on more than finding attractive clothes. People also consider their body proportions, personal taste, the clothes they already own, the weather or occasion, and how much they are willing to spend. Yet many fashion services focus on new products or generic outfit ideas without knowing what is actually in the user's closet. StyleMate is an Android app that acts as a personal AI fashion partner centered on the user's own wardrobe. From front and side photos and the user's height, the app estimates garment-relevant body measurements and styling insights that the user can review and correct. The user then builds a digital wardrobe by photographing clothing items; the system suggests item information and garment measurements for review before saving. StyleMate recommends complete outfits using registered wardrobe items and lets the user refine them through natural-language conversation, such as keeping one garment fixed, changing only the shoes, or making the overall look more casual. The system preserves relevant constraints across turns instead of starting over each time. When a meaningful wardrobe gap remains, StyleMate can suggest a new product that matches the user's style, budget, body profile, and existing wardrobe.

## 2. Customer

General audience: smartphone users, mainly university students and young adults, who want to dress well with the clothes they already have and make more deliberate clothing purchases.

Specific customer types:

| **Customer type**                              | **Typical situation**                                                                                         | **What StyleMate offers**                                                                                     |
|------------------------------------------------|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Students who struggle to combine their clothes | Own enough clothes but repeatedly wear the same few combinations and are unsure what suits their proportions. | Outfit recommendations built from their own wardrobe and adjusted to their saved profile and current context. |
| Online shoppers unsure about size and fit      | Buy clothing online without trying it on and have difficulty judging whether a garment will fit as expected.  | Garment-relevant body measurements and fit preferences stored in one profile for later styling decisions.     |
| Budget-conscious users                         | Want to make fuller use of what they already own and avoid unnecessary purchases.                             | Wardrobe-first recommendations and product suggestions only when a genuine gap remains.                       |
| Users dressing for a specific occasion         | Need to adjust an outfit for class, a meeting, a date, a presentation, or another plan without starting over. | Conversational outfit refinement that preserves chosen garments and changes only what is needed.              |

## 3. Competitive Landscape

StyleMate combines capabilities that are typically separated across digital closet apps, fashion stores, body-measurement services, and general AI assistants. Its main distinction is that body information, the user's actual wardrobe, and conversational constraints are connected within the same recommendation flow.

| **Feature**                                                                 | **Digital closet apps** | **Online fashion stores** | **Photo body-measurement services** | **General AI chatbots** | **StyleMate** |
|-----------------------------------------------------------------------------|-------------------------|---------------------------|-------------------------------------|-------------------------|---------------|
| Body measurements from phone photos                                         | X                       | X                         | O                                   | X                       | **O**         |
| Digital wardrobe with AI-assisted item tagging                              | O                       | X                         | X                                   | X                       | **O**         |
| Garment measurements from a photo of the item                               | X                       | X                         | X                                   | X                       | **O**         |
| Outfit recommendations from clothes the user owns                           | O                       | X                         | X                                   | Partial                 | **O**         |
| Conversational outfit editing that preserves chosen items                   | X                       | X                         | X                                   | Partial                 | **O**         |
| Product recommendations based on body, style, budget, and existing wardrobe | Partial                 | Partial                   | Partial                             | X                       | **O**         |

Legend: O = supported, X = not supported, Partial = partly supported. Competitor entries should be re-checked against public product information before final submission.

## 4. Functional Requirements

### 4.1 Body analysis

StyleMate uses body measurements to support fit-aware styling. Instead of requiring a tape measure, the user provides a front photo, a side photo, and height. The system estimates garment-relevant measurements, which the user can review and correct before confirming the profile.

Measurements provided: shoulder width, sleeve length, torso length, rise, inseam, outseam, neck, chest, underbust when applicable, waist, hip, armhole, bicep, wrist, thigh, and calf.

#### US-B1 - Measure my body from two photos

*As a new user, I want to take a front and a side photo and enter my height, so that StyleMate can estimate my body measurements without a tape measure.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                             |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **B1-1** | Given I open the body-analysis flow, when the capture guide appears, then it explains how to take usable front and side photos, including full-body framing, pose, clothing, camera height, and background guidance. |
| **B1-2** | Given I am on the photo-input screen, when I add images from the camera or gallery, then I can preview them, and analysis remains disabled until both required views and a valid height are provided.                |
| **B1-3** | Given my height is empty or outside 100-220 cm, when I try to proceed, then analysis remains disabled and the valid range is shown. Weight from 30-200 kg and gender are optional.                                   |
| **B1-4** | Given valid inputs, when I start analysis, then I see a progress state and then the result screen.                                                                                                                   |
| **B1-5** | Given a photo has no person, multiple people, a cut-off body, the wrong view, or invalid orientation, when analysis is attempted, then I receive a specific retake hint and can replace only the problematic image.  |
| **B1-6** | Given an image cannot be read, when loading fails, then the app asks me to choose another image and preserves any previously valid image.                                                                            |
| **B1-7** | Given I do not want to complete body analysis now, when I choose to skip it, then I can enter the main app and start body analysis later from My Profile.                                                            |

#### US-B2 - Review and correct my measurements

*As a user, I want to inspect each estimated measurement and correct wrong values, so that the profile used for styling reflects my actual measurements.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                    |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **B2-1** | Given analysis succeeds, when the result screen opens, then key measurements are shown on a body figure and the remaining measurements can be opened from a complete list.                                  |
| **B2-2** | Given I select a body part or measurement, when I choose Edit, then I can replace the estimate with a value from 5-250 cm, and manually edited values are marked as such.                                   |
| **B2-3** | Given I open the complete measurement list, when I choose any row, then the same measurement editor is available.                                                                                           |
| **B2-4** | Given loose clothing may have affected an estimate, when results are shown, then the app warns which measurements may be unreliable and recommends retaking in tighter clothing without hiding the results. |
| **B2-5** | Given I did not provide weight, when circumference-related results are shown, then the app notes that weight can improve those estimates.                                                                   |
| **B2-6** | Given I am finished reviewing the measurements, when I confirm the profile, then the reviewed values are saved and become available to later styling features.                                              |

#### US-B3 - Understand my body shape

*As a user, I want concise styling insights derived from my body profile, so that I can understand which garment shapes may suit my proportions.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                 |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **B3-1** | Given my measurements clearly pass a defined rule threshold, when insights are generated, then the app may show a neutral body-shape, proportion, or shoulder-width insight together with a styling tip. |
| **B3-2** | Given a ratio is close to a decision threshold, when insights are generated, then that insight is omitted instead of presenting an uncertain classification.                                             |
| **B3-3** | Given loose clothing affects a measurement used by an insight, when insights are generated, then the dependent insight is hidden unless the relevant measurement was manually corrected.                 |
| **B3-4** | Given any body insight is displayed, when the user reads it, then it uses neutral styling language and avoids weight, health, or obesity terminology.                                                    |

#### US-B4 - Review and redo my body profile

*As a user, I want to review my saved body profile and run the analysis again later, so that the profile can stay current when my body or preferences change.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                            |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **B4-1** | Given I have a confirmed profile, when I open My Profile, then I can review the saved measurements, body insights, basic inputs, and a note that the values are styling estimates rather than medical measurements. |
| **B4-2** | Given I choose to analyze my body again, when the new flow opens, then previously saved basic information is pre-filled and the old profile remains active until I confirm the new one.                             |
| **B4-3** | Given I choose to delete my body profile, when I confirm the deletion, then the saved body profile is removed.                                                                                                      |

#### US-B5 - Keep my body photos private

*As a user, I want body photos to be used only for measurement and not retained, so that I can provide sensitive photos with clear privacy expectations.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                 |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **B5-1** | Given I am in the capture flow, when I read the privacy notice, then it states that body photos are used only for measurement, deleted immediately after analysis, and only derived values are retained. |
| **B5-2** | Given the server receives a body-analysis request, when processing succeeds or fails, then the photos are handled in memory only and are not written to storage or logs.                                 |
| **B5-3** | Given body analysis is performed, when the photos are processed, then they are not sent to a third-party AI service.                                                                                     |

### 4.2 Wardrobe

The wardrobe lets users photograph their clothes, estimate garment measurements without a physical reference object, review the suggested information, and save the item for later recommendation and editing. A body profile is not required to use the wardrobe.

#### US-W1 - Measure a garment without a reference object

*As a user, I want to photograph a garment and check its measurement points, so that I can record its dimensions without placing a ruler or reference card beside it.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                                                                          |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **W1-1** | Given camera permission and a supported device, when I select a garment type and point the camera at a garment laid flat on the floor, then the app shows available automatic measurement points while tracking the floor.                                        |
| **W1-2** | Given the floor is tracked, when I capture the garment, then the image is frozen and I can review proposed measurements or select points manually. Confirmation remains disabled until at least one measurement is complete and no point selection is unfinished. |
| **W1-3** | Given automatic points are missing or unsuitable, when I select measurement endpoints manually, then the app calculates the corresponding length without requiring a fixed camera height or reference object.                                                     |

Automatic point detection supports short- and long-sleeved tops and outerwear, trousers, shorts, and skirts. Not every garment produces every measurement. Shoes are a wardrobe category, but automatic shoe measurement is outside the current iteration.

#### US-W2 - Get basic information from a garment photo

*As a user, I want the app to suggest a garment name, category, colors, and available measurements, so that I do not need to enter all information manually.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                            |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **W2-1** | Given I have confirmed a captured photo, when I start garment analysis and it succeeds, then an editable result shows a suggested name, category, one or two representative colors, and the available measurements. |
| **W2-2** | Given the photo is unusable or a request fails, when analysis cannot finish, then the app shows an error, preserves the photo for retry or retaking, and does not display the item as saved.                        |

#### US-W3 - Correct the result before saving

*As a user, I want to edit suggested information and add my own notes, so that the saved item accurately reflects the garment I own.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                                                           |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **W3-1** | Given I am on the garment result screen, when I edit the name, category, optional details, or measurements, then the edited values are used when the item is saved. Changing the category clears incompatible measurements.                        |
| **W3-2** | Given I am choosing colors, when I select from the palette or a point in the photo, then I can store up to five distinct colors.                                                                                                                   |
| **W3-3** | Given the item name is empty, a measurement is invalid, or a note is too long, when I try to save, then the invalid input is rejected. Names allow 1-80 characters, measurements must be positive numbers, and notes allow up to 2,000 characters. |

#### US-W4 - Save and update a wardrobe item

*As a user, I want to save a reviewed garment and edit it later, so that I can maintain my wardrobe without registering the same item again.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                      |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **W4-1** | Given valid garment information, when I add the item to the wardrobe and saving succeeds, then it appears in the wardrobe and remains available after reopening the app and reconnecting to the same backend. |
| **W4-2** | Given I open a saved item, when I edit its information and save again, then the existing item is updated. If saving fails, my entered values remain available for retry.                                      |

#### US-W5 - Browse registered clothes

*As a user, I want to browse saved clothes by category, so that I can find items and review the information that later outfit recommendations will use.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                                         |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **W5-1** | Given saved items exist, when I open the wardrobe, then I see the item count and photo cards, and category filters can narrow the list to all items, tops, bottoms, outerwear, or shoes.                                         |
| **W5-2** | Given the wardrobe is empty or loading fails, when the screen opens, then the app shows an empty state with an action to add clothing, or an error state with a retry action. Unsaved analysis drafts do not appear in the list. |

### 4.3 Outfit recommendation and conversational styling

StyleMate builds outfit recommendations from clothing items that are actually registered in the user's wardrobe. Recommendations may also use saved fit and style preferences, body-profile information when available, and current context such as weather or occasion. After an outfit is generated, the user can refine it through natural-language requests or direct item actions. The system preserves the latest outfit and explicit constraints across turns, so the user can keep chosen garments fixed and change only the parts that need adjustment.

#### US-O1 - Get an outfit from my own wardrobe

*As a user, I want to receive an outfit recommendation made from clothes I actually own, so that I can decide what to wear without imagining or buying items that are not in my wardrobe.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                                           |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **O1-1** | Given I have enough registered clothing items, when I request an outfit recommendation, then every item presented as part of the outfit corresponds to an item saved in my wardrobe.                                               |
| **O1-2** | Given context such as weather, occasion, requested style, preferred fit, or body-profile information is available, when an outfit is generated, then the recommendation uses the relevant context together with my wardrobe.       |
| **O1-3** | Given I explicitly ask to wear a particular registered item, when the outfit is generated, then that item is included and the remaining items are selected around it whenever a valid combination exists.                          |
| **O1-4** | Given my wardrobe does not contain enough suitable items for the request, when a complete outfit cannot be constructed, then the system explains the limitation rather than presenting an unregistered garment as something I own. |

#### US-O2 - Refine an outfit through conversation

*As a user, I want to refine a recommended outfit through natural-language conversation, so that I can adjust the result without starting over.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                              |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **O2-1** | Given I have a current outfit, when I request a change such as make it more casual, then the system returns a revised outfit that reflects the new request while preserving unrelated relevant context.               |
| **O2-2** | Given I ask to change only one part of the outfit, such as the shoes, when the outfit is revised, then the requested slot changes while unrelated items remain unchanged whenever possible.                           |
| **O2-3** | Given I make several consecutive refinement requests, when each request is processed, then the system keeps the latest outfit, previously stated constraints, and relevant styling context across turns.              |
| **O2-4** | Given a requested change cannot be satisfied using registered wardrobe items, when I submit the request, then the current outfit remains available and the system explains why the request cannot be fully satisfied. |

#### US-O3 - Keep garments I want to wear

*As a user, I want to keep specific garments fixed while changing the rest of an outfit, so that StyleMate does not replace items I have already decided to wear.*

| **\#**   | **Acceptance criterion**                                                                                                                                                       |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **O3-1** | Given a recommended outfit, when I lock an item or explicitly say that I want to keep it, then the item becomes a fixed constraint for later outfit revisions.                 |
| **O3-2** | Given one or more items are fixed, when I request another outfit change, then the fixed items remain unchanged unless I explicitly unlock or replace them.                     |
| **O3-3** | Given a new request conflicts with a fixed item, when the system cannot satisfy both constraints, then it explains the conflict rather than silently replacing the fixed item. |

#### US-O4 - Manage my style preferences

*As a user, I want to review and update the preferences used for styling, so that future outfit recommendations continue to reflect my current taste.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                                           |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **O4-1** | Given I have saved styling preferences, when I open my style profile, then I can review my preferred fit, selected styles or moods, frequently used colors, and body-profile usage settings.                                       |
| **O4-2** | Given I change a preference, when I save the change, then the updated value is used for future outfit recommendations.                                                                                                             |
| **O4-3** | Given I have a confirmed body profile and body-aware styling is enabled, when I request an outfit, then the recommendation may use saved body measurements and styling insights together with wardrobe and preference information. |
| **O4-4** | Given I do not have a body profile or choose not to use it, when I request an outfit, then I can still receive recommendations based on my wardrobe and other available context.                                                   |

#### US-O5 - Get a product recommendation for a real wardrobe gap

*As a budget-conscious user, I want new-product suggestions only when they meaningfully complement my existing wardrobe, so that I can avoid unnecessary purchases.*

| **\#**   | **Acceptance criterion**                                                                                                                                                                                                      |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **O5-1** | Given a requested outfit cannot be completed because a useful garment type is missing, when the system identifies a meaningful wardrobe gap, then it may suggest a product category or item that addresses that gap.          |
| **O5-2** | Given my budget, style preferences, body profile, and wardrobe information are available, when a product is recommended, then the recommendation considers the relevant information instead of using only generic popularity. |
| **O5-3** | Given a product is suggested, when I view the recommendation, then the system explains how it can coordinate with items I already own.                                                                                        |
| **O5-4** | Given no meaningful wardrobe gap is identified, when I use StyleMate normally, then the system does not require or present a purchase as necessary to receive an outfit recommendation.                                       |

### 4.4 First-time onboarding

The first-time setup explains the wardrobe-first purpose of StyleMate, collects editable fit and style preferences, and helps the user register initial wardrobe items. Body analysis is offered during onboarding but remains optional. The five-item starter wardrobe shown in the mockups is a recommended target, not an unconditional requirement for entering the app.

#### US-N1 - Choose my initial styling preferences

As a first-time user, I want to choose the fits and styles I like from visual examples, so that early outfit recommendations better match my taste.

| **\#** | **Acceptance criterion**                                                                                                                                                     |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| N1-1   | Given I open the preferred-fit step, when I select or deselect a fit option, then the selection state updates visibly and I can continue with the choices I have made.       |
| N1-2   | Given I open the preferred-style step, when I select at least one example style, then the Continue action becomes available and the selected style preferences are retained. |
| N1-3   | Given I choose to skip an optional preference step, when I continue onboarding, then the app does not require that preference and I can update it later in My Style.         |

#### US-N2 - Create a starter wardrobe

As a new user, I want to add some frequently worn clothes while setting up the app, so that StyleMate can use actual garments for my first outfit.

| **\#** | **Acceptance criterion**                                                                                                                                                                                              |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| N2-1   | Given I reach starter wardrobe setup, when the page opens, then I see the number of items registered and the remaining suggested item categories.                                                                     |
| N2-2   | Given I choose Add clothing, when I capture or upload a garment, review its information and confirm the save, then the item is shown in the starter wardrobe count and preview.                                       |
| N2-3   | Given a garment analysis or save fails, when I return to the setup flow, then previously saved items remain listed and the incomplete item is not counted as saved.                                                   |
| N2-4   | Given I have registered fewer than five items, when I choose to continue or skip the remaining setup, then I can enter the app; any missing garment needed for a complete outfit is explained at recommendation time. |

#### US-N3 - Enter the app after optional setup

As a new user, I want to finish onboarding and request my first outfit, so that I can start using the wardrobe I just registered.

| **\#** | **Acceptance criterion**                                                                                                                                                                             |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| N3-1   | Given the setup summary is displayed, when I choose First outfit recommendation, then the app opens the outfit flow with my saved wardrobe and available preferences.                                |
| N3-2   | Given I skipped body analysis, when I finish onboarding, then outfit recommendation remains available without a body profile.                                                                        |
| N3-3   | Given the wardrobe cannot satisfy the requested outfit, when the first recommendation is attempted, then the app explains which types of clothes are missing rather than inventing an owned garment. |

## 5. Non-functional Requirements

### 5.1 Body analysis

| **ID**     | **Requirement**    | **Target**                                                                                                                                             | **Iteration 1 status**                                                                                                      |
|------------|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **NFR-B1** | Response latency   | Return analysis results within 5 seconds after the user starts analysis under the intended server path and stable Wi-Fi.                               | About 0.5 seconds of server time per analysis on a laptop CPU after model loading; deployed VM latency is not yet measured. |
| **NFR-B2** | Accuracy           | Lengths within 2.5 cm and chest, waist, and hip within 4 cm of tape measurements for photos taken in underwear or tight clothing.                      | Synthetic 3D bodies show a mean error of about 0.55 cm. Validation with real photos and tape measurements is planned.       |
| **NFR-B3** | Robustness         | Every unusable photo should produce a specific retake hint, and invalid input should not crash the server.                                             | Stress tests across multiple image formats, resolutions, and broken or wrong photos produced no server errors.              |
| **NFR-B4** | Honest results     | Potentially unreliable measurements caused by loose clothing should be detected and surfaced to the user instead of silently presented as trustworthy. | Loose-clothing detection has been evaluated on held-out synthetic bodies; real-world validation is still needed.            |
| **NFR-B5** | Privacy            | Body photos are not persisted or sent to third parties, and production traffic uses HTTPS.                                                             | Photos are processed in memory, and image metadata is removed before upload.                                                |
| **NFR-B6** | Cost               | No per-analysis external AI cost; the feature runs on the team's CPU-only server.                                                                      | Open-source models are used for body analysis.                                                                              |
| **NFR-B7** | Inclusive language | Body insights never use weight, health, or obesity wording.                                                                                            | Checked through rule-based output constraints and tests.                                                                    |

### 5.2 Wardrobe

| **ID**     | **Requirement**                          | **Target**                                                                                                           | **Iteration 1 status**                                                                                                                                                                                             |
|------------|------------------------------------------|----------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **NFR-W1** | Responsive capture                       | Keep camera interaction usable while point detection runs and avoid showing points from an outdated camera position. | Detection runs asynchronously and stale results are discarded; deployed latency has not yet been benchmarked.                                                                                                      |
| **NFR-W2** | Reviewable measurements                  | Let users inspect detected points and correct measurements before saving.                                            | Automatic and manual point selection and editable centimeter values are implemented; tape-measure accuracy is not yet established.                                                                                 |
| **NFR-W3** | Recoverable failures                     | A failed analysis or save must not silently appear successful or unnecessarily discard the user's current input.     | Progress and error states preserve photos or edited values for retry.                                                                                                                                              |
| **NFR-W4** | Consistent interaction                   | Use consistent typography, spacing, cards, and primary actions across wardrobe and body-analysis flows.              | Wardrobe screens reuse shared theme and components.                                                                                                                                                                |
| **NFR-W5** | Controlled image and credential handling | Keep AI credentials on the backend and explicitly define how garment photos are processed, stored, and accessed.     | Preview frames are sent to the backend for point detection; the confirmed garment photo is sent to the analysis service and stored after successful analysis. User-specific access control is not yet implemented. |

### 5.3 Outfit recommendation and conversational styling

| **ID**     | **Requirement**         | **Target**                                                                                                                                                                          | **Iteration 1 status**                                                   |
|------------|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| **NFR-O1** | Wardrobe grounding      | Every garment presented as part of the user's outfit must reference an item registered in the wardrobe. The system must not invent an unregistered garment and present it as owned. | To be validated after recommendation integration.                        |
| **NFR-O2** | Constraint preservation | Items explicitly fixed by the user remain unchanged until the user unlocks or replaces them. A request targeting one outfit slot should not unnecessarily alter unrelated slots.    | To be tested with multi-turn conversation cases.                         |
| **NFR-O3** | Conversation continuity | The latest outfit, fixed items, and relevant user requests remain available throughout an active refinement session.                                                                | Session-state behavior is planned as part of recommendation integration. |
| **NFR-O4** | Response latency        | A normal outfit recommendation or refinement request should return within 10 seconds under a stable network connection.                                                             | Not yet benchmarked.                                                     |
| **NFR-O5** | Recoverable failures    | A failed recommendation request preserves the last valid outfit and active constraints so the user can retry without starting over.                                                 | Failure handling is planned with the recommendation flow.                |
| **NFR-O6** | Preference consistency  | Saved fit, style, and body-profile settings should be applied consistently unless the user gives a conflicting request for the current session.                                     | To be covered by recommendation and preference-management tests.         |
| **NFR-O7** | Purchase restraint      | Outfit recommendation must remain usable without buying a new item; product suggestions should appear only when they address an identified wardrobe gap.                            | To be validated with gap-detection and recommendation cases.             |

### 5.4 Onboarding and general navigation

| **ID** | **Requirement**            | **Target**                                                                                                          | **Iteration 1 status**                                       |
|--------|----------------------------|---------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| NFR-N1 | Clear progress             | Multi-step onboarding displays progress and a clear primary action; optional steps indicate how to skip.            | Updated UI mockup; implementation/interaction tests pending. |
| NFR-N2 | Non-blocking optional data | A user can enter the app without completing body analysis or providing optional preference fields.                  | To be validated in onboarding integration.                   |
| NFR-N3 | State preservation         | A skipped step, recoverable photo error or failed save must not erase previously confirmed garments or preferences. | To be tested with navigation and failure cases.              |
| NFR-N4 | Actionable error states    | Disabled actions and invalid inputs must have understandable labels or hints; loading errors provide retry actions. | To be checked across new and existing screens.               |

## 6. User Interface Requirements

This section specifies how users move between StyleMate screens, which inputs are accepted, what each action does, and how the app handles invalid input or service failures. Figures showing interface mockups illustrate the intended experience; the process flow diagrams and screen tables define the required behavior. The current mockups are reference designs rather than evidence that every pictured feature has been implemented.

The primary navigation exposes Today's Outfit, AI, Wardrobe, and My Style. A garment shown as owned in any recommended outfit must correspond to a saved wardrobe entry. Body analysis and preference data can enhance styling, but neither is required to browse the wardrobe or receive a feasible outfit.

### 6.1 First-time onboarding and style preferences

The onboarding sequence introduces the wardrobe-first service, asks about preferred fit and styling moods, offers an optional body-analysis flow, and provides starter wardrobe registration. A top-level skip action is shown on optional steps. The progress indicator should update as the user advances or returns to a previous step.


![Requirements figure](images/requirements/r01.png)


*Figure 1. Onboarding transitions, including the optional body-analysis branch and photo recovery path.*

| **Screen**           | **Purpose / content**                                                                | **Allowed input**                                      | **Not allowed / failure**                                                                                      | **Action / transition**                                                              |
|----------------------|--------------------------------------------------------------------------------------|--------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| Welcome              | States that outfits will be created using clothes the user owns.                     | Start setup; open existing-account entry if available. | No personal information or item uploads are required here.                                                     | Start -\> Preferred fit.                                                             |
| Preferred fit        | Shows silhouette examples and fit chips (e.g., oversized, regular, wide).            | Choose or deselect displayed fit options; skip.        | An unselected option must not be stored as a chosen preference.                                                | Continue -\> Preferred styles; Skip -\> next setup step.                             |
| Preferred styles     | Shows image-based mood/style choices and the current selection.                      | Choose at least one card; deselect a card; skip.       | Continue is disabled if required minimum selection has not been met; Skip remains available.                   | Continue or Skip -\> optional body-analysis decision.                                |
| Body-analysis choice | Invites the user to submit front and side images.                                    | Open capture/gallery flow; choose Later.               | Declining body analysis cannot block progress.                                                                 | Analyze -\> Body photo input; Later -\> Starter wardrobe.                            |
| Starter wardrobe     | Shows saved items, a five-item suggestion, category coverage and Add clothing tiles. | Add/review a garment; continue; skip remaining setup.  | Analysis drafts and failed saves do not count as owned items; five is a suggested goal, not a mandatory quota. | Add -\> Garment capture; Save -\> return to setup; Continue/Skip -\> Setup complete. |
| Setup complete       | Displays the saved starter items and a first-outfit action.                          | Request first outfit.                                  | If no feasible outfit exists, do not invent missing garments.                                                  | First outfit -\> Today's Outfit or informative insufficient-wardrobe state.          |


![Requirements figure](images/requirements/r02.png)


*Figure 2a. Updated welcome and preferred-fit screens, cropped directly from the supplied wireframes.*


![Requirements figure](images/requirements/r03.png)


*Figure 2b. Preferred-style selection with the selectable mood cards and Continue action.*


![Requirements figure](images/requirements/r04.png)


*Figure 3a. Two parts of the starter wardrobe setup screen, with already-saved items and remaining item slots.*


![Requirements figure](images/requirements/r05.png)


*Figure 3b. Setup completion and the first outfit recommendation action.*

### 6.2 Body analysis and measurement review

Body analysis is offered during onboarding and from the later profile flow. A front view, side view and valid height are required for an analysis request; weight and gender are optional. The original error-handling flow remains authoritative for rejected photos and invalid measurements. After review, only confirmed measurements are saved to the body profile.


![Requirements figure](images/requirements/r06.png)


*Figure 4. Body analysis screen transitions, including camera/image rejection and manual measurement editing.*

| **Screen**    | **Purpose / content**                                                                  | **Allowed input**                                                        | **Not allowed / failure**                                                                              | **Action / transition**                                                      |
|---------------|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| Capture guide | Explains pose, full-body framing, camera position, clothing and photo privacy.         | Next; skip analysis.                                                     | No required data entry.                                                                                | Next -\> Photo input; Skip -\> onward to wardrobe/main app.                  |
| Photo input   | Collects front and side images and body information.                                   | Camera/gallery; height 100-220 cm; optional weight 30-200 kg and gender. | Analyze disabled without both views and valid height. A bad photo leaves the other valid input intact. | Analyze -\> Processing; replace image -\> update only that view.             |
| Analyzing     | Communicates that the system is processing the submitted images.                       | Wait; retry if the request fails.                                        | No repeated requests while one is running; photo-quality rejection produces a specific retake hint.    | Success -\> Results; rejection -\> Photo input.                              |
| Results       | Shows body figure, measurements, warnings, optional insights and editable detail list. | Tap body part; expand; edit measurement 5-250 cm; retry; confirm.        | Out-of-range corrections cannot be saved; uncertain values keep their warnings.                        | Edit -\> value editor; Retry -\> Photo input; Confirm -\> profile/next step. |
| Saved profile | Displays confirmed measurements, optional insights and reanalysis entry.               | Re-analyze; delete after confirmation.                                   | Old profile stays active until a replacement is confirmed; deletion needs confirmation.                | Re-analyze -\> Capture guide; Delete -\> removal after confirmation.         |


![Requirements figure](images/requirements/r07.png)


*Figure 5a. Front/side photo entry and the upper section of the reviewed body-analysis result.*


![Requirements figure](images/requirements/r08.png)


*Figure 5b. The lower, scrollable measurement list from the body-analysis result screen.*

*Privacy contract: body photos are used for server-side analysis in memory, are not persisted or sent to a third-party AI service, and are deleted after processing. Body analysis is optional (B1-B5).*

### 6.3 Wardrobe capture, item details and browsing

The wardrobe provides the source of truth for outfit recommendations. A captured garment passes through camera measurement, point review, AI attribute suggestion, user correction and explicit save. Users can later browse by clothing category or reopen an existing item to edit its measurements and tags.


![Requirements figure](images/requirements/r09.png)


*Figure 6. Wardrobe screen flow, including permission/tracking failure, image rejection and invalid-input recovery.*

| **Screen**         | **Purpose / content**                                                       | **Allowed input**                                                    | **Not allowed / failure**                                                                                          | **Action / transition**                                               |
|--------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Wardrobe           | Shows registered item count, category tabs, garment cards and Add clothing. | Filter category; select card; start registration; retry failed load. | No saved items -\> empty state; load failure -\> separate error and retry, not an empty-success screen.            | Card -\> Item details; Add -\> Capture.                               |
| Capture            | Shows live garment view with floor tracking and proposed point locations.   | Choose type; align camera; capture after permission/tracking.        | Missing camera permission or unsupported/unready AR prevents capture.                                              | Capture -\> Measurement review.                                       |
| Measurement review | Displays suggested endpoints and computed dimensions on a frozen frame.     | Adjust/select points; retry capture; confirm.                        | Cannot confirm unfinished point pairs or zero completed measurements.                                              | Confirm -\> Photo confirmation; Retry -\> Capture.                    |
| Photo confirmation | Lets the user check the garment image before attribute analysis.            | Analyze; recapture.                                                  | Analysis error retains image and provides retry/retake instructions; duplicate submission disabled.                | Analyze -\> Garment editor on success; Recapture -\> Capture.         |
| Garment editor     | Shows name, category, colors, subtype and editable cm measurements.         | Edit name/attributes/colors/valid positive cm values; save.          | Empty name, invalid measurements and incompatible category fields prevent save; failed save retains edited values. | Save -\> Wardrobe; Back -\> unsaved draft remains outside saved list. |
| Saved item detail  | Shows stored photo, item attributes and measurement details.                | Open editing controls and save changes.                              | Changing a saved item updates the existing record, not a duplicate.                                                | Edit -\> editor; Save -\> updated Wardrobe card.                      |


![Requirements figure](images/requirements/r10.png)


*Figure 7a. Wardrobe browsing, shown as two segments of one scrolling screen.*


![Requirements figure](images/requirements/r11.png)


*Figure 7b. Garment details, measurement review and editing controls.*

*Image processing, AR measurement availability and AI tagging are defined in W1-W5; shoes are a wardrobe category but automatic shoe measurement is outside the current iteration.*

### 6.4 Today's Outfit and conversational refinement

Today's Outfit combines registered garment cards with available context such as occasion, a weather summary when available, fit and style preferences. The AI screen supports natural-language changes and explicit actions. The active outfit and locked garment slots are kept as structured state; the assistant must not replace a locked item or present an unregistered product as owned.


![Requirements figure](images/requirements/r12.png)


*Figure 8. Main styling flow. A rejected or failed revision preserves the last valid outfit and constraints.*

| **Screen**           | **Purpose / content**                                                              | **Allowed input**                                                           | **Not allowed / failure**                                                                            | **Action / transition**                                                               |
|----------------------|------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Today's Outfit       | Shows a complete feasible outfit using saved items, context and a short rationale. | Open an item; request variation; lock an item; request refinement; confirm. | Missing suitable clothing -\> explain limitation; unknown wardrobe item cannot appear as owned.      | Refine/quick action -\> AI; Garment -\> details; Confirm -\> current outfit selected. |
| AI conversation      | Shows current outfit, chat messages and before/after garment replacements.         | Free-text instruction; quick change; lock/unlock; select a garment.         | Requests affecting one slot leave unrelated/locked slots unchanged unless explicitly released.       | Send -\> refine current outfit; quick action -\> scoped refinement.                   |
| Result / constraints | Shows revised outfit, changed slots and textual explanation.                       | Accept revised outfit or continue editing.                                  | If a request conflicts with a lock or wardrobe contents, keep the last valid outfit and show reason. | Next instruction -\> AI; Confirm -\> finalized outfit for session.                    |
| Request failure      | Shows recoverable network/AI/validation error without losing state.                | Retry or revise request.                                                    | Never silently clear locked items or fabricate an item when a request fails.                         | Retry -\> same state and request, or return to prior outfit.                          |


![Requirements figure](images/requirements/r13.png)


*Figure 9a. AI conversation and Today's Outfit screens, upper sections.*


![Requirements figure](images/requirements/r14.png)


*Figure 9b. Refinement controls and outfit confirmation, lower sections.*

*The mockups illustrate an optional weather summary and contextual wording; they do not by themselves establish an integrated live weather provider. The product-suggestion feature (O5) is separate from owned-wardrobe outfit slots and is not pictured.*

### 6.5 My Style and persistent preferences

My Style is the place where saved styling preferences remain visible and editable after onboarding. It groups preferred fit, style/mood tags, color choices, body-aware recommendations and related configuration. The style profile cannot require the user to create a body profile before receiving wardrobe-based recommendations.

| **Screen**         | **Purpose / content**                                                         | **Allowed input**                                   | **Not allowed / failure**                                                                                              | **Action / transition**                                                                |
|--------------------|-------------------------------------------------------------------------------|-----------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| My Style overview  | Summarizes saved preferred fits, style moods and frequently worn colors.      | Open edit controls and preference sections.         | Missing optional profile data is shown as unconfigured rather than treated as an application error.                    | Edit -\> preference picker; Save -\> updated profile.                                  |
| Body-aware styling | Shows an entry to apply or review confirmed body measurements when available. | Enable/disable use of body data; open body profile. | Without a confirmed body profile, body-aware calculation is unavailable but outfits still work.                        | Profile entry -\> Body analysis / saved profile.                                       |
| Other settings     | Mockup illustrates wardrobe-related settings and account/status links.        | Open implemented settings only.                     | Illustrative controls without an implemented contract must not imply completed background sync or scheduled reminders. | Implemented setting -\> corresponding page; unavailable options remain non-actionable. |


![Requirements figure](images/requirements/r15.png)


*Figure 10. Two segments of My Style, showing fit, mood, colors, body-profile preferences and settings.*

### 6.6 Screen-to-requirement traceability

The following mapping links the new visual reference screens to the behavioral requirements and helps keep UI changes aligned with the mandatory user stories. Screens that do not have a complete feature contract remain illustrative until a corresponding requirement is adopted.

| **User flow / screens**                         | **Related functional requirements**  | **Relevant failure or limitation**                                                      |
|-------------------------------------------------|--------------------------------------|-----------------------------------------------------------------------------------------|
| Onboarding preferences and initial registration | US-N1, US-N2, US-N3; US-O4; US-W1-W4 | Skippable optional steps; incomplete garment save; too few items for a feasible outfit. |
| Body capture and result                         | US-B1-B5                             | Invalid images; invalid input; uncertain estimates; private photo handling.             |
| Wardrobe browsing, registration and item detail | US-W1-W5                             | No camera permission/AR; unrecognized garment; invalid measurement or save failure.     |
| Today's Outfit and AI editing                   | US-O1-O3                             | Infeasible wardrobe combination; conflicting garment locks; network error.              |
| My Style                                        | US-O4; US-B4                         | Optional or unavailable body profile; editable preference state.                        |
| Product suggestion (no screenshot yet)          | US-O5                                | Must remain distinct from wardrobe ownership and optional for outfit use.               |
