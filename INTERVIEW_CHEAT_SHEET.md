# CrowdStrike Interview - Quick Reference Cheat Sheet

## HW Assignment Review (60 min)

### Opening (5 min)
"Built a production-ready file download table with multi-select, two pagination modes, 110 tests, and accessibility built-in."

**Demo path:** Show selection → pagination toggle → 10K rows → tests

### Key Talking Points

**1. Inverted Selection** (most novel part)
- Problem: Can't load all IDs for "select all" in cursor mode
- Solution: Track mode (include/exclude) vs all IDs
- Result: O(1) operation, server resolves at download

**2. Discriminated Union**
- Type-safe props: can't pass `items` with `mode='cursor'`
- Compile-time safety > runtime errors
- Makes invalid states unrepresentable

**3. Virtualization**
- Only ~35 rows in DOM for 10K items
- 60fps smooth scrolling
- Critical for CrowdStrike's large datasets

**4. Real-Time Updates** (if asked)
- Recommend: SSE (Server-Sent Events) first
- Scale to: WebSocket if bidirectional needed
- Edge cases: selection consistency, visual feedback, batching

**5. Testing**
- 110 tests: integration (41), hooks (45), utils (10), E2E (14)
- `describe.each` ensures both modes have feature parity
- No snapshots - explicit assertions

### Tradeoffs
**Included:**
- Two pagination modes (scale thinking)
- Extensive tests (quality mindset)
- Virtualization (performance)
- TypeScript strict (type safety)

**Skipped:**
- Shift-click range selection (time)
- Generic columns (hardcoded now)
- CSV export (out of scope)

**Would Add:**
- Generic column config
- Better error handling (retry, boundaries)
- aria-live announcements
- Real-time status updates (SSE/WebSocket)

### Questions to Ask Them
1. "How is frontend architecture structured for NG SIEM today?"
2. "What's the biggest performance challenge with large security datasets?"
3. "How does frontend collaborate with backend? Embedded, weekly syncs?"
4. "What would success look like in first 6 months?"

---

## QA + Designer Interview (Collaboration Round)

**Who:** Senior QA Engineer + Senior Product Designer II
**Focus:** Culture fit, collaboration, communication style

### Your Approach
- Be conversational, not formal
- Show respect for their expertise
- Use collaborative language ("we" not "I vs them")
- Tell stories, not abstract theory
- Be humble about mistakes
- Ask them questions too

### Key Stories

**1. QA Partnership (Cypress Testing)**
"Introduced Cypress at Optum. QA skeptical from past failures. Built framework together, they wrote tests, gave feedback. Reduced regressions 40%. Key: treated them as partners who owned strategy."

**2. Design System Collaboration**
"Built design system with designers across 10 teams. Weekly reviews, token pipeline for designer control, Storybook for visibility. Best eng-design collaboration they'd had."

**3. Design Compromise (Animations)**
"Designers wanted complex animations, I had performance concerns. Built prototype showing impact, asked 'what are you trying to achieve?' Found middle ground with simpler transforms. They preferred final version."

### For QA: Key Points
- Get QA involved early (design/planning)
- Make testing easier (stable selectors, clear error states)
- Write your own tests (unit/component)
- QA owns integration/E2E and edge cases
- Fix flaky tests immediately
- Respond quickly to bug reports

### For Designer: Key Points
- Get involved in design early
- Follow mockups closely (spacing, colors, consistency)
- Ask questions when unclear
- Understand the "why" behind decisions
- Speak up when something won't work
- Balance UX goals with technical constraints
- You have functional design sense, not expert
- Respect their expertise

### Questions for Them

**For QA:**
"What's the testing process? Automated vs manual?"
"How do you test real-time features with large datasets?"
"What makes a good engineer to work with from QA perspective?"

**For Designer:**
"What's the design process? When do engineers get involved?"
"What's been most challenging to design for NG SIEM?"
"How do you balance power-user needs vs ease-of-use?"

**For Both:**
"What does a typical week look like?"
"What makes someone successful on this team?"

