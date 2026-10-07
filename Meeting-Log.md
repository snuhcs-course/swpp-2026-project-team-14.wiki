## 2026.09.30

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

---

## 2026.10.07

**Participants:** Hyeon U Jeong, Dongkun Moon, Kihwan Kim, Juhyeon Choi (teaching staff joined for the feedback session)

**Topic:** How to design the outfit recommendation algorithm

### Discussion

**Wardrobe Pre-filtering**
- Discussed whether to remove items with rules before recommending (e.g., skirts for male users).
- Agreed not to: what users keep in their wardrobe already reflects their taste, so the whole wardrobe is used as the candidate pool.

**Slot-based Recommendation (Kihwan's proposal)**
- Group clothes into slots: **hat, top, bottom, shoes**. An **outer** slot was suggested for layered looks such as a cardigan over a shirt.
- The user locks the one item they definitely want to wear, and the system fills the remaining slots in two stages:
  1. For each empty slot, pick the top 5–10 candidates that match the locked item.
  2. Score every combination of those candidates, keep the top ~10 outfits, and send them to Gemini to describe each outfit's style. The user chooses from 5–10 suggested outfits.
- Pros: items in the same slot never need to be compared, so far fewer pairs are scored than when every item is compared with every other item (O(n²)). Slots also make it easy for users to lock "the top" or "the outer".
- Cons: one-pieces cover both the top and bottom slots, layering (shirt + knit + coat) puts several items in one slot, and belts and other accessories fit no slot. Proposed handling:
  - Users choose the category when registering an item, with a combined option for one-pieces and long dresses.
  - Main slots are limited to top, bottom, outer and shoes. Everything else is treated as an accessory left to the user, and the hat slot is optional.
  - Concern: a fixed slot set may look too simple and limit the project's technical depth.
- Alternative raised: recommend a complete outfit whose number of items varies with the season and weather (a top and bottom in summer; outer, shirt, knit and pants in winter). A middle ground is to keep the slots but make them optional, letting the weather decide which ones to fill (e.g., skip the outer on a warm day). Recommending multi-layer outfits was judged hard.

**Scoring an Outfit**
- Quantifying how good an outfit is remains the core open problem.
- Proposal: score top–bottom pairs on **color + fit**, and every other pair on **color only**.
  - Color is easy to quantify, and color-harmony references, palettes and datasets already exist.
  - No dataset for fit compatibility has been found. With garment and body measurements, we can still tell whether an item's fit suits the user's body.
- Material/texture (e.g., which shoes go with denim) is excluded for now, since we cannot build a material × item compatibility table ourselves. It may be revisited later if time allows.
- Asking an LLM to re-check materials for only the top candidates was considered, but it would at least double token usage.

**Personalization & Feedback**
- Envisioned flow: body profile + preferred fit (slim/regular) + owned clothes → score each item → recommend the highest-scoring outfits → when the user says "I don't like this" in the chat, the backend adjusts the scoring weights.
- Storing like/dislike feedback to learn each user's taste would clearly improve quality. It can be added as an extra feature in Iteration 4 or 5.
- Since a good outfit is subjective (a good recommendation for one member may not be for another), long-term per-user feedback is needed. One idea is to let users swipe like/dislike on many outfits (Tinder-style) to build a personal scoring baseline.

**Learning Combinations from Musinsa Snaps (Dongkun's proposal)**
- Crawl Musinsa products and their "snap" photos (outfit photos tagged with the products worn). Items that appear in the same snap count as a good match, and item embeddings are learned so that items worn together end up close to each other, as in word embeddings.
- Concerns:
  - Musinsa's "searched together" recommendations may come from co-click or co-purchase data rather than curation, and not every snap shows a good outfit (could filter by likes).
  - All recommendations may end up in a uniform "Musinsa style".
  - Many products have no snaps. Fallback: use snaps of similar items, or score on color + fit only.
  - Crawling cost and risk: a past crawl of ~40k records took ~11 hours, and the site's terms of use and IP blocking are open questions. The crawl would be one-time and non-commercial, but the legal side is unclear.
  - A user's own garment cannot be mapped to a specific Musinsa product, so product-level co-occurrence cannot be used directly when the user locks an item. Counterpoint: learn at the attribute level instead (e.g., khaki field jacket + washed jeans) from product images, so the knowledge transfers to users' clothes.
- Related UX point: making users pick an item first is a burden when they don't know what to wear. It makes sense to recommend complete outfits first and let the chat lock or swap items afterwards. Both flows are needed in the end.

**Comparing the Two Approaches**

| | Slot-based (color/fit scoring) | Data-driven (learned from outfit data) |
|---|---|---|
| Data | The user's wardrobe only | External outfit data (Musinsa snaps or K-Fashion) |
| Scoring | Pairwise color (+ fit for top–bottom) | Learned compatibility of a whole outfit |
| Strength | Certainly implementable; cheap to compute | More general combinations, including layering |
| Weakness | Limited categories, no layering, likely lower quality | Data collection, category classification, many fashion edge cases (ribbons, chokers, items tied at the waist, knee-high boots with long pants) |

- The two approaches are fundamentally different, so switching later would be costly. The slot-based method is the **baseline** we can definitely build; the question is whether a better approach is feasible.
- Spending all of Iteration 2 on research would take too long, so the approach must be chosen **next week**.
- Competitor check: Acloset did not work well in one member's trial. It needs many registered clothes, and garment photos are not cleanly cropped from the background.

**K-Fashion Dataset (AI Hub)**
- Found during the meeting: about 1.2M real outfit photos labeled by experts, with item category (coat, t-shirt, blouse, …), outer/top/bottom/one-piece, fit (loose, crop, …) and style (e.g., "lovely", "feminine", which is somewhat subjective).
- Mostly women's clothing (reportedly about a quarter is unisex), and the sample images were almost all skirts. Whether color is labeled needs to be checked after downloading.
- It could replace Musinsa snaps as training data: input = the set of items in one outfit, output = a compatibility score (0–100), using item embeddings.
- Proposal: since most labeled items are tops and bottoms, recommend tops and bottoms precisely with the learned model, and suggest hat and shoe **colors** with a small color-harmony model.

**Fit: Measurements vs. Fit Labels**
- K-Fashion labels fit as categories (loose, crop, …). Our garment measurement is still useful: comparing garment measurements with the user's body measurements yields the fit category on that user (e.g., a shoulder-width difference above a threshold → loose).
- Letting users pick the fit manually is possible but adds friction.

### Feedback from Teaching Staff

- Taste-based recommendation is inherently hard (a past team built food recommendation, which was even harder). Our advantage is that body shape is an objective factor, which allows a first-stage filter (e.g., never recommend items that clearly won't fit).
- Color harmony is also subjective to some degree. Using the user's everyday outfits (OOTD) was suggested; the team was concerned about the extra effort it asks of users.
- Chat feedback reflects today's situation (short-term), while preferences such as "I like oversized fits" are long-term. Combining the two well is a hard problem.
- Similar app: 날씨날씨 (Nalssi Nalssi), which suggests clothes based on the weather. StyleMate is like adding the user's own wardrobe to it: it can substitute items the user owns and estimate the fit. The most important and hardest question is how *plausible* a combination is, so look into related research.
- **Keep the search space small:** one top, one bottom, one pair of shoes, and a hat handled separately.
- Proving that "our recommendations please users more than other services" is very hard without a large-scale study. Instead, show **diverse, interesting recommendation features**: e.g., keep the top but show other bottoms, lock the top or the shoes, or keep a similar vibe when the weather changes. Recommendation quality only needs to be reasonable (no yellow-and-red "Crayon Shin-chan" outfits).
- **Evaluation:** rather than asking how much users liked a recommendation, measure **task completion time** (how much faster users pick an outfit) and other recommendation-specific metrics. These count toward technical depth.
- Training and serving our own model on K-Fashion (transformer or MLP) also adds technical depth, but **latency** must be handled, since an answer that arrives after 5 minutes is unusable. Reducing latency is another way to show technical depth.
- Iteration 1 will be submitted at the scope presented today. **The Design Documentation must describe which models we use and why they are useful.**

### Decisions

- Recommend from the whole wardrobe, without rule-based pre-filtering.
- Baseline: slot-based recommendation (top, bottom, shoes; hat handled separately; whether to add an outer slot is still open), scored on color, plus fit for top–bottom pairs. Material is out of scope for now.
- The fit category is derived from garment measurements vs. body measurements.
- Each member researches alternatives, and the final approach (slot-based vs. data-driven) is chosen at a meeting early next week.

### Action Items

- [ ] Test whether Musinsa snaps can be crawled (login requirement, time needed, blocking/terms of use) — Juhyeon
- [ ] Analyze how Acloset scores outfits by inspecting its APK — Hyeon U
- [ ] Research methods for scoring garments and outfits — Dongkun
- [ ] Download the K-Fashion dataset and check its labels (color, fit, category) and men's/unisex coverage
- [ ] Everyone: research existing services and related work on outfit compatibility/recommendation
- [ ] Hold a follow-up meeting early next week (Monday on Zoom, or before Wednesday's class) to choose the approach
- [ ] Add the models used and their rationale to the Design Documentation before the Iteration 1 deadline (10/09)