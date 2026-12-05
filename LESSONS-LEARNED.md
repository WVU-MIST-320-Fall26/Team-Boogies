# Final Lessons Learned

**Project:** HEW Talent Analytics & Job Matching Platform  
**Team:** Team-Boogies (Sogol Chekani, Project Manager; Gabriel Speranza, Lead Business Analyst; Bushra Nureldin, Scrum Master; Evangeline Johnson, Systems Architect)  
**Date:** December 2026

---

## 1. Project Management Methodology

**What worked**
- **Short sprints gave us steady delivery.** We completed 100% of committed work in Sprints 1 and 2 (31 story points each), which made our progress easy to see and predict.
- **Change control protected the project.** When the Associate Dean requested video interviews, recordings, and AI summaries, we wrote an impact assessment and recommended Defer. The CCB agreed, and the core platform stayed on track.
- **EVM turned our board into decisions.** SPI and CPI of 0.77 at the end of Sprint 2 showed we were behind plan, and TCPI of 1.47 showed we could not finish on budget without a scope change. That data supported our change request to the CCB.

**What did not work**
- **Our baseline did not match our real pace.** The plan assumed about 59 story points per sprint, but our velocity was 31. The team delivered everything it committed to, yet still looked behind schedule.
- **Ownership was not visible at first.** In Sprint 1, every issue was assigned to one account, so it was unclear who owned what until we reassigned work in Sprint 2.

**Our real-world recommendation: Hybrid.** In a university with an enterprise budget, FERPA compliance, budget approval, and SIS and SSO integration need upfront planning and formal sign-off. The matching algorithm and skill-gap features only improve through Agile sprints with real student and employer feedback.

---

## 2. GitHub Projects Tool Efficiency

| Strengths | Limitations | Workarounds |
|---|---|---|
| Issues, sprints, milestones, and views linked in one place | Took time to learn and configure | Built Board, Table, and Roadmap views early and reused them every sprint |
| Assignees and roles made accountability clear | Depends on everyone updating their issue status | Reviewed and updated statuses at each sprint closeout |
| Labels separated deferred scope from active work | No built-in budget, cost, or EVM tracking | Calculated EVM manually and documented it in Markdown reports |
| Kanban WIP limits made overload visible | Board becomes cluttered as issues grow | Archived closed-as-not-planned issues and kept the backlog groomed |

---

## 3. Advice for Future Teams

1. **Assign every issue to a real person from day one.** Ownership on the board is how the team and the professor see who is doing what.
2. **Baseline your schedule from measured velocity.** Plan the first sprint conservatively, then re-plan once you know your real pace.
3. **Route every scope change through an impact assessment and the CCB.** Log it as an issue, and keep deferred work labeled in the backlog instead of deleting it.
4. **Close the loop on feedback.** Fix what each grade comment points out before the next assignment, and check that images and links render on GitHub.
5. **Cut scope, not quality.** When time runs short, move lower-value features out of the release instead of skipping testing or the Definition of Done.

---

## Related Documents

- [Handoff Documentation](HANDOFF.md)
- [Risk Register](Risk%20Register.md)
- [Metrics & EVM Report](METRICS-EVM-REPORT.md)
- [Executive Status Report](EXECUTIVE-STATUS-REPORT.md)
