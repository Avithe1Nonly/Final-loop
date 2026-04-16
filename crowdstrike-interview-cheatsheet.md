# CrowdStrike Interview Cheat Sheet

**Quick reference for both HW Review and Team Interview**

---

## 📋 HW Assignment - Key Talking Points

### What I Built (15 seconds)
> "Reusable file download table with multi-select, dual pagination modes (client/cursor), virtualization for 10K rows, 110 tests, full accessibility support."

### Most Interesting Technical Decision: Inverted Selection
**Problem:** Cursor pagination = only current page in memory. Can't "select all 5,000 items."  
**Solution:** Track `mode` (include/exclude) + small exception set.  
**Result:** "Select all" is O(1) mode flip, not O(n) iteration.

```typescript
// Exclude mode with empty set = everything selected!
{ mode: 'exclude', ids: Set() } → 5,000 items selected
```

### Architecture Pattern: Discriminated Union
```typescript
<FileDownloadTable mode="client" items={files} />    ✅
<FileDownloadTable mode="cursor" fetchPage={fn} />   ✅
<FileDownloadTable mode="cursor" items={files} />    ❌ Compile error
```

### Performance Optimizations
- **Virtualization:** 10K rows → only 35 in DOM
- **React.memo:** TableRow prevents unnecessary re-renders
- **useMemo:** Expensive filter/sort operations cached
- **Debouncing:** 300ms filter delay prevents API thrashing

### Testing Strategy (110 tests)
- 41 integration (via `describe.each` for both modes)
- 45 hook tests (isolated with `renderHook`)
- 10 utility tests (pure functions)
- E2E with Playwright (full user flows)

---

## 💬 Standard Interview Answers

### "Tell me about yourself" (90 seconds)
> "I'm a full-stack engineer with 13 years experience building scalable web platforms. Currently at Optum, I lead modernization of an enterprise rewards platform serving 10+ teams. I architected a cloud-native solution using Next.js, GraphQL, and AWS, standardized CI/CD and testing, and introduced AI-assisted development practices with Claude Code. What excites me most is building platform foundations that multiple teams can build on—creating systems that scale technically and organizationally. That's why I'm interested in CrowdStrike—building security products that operate at massive scale is exactly the challenge I enjoy."

### "What are you looking for?" (60 seconds)
> "Opportunity to work on systems at meaningful scale with impact across multiple teams. I've really enjoyed moving beyond individual features into platform-oriented work—defining architecture, improving developer productivity, building shared systems. I'm particularly interested in environments where engineers think about long-term system design and where I can continue exploring AI-assisted engineering workflows responsibly. CrowdStrike is interesting because building the NG SIEM requires solving complex frontend challenges at scale with large security datasets."

### "Why CrowdStrike?" (45 seconds)
> "CrowdStrike operates at the intersection of security, large-scale data, and real-time analytics. Building frontend systems that let users explore complex security data efficiently is a challenging engineering problem. The NG SIEM specifically requires extremely performant interfaces, good data visualization, and strong architecture to handle large datasets—areas where I've spent significant time. The opportunity to contribute to a product that helps organizations detect and respond to threats while solving interesting frontend problems is very appealing."

### "Why leaving current role?" (30 seconds)
> "I've had a great experience at Optum working on large enterprise systems. I'm looking for an opportunity where I can work on products that operate at even larger scale and where frontend architecture plays a central role in the product experience. I'm particularly excited about companies building complex platforms or real-time data products."

---

## 🗣️ Team Interview - By Role

### QA Engineers
**Q: How do you work with QA?**
> "Shift-left testing—involve QA early in planning, collaborate on test scenarios, write unit tests during development, make code testable by design. See QA as partners in quality, not gatekeepers."

**Q: How do you handle bugs in your code?**
> "Understand root cause, not just symptom. Add tests to prevent regression. Check for similar bugs elsewhere. Document learnings for the team."

### Designers
**Q: How do you handle design implementation?**
> "Implement as specified, but raise concerns early if I see accessibility or performance issues. Partner to find solutions that meet both design intent and technical constraints. Example: [Rewards Platform animation story]"

**Q: What if you disagree with a design?**
> "Start by understanding the 'why'—what user problem are we solving? If I still have concerns, raise them with data or examples. If it's purely preference, I defer to design. If it's a technical constraint, we collaborate on alternatives."

### Engineers
**Q: How do you approach code reviews?**
> "Focus on architecture, maintainability, potential bugs, and learning. Ask questions rather than make demands. Appreciate thorough reviews as learning opportunities."

**Q: How do you handle technical disagreements?**
> "Focus discussion on tradeoffs, not opinions. Evaluate based on performance, maintainability, developer experience, scalability. Run experiments if needed. Comfortable with 'disagree and commit.'"

### Product/PM
**Q: How do you handle changing requirements?**
> "Design for flexibility when I sense requirements might evolve. When they change, assess impact honestly and propose options with tradeoffs. See requirements evolution as normal."

**Q: How do you balance tech debt vs features?**
> "Incremental improvement—fix things as we touch them. Quantify tech debt impact to help prioritization. Advocate for dedicated time when needed, but recognize features often win."

---

## 🎯 Your 5 Key Stories

### 1. Rewards Platform Modernization (Main Story)
**Context:** 10+ teams, inconsistent architectures, slow releases  
**Action:** Defined roadmap, architected cloud-native platform, standardized CI/CD, introduced AI practices  
**Impact:** 40% faster releases, 40% fewer regressions, independent deployments  
**Theme:** Platform thinking, cross-team influence, measurable impact

