# PM Intern Assessment — Conversation Notes

## Context: The Assessment

**Objective:** To assess the ability to learn and implement new tasks, understand a competitive product, and design/implement an effective first MVP.

**Overview:** The company is planning to launch a new AI-powered product similar to Read AI, which makes meetings, emails, and messages more efficient with AI-generated summaries, transcripts, playback, and highlights. The intern will research the competitive product, create compelling content, and design a landing page in Webflow.

**Tasks:**

Product Research:
- Research Read AI thoroughly to understand its features, benefits, and user experience.
- Identify the key features and unique selling points (USPs) of Read AI.
- Analyze customer reviews and feedback to identify strengths and areas for improvement.

Content Creation:
- Create content that clearly communicates the features and benefits of the new product.
- Write an engaging product description, a key features list, user benefits, and use case scenarios.
- Develop a compelling call-to-action (CTA) that encourages visitors to sign up or learn more.

Landing Page Design:
- Learn the basics of Webflow and how to use it for creating responsive web pages.
- Design a visually appealing and user-friendly landing page that reflects the competitive product's strengths and unique features.
- Ensure the landing page includes sections such as a hero header, product features, customer testimonials, pricing plans, and a contact form.

Implementation:
- Use Webflow to build the landing page based on the design and content created.

Presentation:
- Prepare a brief report summarizing the research findings, design decisions, and content strategy.
- Present the completed landing page to the team members, explaining the rationale behind the design and content choices.

**Deliverables:**
- Research Summary: Detailed analysis of Read AI's features, benefits
- Webflow Landing Page: A fully functional, responsive landing page created in Webflow.
- Resume

---

## Handwritten Research Notes (from user's diary, Aug 19–24, 2008-dated pages)

### Aug 19–20 — Product Research: Features

Product Research.

Features:
It joins a meeting as a participant and records the meeting and at the end prepares a detailed report. (Nice feature, like Scribd)

Report contains,
- Summary
- Action items
- Key discussion points
- Notes - we can add manually

(Sentiment / Engagement / Meeting scores — noted alongside)

There's a Transcript option which has detailed transcription of the entire meeting — who spoke when, all that stuff.
- It has milestones too, like where engagement reduces, like after what discussion or point
- Where sentiment is strong, positive or what
- There's settings.

All reports are at a place. Calendars, other integrations information separately.

There's Ask AI. Which felt slow (kind of)

Notes: Multi language options → so cool!!

### Aug 21–22

Joining a meeting recording and generating report is the main interesting and beneficial thing/feature. Key thing that drives this application.

With scheduling, it auto-joins the meetings, and then does its work.

Cool integrations, Slack messages after meeting. Notion to save the data. Hubspot/Salesforce for CRM.

One thing that is not satisfying is the UI.

### Aug 23–24 — Customer Reviews

Customer reviews
- Too many mails, several steps to unenroll / remove Google Workspace
- Deleted account, still appears on the meetings!! Messaged support team → no reply
- Spam again, same complaint — appearing in every meeting.
- Same as above → appearing in every meeting

Mechanics → we allow it to the meeting like a person.
- It sends a message in the chat to opt out and all.
- After meeting ends, it gets processed in the reports section, we can view it.
- But I had to reload to see it after it is processed. But email came.
- Unnecessary engagement stamps even though conversation going on with no gaps
- Transcription could be better for low voices.

---

## Claude's Summary of the Research (first pass)

I can read it pretty well — nice detailed notes! Here's what I'm pulling out of your three days of research:

**Aug 19–20 — Features:**
- Joins meetings as a participant, records, and generates a detailed report afterward
- Report includes: Summary, Action items, Key discussion points, Notes (manual add)
- Sentiment, Engagement, and Meeting scores tracked
- Full transcript with speaker attribution ("who spoke when")
- Milestones flagging where engagement dropped or sentiment shifted
- Settings, calendar integrations, multi-language support (flagged as a standout — "so cool!!")
- "Ask AI" feature exists but felt slow

**Aug 21–22 — What stands out:**
- The core value prop: auto-join meeting → auto-record → auto-generate report is the *main hook*, the thing that "drives this application"
- Auto-joins via scheduling, no manual triggering needed
- Integrations are a differentiator: Slack (post-meeting summary), Notion (save data), HubSpot/Salesforce (CRM sync)
- Weak point: the UI isn't satisfying

