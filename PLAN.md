# Business Health Analysis Service — Business Plan

## The Core Concept

A service that does deep competitive positioning analysis for small-to-mid businesses. You assess their online presence, compare them against 3-5 direct competitors, and deliver actionable intelligence. Long-term play is full AI integration ($7k/mo), but you ladder up to that through clear, defined tiers.

---

## Tier Structure

### Tier 0 — Free Assessment ("The Lure")
**What it is:** A one-page snapshot report. Automated, generated from public data.

**Deliverables:**
- Website quality score (speed, mobile, SEO basics)
- Google Business Profile completeness score
- Social media presence gap (which platforms they're on vs. competitors)
- Competitor ranking (where they sit out of 5 local competitors)
- 3 quick wins — things they can fix today

**Cost to you:** ~$2-5 in API calls per report (scraping, analysis)
**Sell as:** No credit card, no signup friction. "Get your free Business Health Score in 24 hours."

**Conversion goal:** 15-25% upsell to Tier 1

---

### Tier 1 — Monthly Intelligence ($1,000/mo)
**What it is:** Ongoing competitive monitoring + AI-powered suggestions. The "gap" tier.

**Deliverables:**
- **Monthly Deep Report** — Full competitive audit across 5 competitors
  - Online presence analysis (websites, Google Business, social, review platforms)
  - Pricing positioning comparison (public pricing only)
  - Content strategy gap analysis
  - SEO keyword overlap with competitors
  - Review sentiment analysis (Google, Yelp, industry-specific)
- **Weekly email digest** — 3-5 key changes from competitors (new content, pricing shifts, new reviews)
- **Interactive dashboard** — Live view of their competitive standing
- **AI Suggestion Engine** — Automated recommendations (actionable, not vague):
  - "Your competitor X just launched a blog — you should too. Here's a content calendar."
  - "Your Google reviews are 6 months stale. Request reviews from these 15 customers."
  - "Competitor Y is ranking for these 8 keywords you're missing."
- **Quarterly strategy call** (30 min) — Walk through the data

**What it does NOT include:**
- No API or system integration with their stack
- No headless AI assistant embedded in their workflow
- No custom agent development
- No real-time agentic workflows

**This is the gap.** The intelligence is human-actionable but not automated into their operations. They get the insights — they still execute.

**Cost to you:** ~$50-100/mo per client in compute/API costs + ~1-2 hrs of your time per client per month for the quarterly call and oversight.

---

### Tier 2 — AI Integration ($7,000/mo)
**What it is:** A headless AI assistant embedded into their business operations.

**Deliverables (everything from Tier 1 plus):**
- **Custom AI agent(s) deployed in their workflow:**
  - Embedded in their CRM (auto-enrich leads, score prospects against competitive data)
  - Connected to their email/calendar (auto-schedule competitive actions)
  - Slack/Discord bot that answers "What's competitor X doing right now?"
- **Real-time competitive alerts** — When a competitor changes pricing, launches a product, or gets a surge of reviews, their AI agent notifies them immediately and drafts a response
- **Automated execution** — The AI doesn't just suggest. It can:
  - Draft social media posts based on competitor gaps
  - Generate SEO content briefs targeting competitor keywords
  - Auto-update their Google Business profile based on best practices
  - Send review request sequences to customers
- **Integration with their data** — Connect to their POS, CRM, analytics, support tickets
- **Monthly strategy session** (60 min) — Deep dive, planning, custom research
- **Ongoing agent maintenance** — Fine-tuning, retraining, updating knowledge base
- **Priority support** — Direct line, same-day response

**What makes this a "full" integration:**
The agent acts inside their business, not just as a report generator. It's reading their internal data, cross-referencing it with external competitive intel, and taking actions autonomously within defined guardrails.

**Cost to you:** ~$200-500/mo in API/compute + ~5-10 hrs/month per client

---

## The Gap Explained Clearly

| Dimension | Tier 1 ($1k/mo) | Tier 2 ($7k/mo) |
|---|---|---|
| **Data source** | Public only | Public + their internal data |
| **Delivery** | Reports + dashboard | Embedded agent + reports |
| **Action** | Human reads, human acts | AI reads, AI suggests, AI can act |
| **Integration** | None | CRM, email, Slack, tools |
| **Automation** | Suggestions only | Autonomous workflows |
| **Timeliness** | Weekly digests | Real-time alerts + actions |
| **Customization** | Template-based | Built for their specific stack |
| **Support** | Quarterly call | Ongoing + monthly strategy |

The $6k/mo delta is the difference between a **report** and an **employee**. Tier 1 is a research analyst who hands you a report. Tier 2 is that analyst plugged into your nervous system, doing work.

---

## Target Clients

Best fit: **Small-to-mid businesses with $1M-$20M revenue** in these verticals:

- **Local services** — HVAC, plumbing, roofing, electrical (huge competitive density, lots of Google Business/review data)
- **Medical/dental practices** — Online reputation is everything, heavy competitor landscape
- **Retail/restaurants** — Pricing, reviews, menu changes, hours
- **B2B service firms** — MSPs, marketing agencies, consultancies (easier to analyze, longer sales cycle)

These are businesses that:
- Have competitors they can name
- Care about online presence but don't have time to track it
- Can write a $1k/mo check but $7k takes a decision
- Have a clear "pain" (losing customers to competitors, bad reviews, invisible online)

---

## Business Projections

### Year 1 Conservative
- **Free reports:** 200 (leads generated through LinkedIn, local SEO, cold outreach)
- **Conversion to Tier 1:** 20 clients (10% conversion)
- **Conversion to Tier 2:** 3 clients (15% of Tier 1)
- **Annual revenue:**
  - Tier 1: 20 × $1,000 × 12 = $240,000
  - Tier 2: 3 × $7,000 × 12 = $252,000
  - **Total: $492,000**

### Year 2 (scaling)
- **Tier 1:** 60 clients
- **Tier 2:** 10 clients
- **Annual revenue: ~$1.56M**

### Gross Margin
- Cost per Tier 1 client: ~$50-100/mo → ~90% margin
- Cost per Tier 2 client: ~$200-500/mo → ~93-97% margin
- Labor scales sub-linearly (automate the report generation, use contractors for strategy calls)

---

## Go-To-Market

### Phase 1 — Build the Engine (Month 1-2)
- Build the automated reporting pipeline
- Scrape framework for websites, Google Business, social, reviews
- Template system for Tier 0 and Tier 1 reports
- Landing page with the free assessment as lead gen

### Phase 2 — Validate (Month 3-4)
- 50 free assessments → track conversion
- Manually handle first 5 Tier 1 clients to refine process
- Build case studies from real data

### Phase 3 — Scale (Month 5+)
- Automate everything in Tier 1 that isn't the strategy call
- Build the Tier 2 integration framework
- Hire a junior analyst to handle Tier 1 reporting
- Begin outbound sales for Tier 2

### Phase 4 — Productize (Month 9+)
- Can you white-label this to other agencies?
- Can you offer a "lighter" SaaS version at $200/mo that's self-serve?

---

## Technical Requirements

### Tier 0 (Free Report — Fully Automated)
- Web scraper for website analysis (Lighthouse API + custom)
- Google Business Profile scraper
- Social media presence checker
- Review aggregator (Google, Yelp, FB)
- Simple LLM call to generate the 3 quick wins
- PDF generator

### Tier 1 (Monthly Subscription)
- All of Tier 0 + scheduled re-scraping
- Competitor tracking database
- Change detection system ("competitor X changed pricing")
- LLM-powered suggestion engine (agentic analysis)
- Dashboard (simple web frontend, could use Retool / Streamlit / custom)
- Weekly digest email builder
- Report automation (detailed PDF)

### Tier 2 (Full AI Integration)
- All of Tier 1 +
- Integration framework (APIs for CRM, Slack, email, etc.)
- Headless AI agent runtime (could build on OpenClaw infrastructure)
- Real-time alerting (webhook/SSE)
- Autonomous execution engine with approval gates
- Custom knowledge base per client
- Agent fine-tuning pipeline

---

## Competitive Landscape

| Competitor | Pricing | What They Do |
|---|---|---|
| **BizHealth.ai** | Unknown (probably $200-500/mo) | Business health assessments, less competitive focus |
| **Crayon** | $2k-$20k/mo | Enterprise competitive intel, too expensive and complex for SMB |
| **Klue** | $3k-$25k/mo | Enterprise competitive enablement, overkill |
| **Visualping/Wachete** | Free-$50/mo | Basic page monitoring, no analysis |
| **Manual consultants** | $150-300/hr | Custom but no ongoing automation |

**Your advantage:** You're focused on SMBs that can't afford Crayon/Klue. Your $1k tier is a fraction of enterprise pricing but delivers ongoing, actionable intel. Your $7k tier delivers what a full-time strategist would for half the salary cost.

---

## Next Steps / What I'd Do Now

1. **Build the Tier 0 prototype** — Hand-roll a few free assessments for real local businesses to validate the value proposition.
2. **Pick 1-2 local businesses to beta test** — Offer them Tier 1 at $500/mo (discounted) in exchange for feedback and a testimonial.
3. **Automate the report pipeline** — Scraping at scale, parsing unstructured data, generating consistent reports.
4. **Landing page + free assessment form** — Simple lead gen. Ask for business name, website URL, and their top 3 competitors. Deliver the PDF to their email.
5. **Target manufacturing/tooling businesses first** — You know this space cold. Your network is already there.
