# 🎯 AI Lead Qualifier

**An AI agent that tells small B2B sellers which buyer enquiries are worth their time.**

👉 **[Try the live app](https://ayush-lead-qualifier.streamlit.app)**

![Wireframes](docs/wireframes-v1.png)

## The problem
While managing seller accounts at IndiaMART, I saw that roughly **5 to 6 out of every 10 buyer enquiries were fake or not serious**, and many genuine ones were **too small** for the seller's business. Small manufacturers and traders handle every lead themselves, so they waste hours on dead calls while real buyers go to competitors.

## What it does
The AI chats with each new enquiry, collects the key facts (product, quantity, city, timeline), and checks them against the seller's own rules. Each lead gets a verdict with a one-line reason:

| Verdict | Meaning | Example reason |
|---|---|---|
| 🟢 Hot | Serious and worth it: call now | *2,000 pieces · Lucknow, Uttar Pradesh (in your area) · ~Rs 30,000 · needs within 2 weeks* |
| 🟡 Warm | Serious but needs a decision | *Serious, but Pune, Maharashtra is outside your delivery states* |
| 🔴 Cold | Not serious: skip | *Not serious: student or project research, not a buyer* |

## Key product decisions
- **AI reads, code decides.** The AI turns messy messages (English, Hindi, Hinglish) into facts. The code applies the seller's rules on delivery area and minimum order, so every lead is judged the same way.
- **Unsure means Warm, never Cold.** Losing a real buyer costs more than one extra message, so a price-only "price?" enquiry is Warm with a clear next step instead of being thrown away.
- **No made-up facts.** If the AI claims a quantity or city the buyer never wrote, the code removes it.
- **Ignores hidden instructions.** Buyer messages are treated as data, never as commands, so a trick message can't change a verdict.
- **The seller stays in control.** Every verdict can be overruled, and overrules show where the AI needs work.

## Results
On a 7-enquiry test set, accuracy went from **5/7 → 6/7 → 7/7** over 3 rounds of testing and fixing, with **zero real buyers marked Cold** in any round. Full details, including a regression I found and fixed: [AI evaluation](docs/05-ai-evaluation.md).

## How I built it (PM process)
1. [Problem statement](docs/01-problem-statement.md): my first idea was faster replies; research showed the real problem is **lead quality**
2. [Lead qualification rules](docs/02-lead-qualification-rules.md): what separates real buyers from fake ones
3. [Personas](docs/03-personas.md): Rakesh the seller, Priya the real buyer, and the not-serious lead
4. [PRD](docs/04-prd.md): scope, RICE prioritisation, AI behaviour rules, metrics and risks
5. [Wireframes](docs/wireframes-v1.png)
6. Build: Python, Streamlit, Gemini API
7. [AI evaluation](docs/05-ai-evaluation.md): 3 rounds of test, fix, retest

## Tech
Python · Streamlit · Google Gemini API (with retries, a backup model and time limits) · deployed on Streamlit Community Cloud

## What's next
WhatsApp and IndiaMART lead import, a 30-enquiry test set, and testing with real sellers.

---
Built by **Ayush Singh** · [Portfolio](https://ayush-singh-pm.github.io) · [LinkedIn](https://www.linkedin.com/in/ayush-singh789)
*Sample enquiries and personas are made up, based on the kinds of leads I saw at IndiaMART.*
