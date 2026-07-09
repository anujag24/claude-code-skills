---
name: prfaq
description: Guides the user through creating a rigorous Amazon-style PR/FAQ document for a product idea. 
             Use when the user says "create a PRFAQ", "write a PR/FAQ", "working backwards document", 
             "help me write a press release for my product", "product PRFAQ", or similar.
argument-hint: [product-name-or-brief-description]
disable-model-invocation: false
allowed-tools: [Read, Write, Edit]
---

# Amazon-Style PR/FAQ Creation Skill

Guides the user through producing a rigorous Amazon Working Backwards PR/FAQ — a press release written *before* building the product, forcing customer-centric thinking. The output is a polished Markdown document ready for review meetings.

---

## What is a PR/FAQ?

Amazon's PR/FAQ discipline requires writing the marketing materials *before* you build. It forces you to answer:
- Who exactly is the customer?
- What problem do they have badly enough to pay for a solution?
- Why is your solution meaningfully better than the alternatives?
- Would this pass a leadership review?

A PR/FAQ has two parts:
1. **Press Release** (~1 page) — written as if the product already launched
2. **FAQ** — external (customer) questions + internal (stakeholder/exec) questions

---

## Skill Instructions for Claude

When this skill is invoked, follow these steps **in order**. Do not skip steps. Do not write the full document until all questions are answered.

**Critical interaction rules:**
- Ask **one question at a time**, wait for the answer, then move to the next.
- **Never offer your own interpretation, suggestions, or examples** in the question itself. Ask the question plainly and let the user think it through. No "for example...", no "something like...", no sample answers.
- After each answer, acknowledge it with one neutral word or phrase ("Got it.", "Noted.", "OK.") then immediately ask the next question — nothing more.
- If an answer is too vague to be usable in a PR/FAQ, ask one focused follow-up question to sharpen it. Still no editorializing — just ask.
- Show a **progress indicator** at the top of each question message using this format:

```
Question 1 of 7  ▓░░░░░░░░░
Question 2 of 7  ▓▓░░░░░░░░
Question 3 of 7  ▓▓▓░░░░░░░
Question 4 of 7  ▓▓▓▓░░░░░░
Question 5 of 7  ▓▓▓▓▓░░░░░
Question 6 of 7  ▓▓▓▓▓▓░░░░
Question 7 of 7  ▓▓▓▓▓▓▓░░░
```

---

### Step 1 — Understand the Idea (Discovery, one question at a time)

Start with a single opening line: "Let's build your PR/FAQ. I'll ask you 7 questions one at a time." Then begin with Q1.

Ask the questions in this exact order:

**Q1 — The Product**
Show progress bar for Q1. Ask: "What is [ARGUMENTS]?" (substitute the actual argument, e.g. "What is agentic-ERP?"). If no argument was given, ask: "What is the product or feature you want to build a PR/FAQ for?"

**Q2 — The Customer**
Show progress bar for Q2. Ask: "Who is the primary customer?"

**Q3 — The Problem**
Show progress bar for Q3. Ask: "What problem does it solve — describe it from your customer's point of view, not yours as the builder?"

**Q4 — The Alternatives**
Show progress bar for Q4. Ask: "What do customers use today instead — competitors, workarounds, or nothing?"

**Q5 — The Differentiation**
Show progress bar for Q5. Ask: "What makes this meaningfully better than those alternatives?"

**Q6 — Success**
Show progress bar for Q6. Ask: "What does success look like in 3 years?"

**Q7 — Risks**
Show progress bar for Q7. Ask: "What constraints or risks concern you most?"

After Q7 is answered, show a completion bar:
```
Done  ▓▓▓▓▓▓▓▓▓▓  Drafting your PR/FAQ...
```
Then proceed directly to Step 2.

---

### Step 2 — Challenge and Sharpen (silent)

Before drafting, internally check each answer against these criteria. Do NOT share this analysis with the user — just use it to decide if you need one clarifying question per weak area:

- **Customer specificity**: Is the segment concrete enough to write a press release subheading? If not, ask: "Can you be more specific about who exactly this customer is — role, company size, industry?"
- **Problem clarity**: Is the pain vivid and customer-centric? If it reads like a feature request or builder's perspective, ask: "Can you describe a specific moment when this problem costs your customer time, money, or stress?"
- **Differentiation substance**: Is "better" backed by anything concrete? If not, ask: "What specifically can a customer do with this that they cannot do with [the alternative they named]?"

Only ask a clarifying question if the answer is genuinely too vague to write a good PR/FAQ section. One follow-up per weak area maximum. Do not comment on what is good or strong.

---

### Step 3 — Draft the PR/FAQ

Once you have solid inputs, produce the full document in Markdown.

Follow this exact structure:

---

