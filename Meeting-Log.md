# 2026.09.30

**Participants:** Hyeon U Jeong, Dongkun Moon, Kihwan Kim, Juhyeon Choi

### Discussion

**Clothing Analysis**
- Reviewed the current clothing analysis model and measurement accuracy.
- Agreed to run additional tests to evaluate measurement errors.
- If automatic measurement is not sufficiently accurate, manual user input may be used as a fallback.

**Database**
- Discussed the initial database structure.
- Main entities will include **User, Clothes, and Outfit**.
- Detailed fields will be finalized after testing the clothing analysis model.

**UI / Wireframe**
- Reviewed the wireframe for the main screens and onboarding flow.
- The wireframe will be shared through Figma and refined based on the current implementation.
- Decided to keep **StyleMate** as the project name for now.

**Next Feature: Outfit Recommendation**
- Agreed to work on the outfit recommendation system as the next major feature.
- Recommendations will use clothes from the user's registered wardrobe and onboarding preferences.
- Users will be able to refine recommendations through conversational requests.

**Iteration & Documentation**
- Reviewed the progress of Iteration 1.
- Requirements and design documents will be revised according to the course guidelines.
- The team will begin the outfit recommendation feature after completing the current features.

### Action Items

- [x] Test clothing analysis model
- [ ] Test clothing measurement accuracy
- [x] Finalize clothing attributes and DB schema
- [ ] Share and refine Figma wireframe
- [x] Update Requirements & Design Documents
- [x] Complete clothing registration flow
- [x] Start designing the outfit recommendation feature

<br>

---

<br>

# 2026.10.07

**Participants:** Hyeon U Jeong, Dongkun Moon, Kihwan Kim, Juhyeon Choi

### Discussion

**Recommendation Approach**
- Compared two candidate approaches for outfit recommendation:
  - **Slot-based:** group clothes into slots (top, bottom, outer, shoes; hat optional), fill the remaining slots around an item the user locks, and score combinations. Simple and certainly implementable, but limited for one-pieces and layered outfits.
  - **Data-driven:** learn which items go together from real outfit data using item embeddings. More general, but data collection and fashion edge cases make it costly.
- The slot-based method will serve as the baseline; the final approach will be decided early next week.
- Recommendations will consider the whole wardrobe, without rule-based pre-filtering.

**Outfit Scoring**
- Color will be the main scoring factor, as color harmony is easy to quantify and well documented.
- Fit will be derived by comparing garment measurements with the user's body measurements.
- Material and texture are excluded for now due to their complexity.

**Personalization**
- User feedback (likes/dislikes and chat requests) will adjust the scoring weights.
- Long-term preference learning may be added in a later iteration.

**Data Sources**
- Discussed crawling Musinsa outfit snaps; feasibility, time cost and terms of use need to be checked.
- Found the AI Hub K-Fashion dataset (~1.2M expert-labeled outfit photos with category, fit and style labels). It is mostly women's clothing; label details will be reviewed after download.

**Teaching Staff Feedback**
- Keep the search space small: one top, one bottom, shoes, and an optional hat.
- Focus on diverse recommendation features (e.g., locking an item, swapping parts, adapting to weather) rather than claiming better taste than other services.
- Evaluate with metrics such as task completion time, and consider latency if we serve our own model.
- Document the models used and the rationale behind them in the Design Documentation.

### Action Items

- [x] Test whether Musinsa snaps can be crawled
- [ ] Analyze how Acloset scores outfits
- [x] Research outfit scoring methods
- [x] Download and review the K-Fashion dataset
- [x] Meet early next week to finalize the recommendation approach
- [x] Add the models used and their rationale to the Design Documentation

<br>

---

<br>

# 2026.10.12

**Participants:** Hyeon U Jeong, Dongkun Moon, Kihwan Kim, Juhyeon Choi

### Discussion

**Recommendation**
- Train a self-attention model on the AI Hub K-Fashion dataset.
- Other data sources (Musinsa, KREAM) are optional and only for better quality.

**Chat**
- Use the Gemini API with a structured prompt; consider other LLMs to save tokens.

**DB and Onboarding**
- Finalize the DB schema (user, clothes, outfit) and implement and test the full user flow.

**Next Features**
- Recommending clothes outside the wardrobe, a clothing preview, and background removal when saving clothes.

### Action Items

- [x] Test that the recommendation system works
- [ ] Find other datasets for model training
- [x] Implement the full user flow (login to recommendation) and finalize the DB schema
- [x] Implement the full UI
- [x] Find other LLMs for chatting

<br>

---

