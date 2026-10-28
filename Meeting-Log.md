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

**Participants:** Dongkun Moon (PM), Kihwan Kim, Juhyeon Choi

Hyeon U Jeong could not attend; Group 1 was assigned to him and shared after the meeting.

### Discussion

**Terms**
- **Try-off:** registering clothes from a photo of the user wearing them, so that setting up the wardrobe during onboarding is faster.
- **Try-on:** showing garments that are already in the wardrobe on a model with the user's body proportions. The goal is a 3D view that can be rotated to see the side and the back. This is the step that shows the user the final outfit.

**Iteration 3 Timeline and Scope**
- About one week is left. The submission is on Fri 11/06, but the HE build must be ready before that, so the target is to finish the features by Tue 11/03.
- Keep the scope small. If the 3D view is not ready in time, it moves to Iteration 4; the 2D outfit view already exists.
- The HE APK is built from `develop`, so each group merges the screens shown in HE into `develop` by 11/03.

**Group 1: Virtual Fitting (P4–P6), Hyeon U Jeong**
- The current outfit screen shows separate 2D garment photos with their backgrounds. The feedback was that this looks unfinished.
- Build a 3D mannequin with the same proportions as the user's body, dress it in the 2D garments, and let the user rotate it to see the side and the back.
- Candidate try-on models: CatVTON, FASHN VTON 1.5 and Google Vertex AI Virtual Try-On.
- Run the chosen model on the GPU server (gpu16) or through a hosted API, behind a backend API that takes the recommended outfit and the user's full-body photo and returns the fitted image. The owner chooses the approach. Hosted image generation can be expensive, so check the cost first.
- In the app, a button on today's outfit and in the Codibook shows the fitted image.
- Use the photo only with the user's consent and delete it right after processing.
- Testing (wiki):
  - Recommendation model evaluation: freeze a set of K-Fashion fill-in-the-blank questions (4 options), check the answers against the reference labels, and compare with baselines (untrained model, PMI only, LLM recommendation). K-Fashion source data is never committed.
  - API latency for body analysis, garment analysis, recommendation and chat.
  - ViewModel tests for Auth and GuestImport.
- Dongkun Moon helps this group and tests part of it.

**Group 2: Quick Garment Registration (P7–P10), Juhyeon Choi**
- Discussed whether the user should take a new photo wearing the clothes or upload photos they already have. Taking a new full-body photo is not much faster than registering garments one by one, so the feature uses existing photos from the gallery (e.g., a photo from a day out with friends where the user likes the top they wore).
- If a photo can be analysed, the garments are extracted, flattened and added to the wardrobe. If not, the app says why (too wrinkled, low confidence, too much of the garment hidden).
- The existing registration with AR measurement stays. This is an additional option that answers the feedback that onboarding is tedious.
- Measurements cannot be taken from such photos: the distance between the phone and the person is unknown without a depth sensor. Decision: estimate them from the user's body profile with a small margin (about 1 cm, adjusted per measurement by the owner).
- Steps:
  - Run a try-off model such as TEMU-VTOFF on the photo to get separate top, bottom and outerwear images.
  - Run the existing Gemini garment analysis on each image to fill in the name, category, colour and details.
  - Edit and save several garments at once on a confirmation screen.
  - Decide whether the fit and length labels are chosen by the user or estimated from the body, since there are no AR measurements.
- Testing (wiki):
  - Garment analysis evaluation: freeze 30+ labelled garment photos and compare Gemini's output per attribute.
  - Body analysis evaluation: check that results on reference bodies stay within a cm tolerance.
  - ViewModel tests for Wardrobe and GarmentAnalysis.

**Group 3: Recommendation Reasons, Satisfaction and Product Recommendation (P11–P15), Kihwan Kim**
- Recommend products outside the wardrobe with our existing model: given the items the user has (e.g., a top), the model predicts the attributes of the missing item (e.g., the bottom). Kihwan proposed turning those attributes into a filtered Musinsa search and returning a few product links, shown in chat or through try-on.
- Constraint: product data must come from a source whose terms allow it (a public API or a permitted dataset). K-Fashion images and Musinsa crawling cannot be used.
- Optional, if time allows: size is the main worry when buying new clothes, so use the body profile to suggest a size for each product. Owned garments did not need this, since they already fit the user.
- Show a short reason with each recommended outfit, based on the body, colour combination, weather and taste scores (e.g., "Recommended based on your body and style information").
- In chat, let the user rate a recommendation (stars or a like) and store the rating in the database for the satisfaction evaluation.
- "Match this item": pick one garment and find matching tops or bottoms from the wardrobe and the products with the existing model.
- Testing (wiki):
  - Chat evaluation: 30+ frozen cases scored with a fixed rubric.
  - ViewModel tests for Chat and Home.
- HE APK: build from `develop`, check it on a real phone and submit it by Tue 11/03 23:59.

**Shared Rules**
- For every AI evaluation, commit the evaluation set and the pass criteria before running it. The commit history can be checked.
- Merge the screens shown in HE (onboarding, recommendation reasons, satisfaction rating) into `develop` by 11/03.
- Keep the existing issue, branch and PR format. Add tests in the same PR as the feature and merge after the review partner approves. PR reviews had not been done consistently, so they start now.
- The PM updates the wiki after HE. Kihwan will share the tool he used to export the wiki pages to PDF for the eTL submission.

**Plan for the Remaining Iterations**
- Iteration meetings take place in the Wednesday classes, which delays the start of each iteration by about a week. Proposal: hold the next kickoff on the last day of the current iteration (Friday), at the latest from Iteration 5.
- Treat Iteration 4 as the last feature iteration. Iteration 5 is for user feedback and alpha/beta testing.
- Redesign the UI in Iteration 4: the current orange and ivory theme looks too much like the AI tool's own style.

### Action Items

- [ ] Group 1 (Hyeon U Jeong): 3D mannequin try-on view and try-on backend API, recommendation model evaluation, API latency, Auth/GuestImport ViewModel tests
- [ ] Group 2 (Juhyeon Choi): garment registration from gallery photos with a try-off model and body-based measurement estimates, garment and body analysis evaluation, Wardrobe/GarmentAnalysis ViewModel tests
- [ ] Group 3 (Kihwan Kim): recommendation reasons, chat satisfaction rating, product recommendation and "match this item", chat evaluation, Chat/Home ViewModel tests
- [ ] Commit every evaluation set and its pass criteria before running the evaluation
- [ ] Merge the HE screens into `develop` and submit the HE APK by Tue 11/03 23:59
- [ ] Review each PR with the assigned partner before merging
- [ ] Update the wiki after HE (PM) and share the wiki-to-PDF tool (Kihwan)
- [ ] Hold the next iteration's kickoff on the last day of the current iteration
