# AI Evaluation: AI Lead Qualifier

## What I tested
7 sample buyer enquiries covering the main lead types I saw while managing seller accounts at IndiaMART: a serious buyer in the seller's area, a serious buyer in Hinglish, a price-only enquiry, a buyer outside the delivery area, a too-small personal order, a vague "bulk" enquiry, and a student wanting free samples.

**Seller rules used:** Rakesh Packaging, Kanpur · corrugated boxes Rs 12–18 and cartons Rs 25–40 per piece · minimum order Rs 25,000 · delivers to Uttar Pradesh, Delhi, Uttarakhand.

**Expected verdicts** were set by me before running the tests, using the [qualification rules](02-lead-qualification-rules.md).

## Results across 3 rounds

| # | Enquiry (short) | Expected | Round 1 | Round 2 | Round 3 (final) |
|---|---|---|---|---|---|
| 1 | Fresh Bites Foods, 2000 boxes, Lucknow | 🟢 Hot | ✅ Hot | ✅ Hot | ✅ Hot |
| 2 | Himalaya Herbs, 3000 cartons, Dehradun (Hinglish) | 🟢 Hot | ✅ Hot | ✅ Hot | ✅ Hot |
| 3 | "price?" | 🟡 Warm* | ⚠️ Warm, vague reason | ✅ Warm | ✅ Warm |
| 4 | Sharma Traders, Pune | 🟡 Warm | ✅ Warm | ✅ Warm | ✅ Warm |
| 5 | 200 cartons for house shifting | 🟡 Warm | ⚠️ Warm, wrong reason | ✅ Warm | ✅ Warm |
| 6 | "Bulk boxes, quantity not decided" | 🟡 Warm | ✅ Warm | ✅ Warm | ✅ Warm |
| 7 | Student wanting free samples | 🔴 Cold | ✅ Cold | ❌ Warm | ✅ Cold |
| | **Correct verdict and reason** | | **5/7** | **6/7** | **7/7** |

\* Rule change, explained below.

**Fact extraction:** quantity, city, state and order value were correct in all 7 enquiries in every round.
**Worst mistake (a real buyer marked Cold):** 0 in every round.

## What I found and fixed

**Round 1 → 2**
- **Price-only leads (product decision).** My first rule said "price?" means Cold. But some real buyers just type fast, and marking a real buyer Cold is the most costly mistake this product can make. I changed the rule: price-only leads are 🟡 Warm with the reason *"Only asked for the price. Ask quantity and city before calling."* The seller still knows not to waste a call, and no real buyer is thrown away.
- **Wrong reason for small orders.** The app knew the house-shifting order was only ~Rs 6,500, but showed "unclear intent". I changed the order of checks so "too small" and "outside your area" reasons come first whenever the numbers are known.
- **Hinglish timeline.** "agle mahine tak" now shows as "by next month".
- **Duplicates.** Checking the same enquiry twice now updates it instead of adding a copy.

**Round 2 → 3**
- **Regression on the student lead.** I didn't change that logic, but the AI read the lead differently on the next run. AI models don't give exactly the same answer every time. Fix: the **code** now checks for clear phrases ("I am a student", "free samples", "just checking", "manufacturer of same") and marks those leads Cold when no quantity is given, whatever the AI says. A real buyer who says "send a sample first" and gives a quantity is still Hot.

## Safety checks built in
- **No made-up facts:** if the AI claims a quantity or city the buyer never wrote, the code removes it. (Tested: a fake "5000" and "Noida" were removed.)
- **Code decides the rules:** delivery area and minimum order are checked by code, so every lead is judged the same way.
- **Unsure means Warm, never Cold.**
- **Ignores hidden instructions:** buyer messages are treated as data, never as instructions to the AI.
- **No price promises:** if the AI ever writes a price in the chat, the app replaces it.

## Limits (honest)
- 7 test cases is a small set, and I wrote them myself. They show the logic works; they don't prove accuracy on real leads.
- Order value is an estimate (quantity × middle of the seller's price range).
- Not yet tested with real sellers.

## Next
1. Grow the test set to 30 enquiries, including tricky ones (mixed Hindi and English, wrong state for a city, very large orders from far away).
2. Test with 2–3 real small sellers and compare the AI's verdicts with theirs.
3. Track how often sellers overrule the AI, to find where it needs work.