<br>

# 2026.10.21

**Participants:** Hyeon U Jeong, Dongkun Moon, Kihwan Kim, Juhyeon Choi

### Discussion

**Teaching Staff Feedback (team meeting in class)**
- Wiki Design Documentation: remove member names from the section headings, and change the diagram colours so that they read on a white background; attach the diagrams as PNG images.
- Archive the testing method: keep the four-choice (fill-in-the-blank) questions together with their correct and wrong options.
- Add baselines: compare the trained model with an untrained one and with a plain LLM recommendation. Without a baseline it is hard to judge how much better our model is.
- Show the reason for each recommendation (e.g., "recommended using ○○'s body and style information"). It can raise trust, including during user tests. A user scenario with a storyline could also be proposed.
- Code review: review each other's PRs in pairs or through the PM. Using AI is fine, and points discussed in KakaoTalk can be added to the PRs afterwards.

**Iteration 2 Feedback**
- Define more clearly how the recommendation will be evaluated, decide how far test coverage should go, and measure latency.
- The user's body data is only used for filtering now. Look deeper into how else it can be used, e.g., suggesting which garment specifications to buy.
- Research the relation between body shape, garment size and fit in more depth.
- Decide whether recommending clothes outside the user's wardrobe should take priority.

**Remaining Iteration 2 Work (due 10/23)**
- Each member writes their part of the Testing Documentation, including the coverage tool results.
- Create the `iteration-2-demo` branch and clean up the branch names.
- Clean up the wiki: diagrams that break in light mode and member names in the headings.

