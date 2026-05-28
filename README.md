# Le'Hagere — Home Never Leaves

---

## ⚠️ LIVING DOCUMENT PROTOCOL — READ FIRST

This file and the two files below are the **single source of truth** for this entire project across all chat sessions.

**At the END of every chat session, before closing:**
- Update `CONTEXT.md` with any new business decisions, settled policies, resolved questions, or changed plans
- Update `ARCHITECTURE.md` with any new technical decisions, stack changes, flow changes, or new integrations
- Update `README.md` project status table if milestone status changed
- Commit and push all three files to GitHub
- If it was a major milestone, create a version tag (see versioning section below)

**At the START of every new chat session:**
- Fetch `CONTEXT.md` and `ARCHITECTURE.md` from the repo and paste both into the new chat
- Tell the AI: "Continue from current task in CONTEXT.md"
- Do not rely on memory — always fetch fresh from GitHub

**If these files are not updated at the end of a session, that session's decisions are lost.**

---

> **For the Homeland.** A platform that lets Ethiopian diaspora abroad send curated grocery and essential goods packages to their families in Addis Ababa, Ethiopia. Same day delivery with layered identity verification at the door and photo proof sent back to the sender.

---

## How to Use This Repo Across Chat Sessions

This repo is both the **working project repo** and the **context carrier** between AI-assisted work sessions. Every file you build lives here. Every decision made is recorded here.

**When starting a new chat session:**
1. Fetch `CONTEXT.md` — full business decisions, package catalogue, pricing, payment architecture, gap status, open questions, current task
2. Fetch `ARCHITECTURE.md` — full technical stack, system flows, data models, API integrations
3. Drop both into the new chat as context
4. Tell the AI: "Continue from current task in CONTEXT.md"

**When ending a chat session:**
1. Update `CONTEXT.md` with any new decisions made
2. Update `ARCHITECTURE.md` if any technical decisions changed
3. Update this README if project status changed
4. Commit and push

This system keeps full continuity from first prompt to launch day regardless of how many chat sessions it takes.

---

## What This Business Is

Ethiopian diaspora living abroad cannot be physically present for their families. They cannot go to Merkato. They cannot hand groceries to their mother. Le'Hagere closes that gap.

**The problem is distance, not trust.** Never frame this as a trust or money control product. The photo proof is not proof the family didn't misuse money — it is the sender being present at that moment from 8,000 miles away.

**Positioning:** Bringing Merkato to the Diaspora

---

## Project Status

| Area | Status |
|---|---|
| Business model | Fully designed |
| Package catalogue | Complete — 7 packages + 3 builder sections |
| Unit economics | Complete |
| Payment architecture | Complete |
| Tech stack | Locked |
| All 5 pre-spec gaps | Resolved |
| Product and Tech Spec document | Not yet written |
| Operations Manual | Not started |
| Legal and Compliance | Not started |
| Go To Market | Not started |
| Investor Pitch | Not started |
| Grant Applications | Not started |
| Build phase | Not started |

**Current active task:** Begin Product and Tech Spec document. All gaps resolved. Marathon ready to start.

---

## Repo Structure

```
/
├── README.md                  ← You are here. Project overview + chat continuity guide
├── CONTEXT.md                 ← Full business context. Update every session.
├── ARCHITECTURE.md            ← Full technical architecture. Update every session.
├── docs/
│   ├── business-overview.md   ← When written
│   ├── product-tech-spec.md   ← When written
│   ├── operations-manual.md   ← When written
│   ├── legal-compliance.md    ← When written
│   ├── go-to-market.md        ← When written
│   ├── investor-pitch.md      ← When written
│   └── grant-applications.md  ← When written
├── frontend/                  ← Next.js web app (diaspora interface + admin)
├── backend/                   ← Node.js + Express API
├── android/                   ← Driver Android app
└── scripts/                   ← Utility scripts, migrations, seed data
```

---

## Key People

| Person | Role |
|---|---|
| Founder | Building everything from Jimma, Ethiopia. Student at Jimma University. |
| High school friend | Merkato shop owner. Supplier, packer, delivery operation at launch. Has a car. His staff handle packing and delivery. Paid in advance via Chapa to his Telebirr. |

---

## Quick Links

- Full business context → `CONTEXT.md`
- Full technical architecture → `ARCHITECTURE.md`
- Funding target: Tony Elumelu Foundation — opens every January, $5,000 no equity

---

## Versioning and Milestones

Git tags snapshot major milestones. A tag freezes the entire repo at that point — you can always return to it.

**Tag naming convention:**
```
v0.1-context-foundation       ← first full context snapshot (NOW)
v0.2-product-spec-complete    ← product and tech spec document done
v0.3-all-docs-complete        ← all 9 documents done, build phase begins
v0.4-backend-core             ← core backend running
v0.5-web-mvp                  ← diaspora web interface working
v0.6-android-mvp              ← driver Android app working
v1.0-launch                   ← live
```

**To create a tag:**
```bash
git tag -a v0.1-context-foundation -m "First full context snapshot. All 5 gaps resolved. Marathon ready."
git push origin v0.1-context-foundation
```

**To see all tags:**
```bash
git tag
```

**To return to a tagged snapshot:**
```bash
git checkout v0.1-context-foundation
```
