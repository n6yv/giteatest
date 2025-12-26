---

# 🚀 Agentic Development Workflow (v2)

This framework leverages **Superpower Commands** to move from high-level brainstorming to verified code implementation through iterative feedback loops.

---

## 🛠 Command Reference

| Goal | Command | Output Pattern |
| --- | --- | --- |
| **Ideate & Draft** | `/superpowers:brainstorm [context]` | `[name]-design.md` |
| **Review Architecture** | `critical architecture review [file]` | `[name]-design-critical-review-N.md` |
| **Draft Implementation** | `/superpowers:write-plan [design-file]` | `[name]-phase-N-plan.md` |
| **Review Implementation** | `critical implementation review [file]` | `[name]-phase-N-review-M.md` |
| **Execute Tasks** | `subagent driven development [file]` | Active Codebase Changes |
| **Final Validation** | `completion review [file]` | `[name]-completion-review.md` |

> [!IMPORTANT]
> **Sequential Versioning:** For every critical review performed, increment the number at the end of the filename (e.g., `review-1.md`, `review-2.md`).

---

## 🔄 The 4-Step Lifecycle

### Phase 1: Architectural Design

1. **Draft:** Run `/superpowers:brainstorm` to generate a design document.
2. **Audit:** Run `critical architecture review`. The system generates `...-review-1.md`.
3. **Refine:** Use `/superpowers:brainstorm` to apply changes from the latest review to the design document.
4. **Loop:** Repeat step 2. The next output will be `...-review-2.md`. Continue until the design is approved.

### Phase 2: Implementation Planning

1. **Draft Plan:** Run `/superpowers:write-plan` for the specific phase.
2. **Audit:** Run `critical implementation review`. The system generates `...-plan-review-1.md`.
3. **Refine:** Update the plan based on feedback.
4. **Loop:** Repeat step 2 (generating `...-plan-review-2.md`) until the plan is airtight.

### Phase 3: Execution (Subagent Driven)

1. **Build:** Run `subagent driven development [plan-file]`.
* *Internal Logic:* **Implementer**  **Compliance**  **Reviewer**.


2. **Verify:** Once the subagents finish, run `completion review`.
3. **Hotfix:** Address any remaining items and re-run if necessary.

### Phase 4: Iteration

* Repeat **Phases 2 & 3** for every subsequent phase defined in the design document.

---

## 📝 Filename Example: `ContentService`

1. **Design:** `contentservice-design.md`
2. **First Architecture Review:** `contentservice-design-critical-review-1.md`
3. **Second Architecture Review:** `contentservice-design-critical-review-2.md`
4. **Phase 1 Plan:** `contentservice-phase-1-plan.md`
5. **First Plan Review:** `contentservice-phase-1-review-1.md`
6. **Second Plan Review:** `contentservice-phase-1-review-2.md`

Superpowers can be found in GitHub: obra/superpowers


