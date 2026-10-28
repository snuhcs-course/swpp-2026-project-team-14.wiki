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
- [ ] Finalize clothing attributes and DB schema
- [ ] Share and refine Figma wireframe
- [ ] Update Requirements & Design Documents
- [ ] Complete clothing registration flow
- [ ] Start designing the outfit recommendation feature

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

- [ ] Test whether Musinsa snaps can be crawled
- [ ] Analyze how Acloset scores outfits
- [ ] Research outfit scoring methods
- [ ] Download and review the K-Fashion dataset
- [ ] Meet early next week to finalize the recommendation approach
- [ ] Add the models used and their rationale to the Design Documentation

<br>

---

<br>

# 2026.10.12

**Participants:** Hyeon U Jeong, Dongkun Moon, Kihwan Kim, Juhyeon Choi

**Recommendation Algorithm and Dataset**
- Dataset: 
- Algorithm: use self-attention model

**cf) find other dataset**
- From Musinsa, KREAM, etc.
- Not essential, just for improving recommendation quality.

**Personalization through LLM chatting**
- Use GEMINI API KEY for natural-language conversation, receive recommendation request via formal prompt
- Or we can use other LLM models to save tokens

**Design DB Schema and Onboarding UI**
- Finalize DB Schema of 3 tables(user, clothes, outfit)
- Implement total user flow UI and test

**Next Feature**
- Clothes(not in my wardrobe) recommendation
- Clothing preview system
- Image preprocessing(remove backgrounds, ...) when saving clothes

### Action Items
- [ ] Test Recommendation system works
- [ ] Find other dataset for model training
- [ ] Implement total user flow(login ~ recommendation) and finalize db schema
- [ ] Implement total UI
- [ ] Find other LLM models for chatting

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
- [ ] Write the `iteration-2-demo` README and record the demo video
- [ ] Define the AI evaluation: frozen test set, thresholds, baselines (untrained model, plain LLM) and the archived fill-in-the-blank questions
- [ ] Measure API latency (body analysis, garment analysis, recommendation)
- [ ] Research body–size–fit relations and use body data beyond filtering
- [ ] Show the reasons in recommendations and draft a story-based user scenario
- [ ] Decide the priority of recommending clothes outside the wardrobe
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
- [ ] Kihwan Kim (Group 3): recommendation reasons, chat rating, product recommendation, chat evaluation, Chat/Home ViewModel tests, HE APK by Tue 11/03 23:59, share the wiki-to-PDF tool
- [ ] Dongkun Moon (PM): help Group 1 with testing, update the wiki after HE
- [ ] All: merge the HE screens into `develop` by 11/03