**Aug 23–24 — Customer complaints (pain points):**
- Too many emails; unenrolling/removing from Google Workspace takes several steps
- Bug: deleted account still shows up in meetings, and support didn't respond
- Recurring complaint: spam-like behavior, bot appearing uninvited in every meeting
- Bot joins "like a person" and sends a chat message announcing itself / opt-out option
- Report only viewable after processing, requires a page reload even though a completion email arrives
- "Unnecessary" engagement stamps logged even during continuous conversation with no gaps
- Transcription accuracy drops for low/quiet voices

This is genuinely solid groundwork — real features, a clear USP (auto-join + auto-report as the "aha" moment), and authentic pain points from reviews (gold for a landing page, since weaknesses can be flipped into product promises: "no more unwanted bot invites," "instant reports, no reload," etc.).

Flagged before moving to content/Webflow:
- **Pricing** — no notes yet on Read AI's pricing tiers, but the assessment wants a pricing section on the landing page.
- **Direct quotes/sources** — where did the customer reviews come from (G2, Trustpilot, Reddit)? Good to cite in the research summary for credibility.
- **Positioning gap** — the "what" of Read AI is covered, but not yet a clear "so what" for the new product. What's the one-line differentiator versus Read AI?

---

## Gaps to Explore Further (as a PM, not just a researcher)

1. **Target user/segment** — deep feature research exists, but not *who* uses it and why. Sales teams? Exec assistants? Remote-first companies? Students? Different segments value different features (sales cares about CRM sync, ops cares about action items). This changes landing page messaging significantly.

2. **Trust/privacy angle** — the "bot joins like a person" complaint was noted. For a meeting-recording product, privacy and consent are a real trust barrier for buyers, especially enterprise ones. Worth checking if Read AI addresses this anywhere (compliance certifications, recording consent flows, data retention policy) — could be a differentiator.

3. **Pricing/business model** — not yet researched. Even a rough sense (free tier vs paid, per-seat vs per-org) matters since the assessment wants a pricing section.

4. **Competitive landscape beyond Read AI** — Otter.ai, Fireflies, Fathom, Gong exist in this space. Doesn't need deep research, but knowing where Read AI sits among them sharpens the USP story instead of describing Read AI in a vacuum.

5. **Quantifiable outcomes** — benefits notes so far are feature-based ("summary," "transcript"). For benefit-writing, better to think in terms of outcomes: time saved per week, fewer missed action items, faster onboarding for new hires who missed the meeting. That's what actually sells on a landing page.

The rest of the research was called genuinely strong.

---

## Landing Page Requirements (from the brief)

**Tooling requirement:**
- Build it in **Webflow** — explicitly want basics learned and used (not just any page builder), since responsiveness is graded too.

**Required sections:**
1. **Hero header** — first thing visitors see, needs to hook fast
2. **Product features** — this is where the research pays off directly
3. **Customer testimonials** — interesting since it's a *new product*, not Read AI. Likely need to write these as illustrative/aspirational (clearly framed as such) since there are no real users yet
4. **Pricing plans** — ties back to the pricing gap; need to decide pricing tiers for the new product, possibly informed by what's learned about Read AI's model
5. **Contact form** — functional signup/lead capture

**Quality bar:**
- "Visually appealing and user-friendly"
- Should "reflect the competitive product's strengths and unique features" — meaning not a generic SaaS template, should clearly speak to the meeting-AI space
- Must be **fully functional and responsive**

**What ties it together:**
The brief wants the design to visibly connect back to the research and content — a grader should be able to look at the landing page and see understanding of Read AI's USPs translated into the new product's story, not just a copied layout.

---

## Headline / Positioning Discussion

**User's draft:** "Turn ur unstructured meetings into proper report"

**Claude's feedback:**

What's working:
- "Unstructured meetings" is a real pain point, not generic fluff
- "Report" ties directly to the research (literally the feature flagged as the main hook)

What to push on:
- "Turn ur" — drop the texting shorthand for the actual headline; landing pages read as "your," not "ur," even if the tone is casual elsewhere
- "Proper report" is a little flat — "proper" is doing weak work there
- Missing the *speed/effort* angle — notes said auto-join + auto-report is the whole hook. The headline should hint at "automatically," "without lifting a finger," or similar

