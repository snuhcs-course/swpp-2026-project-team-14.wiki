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

- [ ] Test clothing analysis model and measurement accuracy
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
- [ ] Show the reasons in recommendations and draft a story-based user scenario
- [x] Decide the priority of recommending clothes outside the wardrobe
- [ ] Review virtual try-on / try-off models (CatVTON, FASHN VTON 1.5, TEMU-VTOFF)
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

- [ ] Hyeon U Jeong (Group 1): try-on view and backend API, recommendation model evaluation, API latency, Auth/GuestImport ViewModel tests
- [ ] Juhyeon Choi (Group 2): gallery-photo registration, garment and body analysis evaluation, Wardrobe/GarmentAnalysis ViewModel tests
- [x] Kihwan Kim (Group 3): recommendation reasons, chat rating, product recommendation, chat evaluation, Chat/Home ViewModel tests, HE APK by Tue 11/03 23:59, share the wiki-to-PDF tool
- [ ] Dongkun Moon (PM): help Group 1 with testing, update the wiki after HE
- [ ] All: merge the HE screens into `develop` by 11/03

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
- [ ] All: finish the AI module tests and ViewModel tests by 11/04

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
- [ ] Hyeon U Jeong: virtual try-on with outerwear; recommender evaluation against other models and a rating survey
- [ ] Juhyeon Choi: garment analysis evaluation method and set
- [ ] All: assign the remaining HE fixes (홈 buttons, labels and icons, chat undo and auto-scroll, trip requests, 코디북 after logout) at the Iteration 4 kickoff
- [ ] Dongkun Moon (PM): acceptance test plan, HE summary and wiki updates; `iteration-3-demo` branch; eTL submission; load test before the final lecture
- [ ] All: write your part of the AI Collaboration Report – Iteration 3 by 11/06