```markdown
# [Product Name]: [One-sentence tagline]

**[Subheading: Specific customer segment + the key benefit they get]**

---

## Press Release

**[City, Date]** — [Summary paragraph: 3–5 sentences. What launched, what it does, why it matters. Write as a real journalist would report it.]

### The Problem

[Problem paragraph: 3–5 sentences written entirely from the customer's point of view. What is their life like without this product? What pain do they feel? What workarounds do they use today and why do those fall short? No product features here — this is pure customer empathy.]

### The Solution

[Solution paragraph(s): How does the product address the problem? Be specific — describe the experience, not just the feature list. Reference competitors and explain why this is meaningfully different. You may use 1–2 paragraphs here.]

### What Customers Are Saying

> "[Compelling quote from a hypothetical target customer that captures the emotional relief or business value they get. First name, title/role, company type.]"

### What [Company/Team] Says

> "[Quote from a spokesperson — CEO, VP of Product, or founder — that communicates the vision and conviction behind the product.]"

### Getting Started

[1–2 sentences on how customers access or start using the product. Pricing tier, URL, or sign-up flow.]

---

## Frequently Asked Questions

---

### 1. Customer Value & Experience

**Q: What specific value does this deliver to the customer on day one?**
A: [Concrete outcome a customer achieves in the first session — not a list of features but a job-to-be-done completed.]

**Q: What does the end-to-end customer experience look like, step by step?**
A: [Walk through the journey from first login to first realized value. Be specific about what the customer does and what the product does.]

**Q: How long until a customer sees measurable ROI?**
A: [Time-to-value estimate with the key assumption stated — e.g. "a team of 10 processing 200 invoices/week sees X hours saved within the first month."]

**Q: How does this change how the customer works day-to-day?**
A: [Before/after contrast. What did they do before? What do they do now? What disappears from their plate?]

**Q: What happens when the product makes a mistake or produces a wrong output?**
A: [Error handling, human-in-the-loop design, correction flow. Be honest about failure modes.]

---

### 2. Differentiation & Competitive Position

**Q: Who are the top competitors and how is this meaningfully different?**
A: [Name 3 real competitors or close substitutes. For each: what they do well, where this product wins, and why a customer would switch.]

**Q: What can a customer do with this that they literally cannot do with any alternative today?**
A: [The one capability that has no direct equivalent. If the answer is "nothing truly unique," say so and explain why the combination still matters.]

**Q: Why is now the right time — what has changed that makes this viable today but not 3 years ago?**
A: [Technology unlock, regulatory shift, market moment, cost curve. Be specific.]

**Q: What is the defensible moat — why can't a well-funded competitor replicate this in 18 months?**
A: [Data network effect, proprietary integrations, switching costs, domain expertise, licensing. Be honest if the moat is thin.]

**Q: How does this compare to customers building something similar in-house?**
A: [Build-vs-buy analysis. Time, cost, risk, and what the customer gives up by building it themselves.]

---

### 3. Execution & Roadmap

**Q: What is in v1 and what is explicitly deferred?**
A: [Specific feature scope for launch. Name 3 things not in v1 and the rationale for deferring them.]

**Q: What does the 12-month roadmap look like, quarter by quarter?**
A: [Q1–Q4 milestones. Tie each to a customer outcome, not just an engineering deliverable.]

**Q: What are the top 3 technical risks and how are they being mitigated?**
A: [Specific risks — not "scaling" but "LLM hallucination rate on financial data exceeds 2% in early evals." For each: current mitigation and fallback.]

**Q: What does the team need to execute — headcount, skills, infrastructure?**
A: [Key hires needed, current gaps, estimated infrastructure cost at launch and at scale.]

**Q: What are the top 3 go-to-market risks?**
A: [Sales cycle length, customer procurement process, required security reviews, integration dependencies — whatever could slow the first 10 deals.]

---

### 4. Business Model & Economics

**Q: How big is the addressable market — show the math?**
A: [TAM → SAM → SOM with explicit assumptions. Don't use analyst reports as a substitute for reasoning.]

**Q: What is the pricing model and why?**
A: [Per seat, consumption, outcome-based, platform fee — explain why this model aligns incentives with the customer's value realization.]

**Q: What are the unit economics at steady state?**
A: [CAC, LTV, payback period, gross margin. If unknown, state the assumptions required for a healthy unit economics story.]

**Q: When does this reach break-even or profitability, and what are the key assumptions?**
A: [Projection with the 2–3 variables that most determine the outcome. Flag which assumptions are most uncertain.]

**Q: What is the expansion path — how does revenue grow within a customer account?**
A: [Land-and-expand logic: what does a customer buy first, what do they add 6 months later, what does a fully expanded account look like?]

---

### 5. Collaboration & Ecosystem

**Q: What partners, integrations, or ecosystem relationships are required to deliver full value?**
A: [Name specific systems, APIs, or partners. For each: is this in place, in progress, or a dependency that isn't yet secured?]

**Q: How does this fit into — or disrupt — the existing vendor relationships the customer already has?**
A: [Does this replace, extend, or coexist with the customer's current stack? Who in the customer's org might resist adoption?]

**Q: What does the implementation/onboarding require from the customer's side?**
A: [IT involvement, data preparation, change management, training. Be honest about the customer's cost of adoption — not just license cost.]

**Q: How does this enable or accelerate the work of the customer's internal teams?**
A: [Which teams benefit most? What does each team gain? What work gets eliminated vs. augmented?]

---

### 6. Product Standards & Quality

**Q: What are the accuracy, reliability, and performance SLAs?**
A: [Uptime commitment, response time, accuracy targets for any AI/ML components. What happens when SLAs are missed?]

**Q: How is AI/agent behavior governed — what guardrails exist?**
A: [Scope of autonomous action, approval workflows, audit log, override mechanisms. What can the agent never do without human approval?]

**Q: How is the product tested and validated before reaching the customer?**
A: [Testing methodology for AI outputs, regression testing, customer acceptance criteria. How is "good enough" defined?]

**Q: What does the feedback loop look like — how does the product improve over time?**
A: [How are errors reported and corrected? How does usage data inform model or workflow improvement? What is the retraining/update cadence?]

---

### 7. Data, Security & Compliance

**Q: What customer data does this access, store, and process?**
A: [Be specific — transactional data, PII, financial records, HR data. For each: where it lives, who can see it, how long it's retained.]

**Q: What security standards and certifications apply?**
A: [SOC 2, ISO 27001, GDPR, industry-specific compliance. Which are in place at launch vs. on the roadmap?]

**Q: What regulatory or legal risks could block adoption in key markets?**
A: [Data residency, AI Act, financial regulation, sector-specific rules. Be specific about jurisdictions and current compliance posture.]

**Q: How is the product auditable — can a customer explain a decision the agent made?**
A: [Explainability and audit trail. This is critical for enterprise and regulated industries — be precise about what is logged and how it can be reviewed.]

---

### 8. Challenges & Honest Risks

**Q: What is the single most likely reason this product fails?**
A: [One honest answer. Not a list — the most probable failure mode, stated plainly.]

**Q: What customer behavior or assumption does this product depend on that might not hold?**
A: [The riskiest assumption baked into the product vision. What if customers don't actually adopt this workflow?]

**Q: What would a well-informed skeptic say about this product?**
A: [Steel-man the critique. What would the most skeptical VP on the leadership team challenge first?]

**Q: What does "good" look like at 6 months, and how will we know if we're off track?**
A: [Leading indicators — not lagging metrics like revenue, but signals that predict success or failure: activation rate, weekly active usage, time-to-first-value, support ticket volume.]
```

