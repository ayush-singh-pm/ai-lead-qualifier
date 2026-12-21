# PRD: AI Lead Qualifier

**Author:** Ayush Singh · **Status:** v1 (MVP) · **Related:** [Problem statement](01-problem-statement.md) · [Qualification rules](02-lead-qualification-rules.md) · [Personas](03-personas.md)

## 1. Summary
Small B2B sellers waste hours on fake, not-serious and too-small buyer enquiries. The AI Lead Qualifier chats with each new enquiry, collects the key facts, and gives the seller a ranked list: 🟢 Hot, 🟡 Warm or 🔴 Cold, each with a one-line reason.

## 2. Target user
**Primary:** Rakesh, owner of a small manufacturing or trading business who handles all leads himself.
**Secondary:** Priya, the real buyer, who needs quick, polite, clear questions.

## 3. Goals and non-goals
**Goals**
- Sellers spend time only on serious buyers whose orders fit their business
- Every verdict is explained, so the seller can trust or overrule it

**Non-goals (v1)**
- The AI does not negotiate, quote prices or promise delivery dates
- No direct connection to IndiaMART or WhatsApp yet (v1 uses sample and typed-in enquiries)
- No payments, invoices or order management

## 4. User stories
1. As a seller, I set my **products, minimum order value and delivery states** once, so every lead is judged by my rules.
2. As a seller, I **paste a buyer enquiry** and get a verdict with a reason in seconds.
3. As a buyer, I get **short, polite questions one at a time** and a clear "the seller will contact you" at the end.
4. As a seller, I see a **ranked lead list** (Hot first) with the key facts: quantity, city, timeline, order value.
5. As a seller, I can **overrule a verdict** (e.g. mark a Cold lead as Hot), so the product learns where it's wrong.

## 5. How it works
1. **Seller setup:** products, price range per unit, minimum order value, delivery states.
2. **Conversation:** the AI asks up to 5 questions (product and quantity, city and state, timeline, business name or GST, special needs). It stops early if the buyer has already given the answers.
3. **Fact extraction (AI):** the AI turns the chat into structured facts: product, quantity, unit, city, state, timeline, business name, plus seriousness signals and contradictions.
4. **Rule checks (code, not AI):**
   - Location fit: is the buyer's state in the seller's delivery list?
   - Size fit: estimated order value = quantity × seller's price, compared with the minimum order
5. **Verdict:** combines seriousness (AI) with the rule checks (code) using the rules in `02-lead-qualification-rules.md`. If anything is unclear, the default is 🟡 Warm, so no possible buyer is thrown away.
6. **Lead list:** sorted Hot, Warm, Cold, each with a one-line reason.

**Why split AI and code:** the AI is good at reading messy human messages; the code is exact and consistent at applying the seller's rules. Each does the job it's best at.

## 6. Feature prioritisation (RICE)
Scores are my estimates for a seller like Rakesh. Reach: share of sellers who'd use it (1–10). Impact: 1–3. Confidence: 50–100%. Effort: person-weeks.

| Feature | Reach | Impact | Confidence | Effort | RICE score | v1? |
|---|---|---|---|---|---|---|
| Paste enquiry → verdict with reason | 10 | 3 | 90% | 1 | 27.0 | ✅ |
| Seller rules (products, minimum order, states) | 10 | 3 | 90% | 1 | 27.0 | ✅ |
| Buyer chat with qualifying questions | 8 | 3 | 80% | 2 | 9.6 | ✅ |
| Ranked lead list | 9 | 2 | 90% | 1 | 16.2 | ✅ |
| Seller can overrule a verdict | 7 | 2 | 80% | 1 | 11.2 | ✅ |
| Hindi and Hinglish chat | 8 | 2 | 70% | 1 | 11.2 | ✅ |
| WhatsApp integration | 9 | 3 | 60% | 4 | 4.1 | ❌ later |
| IndiaMART lead import | 9 | 3 | 50% | 4 | 3.4 | ❌ later |
| Auto-send price list to Warm leads | 6 | 1 | 70% | 1 | 4.2 | ❌ later |

## 7. AI behaviour rules
- Polite, short, one question at a time; replies in the buyer's language (English, Hindi or Hinglish)
- Never promises prices, discounts or delivery dates
- Never asks for bank details, OTPs or documents
- Never invents facts the buyer didn't give; missing facts stay "unknown"
- When unsure, the verdict is 🟡 Warm, never 🔴 Cold

## 8. Success metrics
| Metric | Target for v1 |
|---|---|
| Verdict accuracy vs. my own judgement on a fixed test set | 80% or more |
| Fact extraction accuracy (quantity, city, state) | 90% or more |
| Real buyers wrongly marked 🔴 Cold | Close to 0 (the worst mistake) |
| Time from enquiry to verdict | Under 10 seconds |

## 9. Risks and how we handle them
| Risk | How we handle it |
|---|---|
| AI marks a real buyer as Cold, and the seller loses a sale | Default to Warm when unsure; seller can overrule; this error is tracked separately |
| Buyer gives false answers | Check for contradictions; seller still sees the full chat |
| AI makes promises to the buyer | Strict behaviour rules, tested in evaluation |
| Wrong order value because prices vary | Uses the seller's own price range and shows "estimated" |
| AI service is slow or busy | Time limits, backup model, clear error message |

## 10. What's next (after v1)
WhatsApp and IndiaMART lead import, auto price-list replies for Warm leads, learning from the seller's overrules, and a daily summary message.