Directions considered:
1. **Outcome-first:** "Every meeting, automatically turned into a report you'll actually read"
2. **Pain-first:** "Stop taking notes. Start getting reports."
3. **Speed-first:** "Meetings in. Reports out. Automatically."
4. **Direct/simple:** "Your meetings, summarized. Automatically."

Recommendation: lean toward something short and punchy (#2 or #3) for a hero headline — long headlines lose people in the first 3 seconds; put the fuller explanation in a subheadline underneath.

Example combo:
- **Headline:** "Stop taking notes. Start getting reports."
- **Subheadline:** "AI joins your meetings, listens, and hands you a clean summary — action items, key points, and transcript included."

---

## Landing Page Structure (agreed skeleton)

Confirmed: just a single landing page (single scrolling page with the sections from the brief) — not multiple pages/app screens.

**1. Hero Section**
- Headline + subheadline (current leading option: "Stop taking notes. Start getting reports.")
- A primary CTA button (e.g., "Try it free" / "Get started")
- Possibly a visual — screenshot mockup or short product illustration

**2. Features Section**
- Pull straight from the Aug 19–20 notes: auto-join meetings, auto-record, detailed report (summary, action items, key discussion points), transcript with speaker labels, sentiment/engagement tracking, integrations (Slack, Notion, CRM)
- Usually shown as 3-6 feature cards/icons, not a wall of text

**3. "How it works" (optional but common)**
- Not explicitly required, but a 3-step visual (Schedule → Bot joins & records → Get your report) reinforces the core USP fast. Worth adding since it's cheap to build and sells the strongest differentiator.

**4. Testimonials**
- 2-3 short quotes, illustrative since it's a new product
- Should reflect benefits, not features (e.g., "I stopped missing action items" not "it has a transcript")

**5. Pricing**
- 2-3 tiers (Free/Starter, Pro, Enterprise is the standard SaaS pattern)
- To be shaped once there's a rough sense of Read AI's pricing model

**6. Contact / Sign-up form**
- Name, email, maybe company — keep it short, forms with fewer fields convert better

**7. Footer** (not explicitly asked but expected for "fully functional" — logo, nav links, social, copyright)

Naming for the new product (can't reuse "Read AI") — shelved for now, to be decided once positioning is clearer.

---

## Pricing Discussion

**User's situation:** Read AI currently shows a free trial, not visible pricing yet.

**Claude's guidance:**

First, try to actually find Read AI's pricing — pricing pages are usually public even if mid-trial:
- Their website footer/nav (often a separate `/pricing` page)
- Logged out / incognito view of their site
- Search "Read AI pricing" — review sites like G2 often list tier names and rough prices even if the vendor is cagey about exact numbers

**On comparing with competitors:**

For the **research summary** (internal doc) — yes, briefly. A short competitive pricing table (Read AI vs Otter vs Fireflies, roughly) shows understanding of the market, not just one product. Doesn't need to be exhaustive, just directional (e.g., "$X-Y/user/month range, free tier common in this space").

For the **landing page pricing section** — no, don't compare directly. Landing pages almost never say "we're cheaper than X" (feels defensive/negative). Instead:
- Set own tiers based on what's *typical* in this space (informed by research)
- Let the value speak for itself — if the free tier is generous or the Pro tier includes something Read AI charges extra for, that's implied by the feature list, not stated as "unlike Read AI..."

**Suggested tiers**, based on common patterns in this exact space (Read AI, Otter, Fireflies all roughly follow this):
- **Free** — limited meetings/month, core transcript + summary
- **Pro** (~$15-20/user/month is the common range) — unlimited meetings, integrations, sentiment/engagement analytics
- **Enterprise/Team** — custom pricing, admin controls, CRM sync, priority support

Exact numbers don't need to be "right" — this is a mock landing page for an assessment, not a real pricing strategy. What matters is that the tiers look *plausible* and map logically to the feature list (i.e., don't put "sentiment analysis" behind Free if it's been called a premium differentiator elsewhere).

**Next step proposed:** search for Read AI's actual pricing to have a real anchor point (user said they'd get back with more research first).

---

## Status / Next Steps (as of this point in conversation)

- User is going to complete more analysis (segments, pricing research, privacy angle, outcomes) tonight
- Once that's ready, Claude will help turn it into a polished research summary document per the assessment's ask
- After that: move into drafting actual section-by-section landing page copy, then Webflow build
- Naming for the new product still to be decided