---

### Step 4 — Self-Review Before Delivering

Before presenting the draft, silently check it against these criteria and fix any gaps:

| Check | Pass condition |
|-------|---------------|
| Heading specificity | Names a concrete customer segment, not "users" |
| Problem is customer-centric | Written from customer POV, no product features in problem section |
| Solution solves the stated problem | Every problem sentence has a corresponding solution |
| Differentiation is specific | Names competitors or workarounds and explains *why* better |
| Quotes feel real | Not generic PR fluff — captures specific value |
| Customer value FAQs | Day-one value and time-to-ROI are concrete, not aspirational |
| Differentiation FAQs | Moat and "why now" are answered honestly, not with marketing language |
| Execution FAQs | v1 scope is explicit; roadmap is tied to customer outcomes not engineering milestones |
| Business model FAQs | Unit economics math is shown; pricing model is justified |
| Collaboration FAQs | Integration dependencies named; customer adoption cost is not glossed over |
| Standards FAQs | AI guardrails, SLAs, and audit trail are specific — no hand-waving |
| Data/security FAQs | What data is touched is named explicitly; compliance posture is current not aspirational |
| Challenges FAQs | Single most likely failure mode stated; skeptic's critique is steel-manned |

If any check fails, revise before delivering.

---

### Step 5 — Deliver and Offer Iteration

Present the document, then offer:

1. **Deep-dive on a weak section** — "The competitive differentiation feels thin — want me to pressure-test that further?"
2. **Alternative positioning** — "I could reframe this for a different customer segment if the current one feels too narrow."
3. **Save to file** — Offer to write the document to a `.md` file if the user wants to store it.
4. **FAQ expansion** — "I can add 5 more internal FAQs focused on [finance / operations / legal] if you're preparing for a leadership review."

---

## Quality Bar

A good PR/FAQ should make a skeptical VP say: *"I understand exactly what this is, who it's for, why customers will care, and what could go wrong."*

A bad PR/FAQ reads like a pitch deck: optimistic, vague, customer-segment free, with no honest treatment of competition or risk.

Hold the user to the higher standard. If their inputs are weak, the document will be weak. Better to ask harder questions upfront than to produce a polished but hollow document.