### 2. Cross-Team Alignment (Leadership)
**Challenge:** 10 teams, different ways of working, no formal authority  
**Action:** RFCs, open design reviews, proof-of-concepts, migration playbooks, office hours  
**Result:** All teams aligned on shared architecture, felt ownership  
**Theme:** Influence without authority

### 3. Designer Collaboration (Performance vs Polish)
**Challenge:** Rich animations causing performance issues  
**Action:** Understood intent, tested alternatives, created performance budget  
**Result:** Beautiful AND performant design system  
**Theme:** Empathy, technical communication

### 4. QA Partnership (Shift-Left Testing)
**Challenge:** Regressions found too late  
**Action:** Involved QA in planning, improved test infrastructure, added unit coverage  
**Result:** 40% fewer regressions, better partnership  
**Theme:** Process improvement, collaboration

### 5. AI Adoption (Responsible Innovation)
**Challenge:** Team skepticism about AI tools  
**Action:** Created guidelines, addressed security concerns, measured impact, focused on defined tasks  
**Result:** 30% efficiency gain, responsible adoption with governance  
**Theme:** Change management, forward-thinking

---

## 🔗 Tying HW to SIEM

**Connect your assignment to their product:**

| Your Feature | SIEM Context |
|--------------|--------------|
| Virtualization | Thousands of security events need responsive UI |
| Cursor pagination | Real-time event streams constantly growing |
| Inverted selection | Bulk actions on thousands of events (mark reviewed, escalate) |
| Debounced filter | Search queries against massive datasets are expensive |
| Accessibility | SOC operates 24/7 with diverse operators—critical for effectiveness |

---

## ❓ Questions to Ask (Pick 3-4)

### Technical
- "What are the biggest technical challenges for NG SIEM frontend?"
- "How does the backend handle pagination for real-time security events?"
- "What's the typical data volume you're working with?"

### Team
- "How does the team handle code reviews and technical decisions?"
- "What does the frontend architecture look like today?"
- "How do you balance feature work with technical improvements?"

### Process
- "How early in development does QA get involved?"
- "How does design-to-development handoff work?"
- "What's the test strategy—unit vs E2E balance?"

### Product
- "What would success look like in the first 6 months?"
- "What do you enjoy most about working on this team?"
- "What's the most challenging UI problem in security analytics?"

---

## ✅ DO / ❌ DON'T

### ✅ DO:
- Think out loud (show your reasoning)
- Ask clarifying questions
- Acknowledge trade-offs honestly
- Admit what you don't know
- Connect to SIEM use cases
- Show enthusiasm for technical work
- Receive feedback gracefully

### ❌ DON'T:
- Make excuses for shortcuts
- Claim it's production-ready (it's a solid foundation)
- Get defensive about feedback
- Handwave complexity
- Rush through explanations
- Blame time constraints excessively

---

## 🎬 HW Demo Flow (2 minutes)

1. **Opening** (15s): "Reusable file download table, all requirements + optimizations"
2. **Core features** (20s): Selection, disabled states, download alert
3. **Select-all states** (20s): None/indeterminate/all
4. **Pagination modes** (30s): Client vs cursor, discriminated union
5. **Performance** (25s): 10K rows, DevTools showing ~35 DOM nodes
6. **Sorting/filtering** (20s): Click headers, type filter
7. **Tests** (10s): 110 passing, E2E suite
8. **Closing** (10s): "Happy to dive into any area"

---

## 🧠 Most Important Concepts

### Inverted Selection (Your Best Technical Story)
"Track mode (include/exclude) + exception IDs instead of all IDs. 'Select all' = flip to exclude mode with empty set = O(1)."

### Discriminated Union (Type Safety Win)
"Mode prop narrows entire props object at compile time. Wrong prop combinations = compile error, not runtime error."

### Virtualization (Performance Win)
"Only render visible rows. 10K rows = 35 in DOM. Constant memory, smooth scrolling."

---

## 💪 Your Competitive Advantages

1. **Platform Engineering Experience** - Built systems multiple teams depend on
2. **Cross-Team Leadership** - Influenced 10+ teams without authority
3. **AI Expertise** - Ahead of curve on AI-assisted development
4. **Full-Stack Depth** - Understand entire system, not just frontend
5. **Measurable Impact** - Concrete metrics (40% improvements)
6. **Quality Mindset** - 110 tests demonstrates thoroughness

---

## 🎤 Opening Statement for HW Review

> "Thanks for having me. I built a reusable file download table component that covers all the core requirements—multi-select, download, status formatting—plus I added two pagination modes and performance optimizations for large datasets. The interesting technical challenge was implementing 'select all' for cursor pagination when only the current page is in memory. I solved this with an inverted selection pattern that makes 'select all 5,000 items' an O(1) operation. I also have 110 tests and full E2E coverage. Let me show you how it works."

---

## 📊 Quick Stats to Remember

- **13 years** experience
- **10+ teams** influenced at Optum
- **40%** release cycle reduction
- **40%** regression reduction
- **30%** AI-assisted efficiency gain
- **110 tests** in homework assignment
- **10,000 rows** handled smoothly with virtualization
- **~35 DOM nodes** max (virtualization)
- **O(1)** select-all with inverted selection

---

**Remember: You know this code inside and out. Be confident!**