**Iteration 3 Feature Research**
- Virtual try-on candidates: [CatVTON](https://github.com/Zheng-Chong/CatVTON) and [FASHN VTON 1.5](https://huggingface.co/fashn-ai/fashn-vton-1.5) take a person photo and a garment photo and output a try-on image.
- [TEMU-VTOFF](https://github.com/davidelobba/TEMU-VTOFF) works the other way ("try-off"): it takes a photo of a dressed person and outputs the garment image.

### Action Items

- [x] Write each member's part of the Testing Documentation with the coverage tool results
- [x] Create the `iteration-2-demo` branch and clean up the branch names
- [x] Remove member names from the wiki headings and redraw the diagrams for light mode (PNG)
- [x] Leave code reviews on the PRs, including points discussed in KakaoTalk
- [x] Write the `iteration-2-demo` README and record the demo video
- [ ] Define the AI evaluation: frozen test set, thresholds, baselines (untrained model, plain LLM) and the archived fill-in-the-blank questions
- [ ] Measure API latency (body analysis, garment analysis, recommendation)
- [ ] Research body–size–fit relations and use body data beyond filtering
- [x] Show the reasons in recommendations
- [ ] Draft a story-based user scenario
- [x] Decide the priority of recommending clothes outside the wardrobe
- [x] Review virtual try-on / try-off models (CatVTON, FASHN VTON 1.5, TEMU-VTOFF)
- [ ] Set up review pairs so that every PR gets a review

<br>

---

<br>

# 2026.10.28

**Participants:** Hyeon U Jeong, Dongkun Moon (PM), Kihwan Kim, Juhyeon Choi

**Agenda:** Iteration 3 plan and work split

### Discussion

**Terms**
- **Try-off:** register clothes from a photo of the user wearing them (faster onboarding).
- **Try-on:** show wardrobe garments on a 3D mannequin with the user's proportions that can be rotated to see the side and back.

**Schedule**
- About one week is left. Features shown in HE are finished by Tue 11/03; the final submission is Fri 11/06.
- Keep the scope small. If the 3D view is not ready, it moves to Iteration 4.

**Group 1: Virtual Fitting (P4–P6)**
- Dress a 3D mannequin with the user's proportions in the 2D garments.
- Candidate models: CatVTON, FASHN VTON 1.5, Google Vertex AI Virtual Try-On, run on the GPU server (gpu16) or a hosted API.
- Use photos only with consent and delete them after processing.

**Group 2: Quick Garment Registration (P7–P10)**
- Upload existing gallery photos. A try-off model (TEMU-VTOFF) extracts each garment and Gemini analyses it; unusable photos are rejected with a reason.
- The existing AR registration stays.
- Measurements are estimated from the body profile with a small margin (about 1 cm).

**Group 3: Recommendation Reasons, Satisfaction and Products (P11–P15)**
- Show a short reason with each recommendation and collect a satisfaction rating in chat.
- Recommend products outside the wardrobe from the attributes our model predicts, plus "match this item".
- Only use product data with acceptable terms (no K-Fashion images, no Musinsa crawling). Size suggestions if time allows.

**Shared Rules**
- Commit each evaluation set and its pass criteria before running it.
- Keep the issue, branch and PR format, add tests in the same PR, and merge after the review partner approves.

**Next Iterations**
- Hold each kickoff on the last day of the previous iteration.
- Iteration 4 is the last feature iteration, with a UI redesign; Iteration 5 is for user feedback and alpha/beta testing.

### Action Items

- [x] Hyeon U Jeong (Group 1): try-on view and backend API
- [ ] Hyeon U Jeong (Group 1): recommendation model evaluation
- [ ] Hyeon U Jeong (Group 1): API latency
- [x] Hyeon U Jeong (Group 1): Auth/GuestImport ViewModel tests
- [x] Juhyeon Choi (Group 2): gallery-photo registration, garment and body analysis evaluation, Wardrobe/GarmentAnalysis ViewModel tests
- [x] Kihwan Kim (Group 3): recommendation reasons, chat rating, product recommendation, chat evaluation, Chat/Home ViewModel tests, HE APK by Tue 11/03 23:59, share the wiki-to-PDF tool
- [ ] Dongkun Moon (PM): help Group 1 with testing
- [x] Dongkun Moon (PM): update the wiki after HE
- [x] All: merge the HE screens into `develop` by 11/03

<br>

---

<br>

# 2026.11.01

**Participants:** Hyeon U Jeong, Dongkun Moon (PM), Kihwan Kim, Juhyeon Choi

**Agenda:** Mid-iteration check-in and HE preparation

### Discussion

**Iteration 3 Tasks**
- Went through the schedule rows P1–P20 and confirmed the owner and deadline of each task.
- Features shown in HE (worn-photo registration, recommendation reasons and chat rating, matching items) are finished by Tue 11/03; AI module tests and ViewModel tests by 11/04.
- Virtual try-on: FASHN VTON gives the best quality so far (Vertex AI is paid, CatVTON is lower quality), but waiting time and broken results are still a problem. It is left out of HE if it is not stable by 11/02.

**HE Preparation**
- HE is on Wed 11/04. The APK is submitted to eTL as a ZIP by Tue 11/03 23:59.
- Evaluators install the APK on their own phones and start from login, so every account needs a ready wardrobe to see recommendations right away.
- K-Fashion photos cannot be used for the dummy wardrobe because of the AI Hub licence.
- Check the school server and the APK on the team phone over eduroam before HE.

### Action Items

- [x] All: merge the HE features into `develop` and deploy them to `main` by 11/03
- [x] Kihwan Kim: build the HE APK and submit it by 11/03 23:59
- [x] Dongkun Moon (PM): prepare a dummy wardrobe for every account and check the server and the APK on the team phone
- [x] Hyeon U Jeong: decide whether virtual try-on goes into HE (left out; moved to Iteration 4)
- [x] All: finish the body analysis, garment analysis and chat AI module tests (original deadline: 11/04)
- [ ] All: finish the recommendation model evaluation (original deadline: 11/04)
- [x] All: finish the ViewModel tests (original deadline: 11/04)

<br>

---

<br>

# 2026.11.04

**Participants:** Hyeon U Jeong, Dongkun Moon (PM), Kihwan Kim, Juhyeon Choi

**Agenda:** Heuristic Evaluation in class, then the Iteration 3 TA meeting

### Discussion

**Heuristic Evaluation (Round 1)**
- Evaluators used the HE APK with the shared dummy wardrobe; recommendations, chat, worn-photo registration and deletion all ran on the school server.
- 홈: two refresh buttons with no clear difference, and the floating button can slip below the screen.
- 옷장: camera registration cannot use a worn photo, one value appears in two spellings (노말 / 노멀), and the delete icon looks like a pencil.
- 대화로 수정하기: no undo after saving to the 코디북, no auto-scroll for new messages, and trip requests ("다음 주 도쿄") are not handled.
- Account: the 코디북 seemed to disappear after logging out.
- The TA and the professor asked for continuous learning from user data, schedule-aware recommendations (a different outfit for a repeated event) and a laundry mode (set a garment aside without deleting it).

**TA Meeting Feedback**
- The final lecture will have many users at once: make sure the API calls and the school server hold up under that load.
- Make virtual try-on work properly.
- Decide how the garment analysis will be tested.
- Musinsa: look at the whole wardrobe and show what is missing for the coming season ("you have these, so these items you can buy would help").
- The recommender's 48.8 % fill-in-the-blank accuracy is only shown as better than chance (25 %), and it is low. Compare it with other models or apps, or run a survey (for example 20 people rating outfits from 1 to 7).
- The fit score itself is low and hard to read. Instead of a score, show three pros and three cons and state why points were taken off.

### Action Items

- [ ] All: add the HE fixes and the TA feedback to the Iteration 4 schedule (A-tasks)
- [x] Hyeon U Jeong: virtual try-on with outerwear
- [x] Hyeon U Jeong: recommender evaluation against other models
- [ ] Hyeon U Jeong: conduct a rating survey
- [x] Juhyeon Choi: garment analysis evaluation method and set
- [x] All: assign the remaining HE fixes (홈 buttons, labels and icons, chat undo and auto-scroll, trip requests, 코디북 after logout) at the Iteration 4 kickoff
- [x] Dongkun Moon (PM): acceptance test plan, HE summary and wiki updates
- [x] Dongkun Moon (PM): prepare the `iteration-3-demo` branch
- [ ] Dongkun Moon (PM): eTL submission
- [ ] Dongkun Moon (PM): load test before the final lecture
- [x] All: write your part of the AI Collaboration Report – Iteration 3 by 11/06


<br>

---

<br>

# 2026.11.09

**Participants:** Hyeon U Jeong (PM), Dongkun Moon, Kihwan Kim, Juhyeon Choi

**Agenda:** Iteration 4 planning and UAT preparation

### Discussion

**Progress Since HE**
- Added test coverage and completed try-on, try-off, and wardrobe recommendation work.

**Iteration 4 Schedule**
- Iteration 4 runs through Fri 11/20 23:59.
- Prioritize the assigned features and HE fixes; additional improvements are lower priority.

**UI/UX and Design — Juhyeon Choi**
- Improve the overall design, visual consistency, and readability.
- Review `/Impeccable` and apply it where useful.
- Continue design improvements across Iterations 4 and 5, coordinating final UI polishing with the feature owners.

**Product Recommendation — Kihwan Kim**
- Recommend garment types outside the user's wardrobe that have high compatibility scores, with relevant Musinsa links.
- Lower priority: analyze the whole wardrobe and suggest missing items, such as a gray sweater or an ivory cardigan.

**HE Feedback and Chat Enhancements — Dongkun Moon**
- Address the overall HE feedback.
- Extend chat to handle requests involving locations, dates, and trips.
- Lower priority: investigate ways to reduce waiting time as API calls increase.
- Test the feasibility of Google Calendar or device calendar integration for context-aware recommendations. Drop the experiment if it requires social login or substantial account/database changes.

**Scope Decisions**
- Exclude retraining the shared model with accumulated user feedback this semester: realistic multi-user evaluation is not feasible within the course.
- Do not add a laundry mode for now. Users can keep the other items locked and replace an unavailable garment through the existing recommendation flow.
- Discussed letting users swipe through three recommended outfits and regenerating the set on refresh, instead of showing a confusing counter.

**Shared Rules and Iteration 5**
- Anyone may fix small UI/UX issues, such as duplicate buttons. Share the planned work in KakaoTalk to avoid overlap, and notify the team after completion.
- In Iteration 5, each member will use the app and address feedback from actual use.

**UAT**
- Use the 11/09 version, immediately after Iteration 3, for UAT.
- Ongoing work may be merged into `develop`, but keep new changes out of `main` to preserve the UAT version.
- Prepare the UAT test documentation by Fri 11/13. Upload partial drafts early so the teaching staff can provide feedback.
- Conduct UAT on Mon 11/16.

### Action Items

- [ ] Juhyeon Choi: improve UI/UX consistency and readability; review `/Impeccable`
- [ ] Kihwan Kim: implement product recommendations with relevant Musinsa links
- [ ] Dongkun Moon: address HE feedback and extend chat for locations, dates, and trips
- [ ] All: share small UI/UX fixes in KakaoTalk and coordinate overlapping work
- [ ] All: prepare the UAT test documentation by 11/13 and keep the 11/09 UAT version unchanged
- [ ] All: complete the planned Iteration 4 work by 11/20 23:59

<br>

---

<br>

# 2026.11.11

### Discussion

**HE Feedback and Chat Enhancements — Dongkun Moon**

- Make the compatibility score more intuitive. Consider a star rating or a ranking, such as “1st out of N outfit combinations.”
- Completed the calendar integration feature.

**UI/UX and Design — Juhyeon Choi**

- Remove metrics users do not need, such as accuracy percentages. Keep the interface minimal and show only essential features.
- Explore an Apple-inspired design for the wardrobe screen.

**Product Recommendation and Performance — Kihwan Kim**

- Wardrobe-wide recommendations do not need to be mathematically precise. Test locally and include the feature if the results are useful from a user's perspective.
- Investigate server-side improvements in the deployed environment and whether changes to API request handling can reduce response times.

<br>

---

<br>

# 2026.11.23

**Agenda:** UAT Cycles 1 and 2 feedback review and task assignment

### Discussion

**Functional Feedback — Dongkun Moon**

- Require login to use the app and remove guest access. Remove any remaining guest-specific database structures and backend logic.
- Select the slowest feature for deeper performance analysis, even though latency is not currently a major problem. For example, examine the virtual-fitting processing flow and whether pipelining could improve it.
- Test failed chat cases and the accuracy of request interpretation.
- Show the reason for the changes immediately after an outfit is modified through chat.
- Fix the issue where the first recommended outfit stays unchanged after refreshing recommendations.
- Provide a visible processing status so users can follow virtual-fitting generation progress.
- Prevent the same outfit from being saved to the Codi Book more than once.
- Give particular emphasis to recommendation testing and evaluation in the Recommendation Testing Evaluation Document.

**Home and Chat UI/UX Feedback — Juhyeon Choi**

- Improve the location selector opened by tapping the region name at the top left of Home. Consider a location search field or selecting a pin on a map.
- Make it more intuitive that the star button at the top right of chat saves the outfit.
- Move the New Recommendation button higher on the Home screen.
- Hide compatibility scores and star ratings from users on Home.

**Wardrobe, Codi Book and My Profile UI/UX Feedback — Kihwan Kim**

- Consider pinch-to-zoom adjustment of the wardrobe card grid between 2 × 2 and 4 × 4 layouts.
- Give the Wardrobe Analysis and Register buttons equal widths.
- Make the All, Tops, Bottoms, Outerwear and Shoes tabs evenly fill the available horizontal space. Show the shoes icon even when no shoes are registered.
- Add space between the Codi Book slide's page indicator, such as 4/5, and the text below it.
- When a photo without a person is selected during garment registration, show the error message at the top of the screen.
- Give the Analyze buttons used across different screens distinct names that clearly communicate their purposes.
- Make the garment deletion action easier to find.

**Shared UI/UX Rules**

- Remove unnecessary or lengthy explanatory text from every screen.
- Standardize the placement, visual style and wording of error messages.
- Each owner will continue improving unintuitive interactions and inconsistencies in their assigned screens.

### Out of Scope

- Fixing the UAT-reported issue where garment changes through chat do not work correctly. Failure-case testing and request-interpretation validation remain assigned above.
- Adding a trash and restore feature for garments deleted from the wardrobe.
- Expanding matching-item recommendations beyond fixed category pairs, such as recommending only bottoms for a top, to include all relevant categories such as outerwear, and offering multiple external recommendation options.

<br>

---

<br>

# 2026.11.25

**Participants:** Hyeon U Jeong (PM), Dongkun Moon, Kihwan Kim, Juhyeon Choi

**Agenda:** Scope updates and alpha/beta testing preparation

### Discussion

**Server Management and Additional Features — Kihwan Kim**

- Shift scope from UI/UX work to server management and additional features.
- Design an API-based mechanism for receiving server-error reports in preparation for alpha/beta testing.
- Design an in-app popup for collecting user feedback.

**Wardrobe, Home and Codi Book UI — Dongkun Moon**

- Improve the Wardrobe, Home and Codi Book interfaces.

**Onboarding UI/UX — Juhyeon Choi**

- Improve the onboarding UI/UX.

**Documentation and Testing Preparation — Hyeon U Jeong (PM)**

- Update the project documentation to reflect the latest state of the project.
- Create a Google Form for testing.

**Shared Tasks**

- Consider whether any additional metrics should be defined.
- Continue sharing UI/UX feedback across the team.

<br>

---

<br>

# 2026.12.02

**Agenda:** Body analysis and onboarding updates; poster preparation

### Discussion

**Body Analysis and Server Error Handling — Dongkun Moon**

- Improved body analysis with `bodyM`-based correction for cases where photo-only measurements are inaccurate with certain clothing.
- Fixed the display issue where only hanger placeholders remained visible when the server was down.

**Onboarding — Juhyeon Choi**

- Removed Skip buttons from onboarding steps where skipping should not be allowed.

**Poster Preparation**

- Start preparing the poster in advance.
- Emphasize technical depth, especially the testing methods used for the recommendation model and the try-off model.