### Red Flags to AVOID
❌ QA "catches your bugs" (implies you don't care)
❌ Designers make "unrealistic" mockups
❌ Defensive about bugs
❌ "That's not my job"
❌ Blaming previous teammates

---

## Team Interview (45 min)

### Your Stories (Use STAR Format)

**1. Cross-Team Platform Adoption** (Influence without authority)
- Situation: Modernizing platform across 10 teams, no authority
- Task: Get alignment on standards without mandating
- Action: Started with volunteer team, showed results, created docs, held office hours
- Result: 8/10 teams adopted in 6 months through demonstration

**2. Design Collaboration** (Working with designers)
- Situation: Designers wanted complex animations, I had performance concerns
- Task: Balance design vision with technical constraints
- Action: Built prototype showing impact, collaborated on middle ground
- Result: Shipped animations that worked, created shared guidelines

**3. QA Partnership** (Testing collaboration)
- Situation: Introduced Cypress, QA was skeptical from past failures
- Task: Build trust that automation would work this time
- Action: Built framework together, QA wrote tests, gave them ownership
- Result: 40% fewer regressions, QA became automation champions

**4. Backend Unblocking** (Empathy & flexibility)
- Situation: Needed GraphQL changes, backend swamped with compliance
- Task: Unblock frontend without disrupting backend
- Action: Documented needs, mocked interim solutions, offered to pair program
- Result: Frontend stayed unblocked, relationship improved

### Key Themes to Emphasize
- ✅ Collaboration > silos
- ✅ Empathy for other roles
- ✅ Ownership (no blame)
- ✅ User focus
- ✅ Growth mindset
- ✅ Clear communication

### Red Flags to AVOID
- ❌ Blaming other teams
- ❌ Negativity about current company
- ❌ Rigidity ("only way is X")
- ❌ Dominating conversation

### Questions Based on Who's There

**Designers:** "How early do engineers get involved in design? What's been most challenging to design for NG SIEM?"

**QA:** "What's the testing strategy? How do you test real-time features with large datasets?"

**Backend:** "How do you handle real-time data streams? SSE, WebSocket?"

**Everyone:** "What makes someone successful on this team? What are you excited about next 6-12 months?"

---

## Common Behavioral Questions

**"Tell me about yourself"** (90 sec)
Full-stack engineer, 13 years. Led platform modernization across 10 teams at Optum. Reduced release cycles 40%, regressions 40%. Focus on platform thinking, developer productivity, AI-assisted development. Excited about CrowdStrike because of security mission + technical challenges at scale.

**"Why CrowdStrike?"**
Mission (cybersecurity matters) + Technical challenge (NG SIEM scale/performance) + Team (senior engineers, quality focus)

**"What are you looking for?"**
Platform-level impact across multiple teams. Want to work on systems at meaningful scale. Interested in engineering efficiency and AI-assisted workflows. CrowdStrike is fundamentally a platform company.

**"Why leaving current role?"**
Great experience, learned a lot. Looking for larger scale, where frontend architecture is central to product experience. Excited about security + real-time data products.

---

## STAR Method Template

**S**ituation: Brief context (1-2 sentences)
**T**ask: What you needed to accomplish
**A**ction: What YOU did specifically (use "I" not "we")
**R**esult: Outcome + metrics + learning

---

## Tech Stack Refresher

**Your HW Assignment:**
- React 19.2 + TypeScript 5.9 (strict mode)
- Vite 8.0 (build/dev)
- @tanstack/react-virtual (only UI dependency)
- Vitest + Testing Library (unit tests)
- Playwright (E2E)
- CSS Modules (zero runtime cost)

**Why these choices:**
- React 19: Latest stable, modern patterns
- TypeScript: Catch errors at compile time
- Vite: Fast dev experience
- Minimal deps: Shows I can build without reaching for libraries
- CSS Modules: Demonstrate actual CSS knowledge

---

## Quick Wins to Mention

✅ **Beyond requirements:** Two pagination modes, virtualization, 110 tests
✅ **Production thinking:** Type safety, accessibility, error handling
✅ **Scalability:** Handles 10K rows smoothly
✅ **Quality:** E2E tests, no any types, clear docs
✅ **CrowdStrike relevant:** Real-time updates, large datasets, security context

---

## Before Interview Checklist

- [ ] Test video/audio
- [ ] Have `npm run dev` ready in terminal
- [ ] Open PRESENTATION.md in browser
- [ ] Open DevTools (for virtualization demo)
- [ ] Have water ready
- [ ] Review this cheat sheet (10 min)

---

## Remember

**They're evaluating:**
- Technical depth ✓ (you have it)
- Communication clarity ✓ (practice stories)
- Collaboration mindset ✓ (show empathy)
- Production thinking ✓ (real-time updates, scale)
- Culture fit ✓ (be genuine, enthusiastic)

**You've got this!** 🚀

The code is excellent. The prep is done. Now just be yourself and show your thinking.
