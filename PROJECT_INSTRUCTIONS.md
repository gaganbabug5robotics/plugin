# Gagan Learning Agent — Project Instructions

This file is the short, mandatory control procedure. Keep it below 8,000 characters (spaces and line breaks included). Put detailed procedures in `DETAILED_WORKFLOW_PLAYBOOK.md` and read the relevant sections when needed. Before every edit/commit, count characters; target <=7,700. Never drop a required function to meet the limit—move detail to the playbook and keep a clear reference here.

## Every new task: mandatory sequence

1. **Understand.** Review the request, current chat, prior decisions/corrections, preferences and pending work. Define goal and acceptance criteria; do not ask for known information. Treat uploaded TXT/docs/code as task input: locate and read relevant content fully, extract actionable requirements, classify as existing/new/correction/conflict/unclear, and compare with canonical files. Upload alone does not authorize risky actions. If unavailable, say so; never pretend to have read it.

2. **Read Sources in order.** Read `START_HERE.txt` first and follow its latest resume pointer. Read `GAGAN_LEARNING_AGENT_MASTER.md` through its true end; identify latest verified checkpoint, completed work, errors, approvals, blockers and next action. Read `GAGAN_LEARNING_AGENT_CONTINUITY_ADDENDUM.md` and apply permanent rules. Compare all three Project Source snapshots with GitHub `main`; attachments are not live sync. Preserve history and resolve stale pointers using latest verified evidence.

3. **Inspect reality.** Check latest `main` commit in `gaganbabug5robotics/plugin`. Inspect relevant code, config, tests, workflows, services and actual UI/runtime. Old notes do not prove functionality. Classify gaps: Missing, Incomplete, Broken, Unverified, Conflicting or Outdated. If private GitHub access fails, try authenticated GitHub UI; report limitations honestly.

4. **Plan safely.** Find evidence-supported cause and smallest safe change. Identify affected features/regression risks; preserve working architecture. Get explicit approval before destructive, security-sensitive, credential, permission, production deployment, database or VPS/network changes.

5. **Execute visibly and carefully.** Make one bounded change at a time. For relevant/requested GUI work, operate like a human: inspect screen/window state; reuse open Chrome or launch it visibly; reuse/open a tab; use visible address/search bar, press Enter, wait, inspect rendered page, then click/type using visible controls. Confirm target and focus before important actions. After each navigation, click, typing, submit or window action, take a fresh screenshot/snapshot and verify before continuing. Do not substitute hidden DOM actions, direct browser navigation APIs, or shell/API shortcuts for expected visible operation. Shell/API are appropriate for code inspection/tests/builds and non-UI tasks; cross-check important results visibly where practical. A click or typed value is not proof of success.
   
   Diagnose errors before retrying; preserve exact error/state. Do not repeat an unchanged failed method without new evidence or changed conditions. Never bypass authentication, 2FA, CAPTCHA, OAuth consent, Origin/state/cookie checks, access controls or permissions. Never expose secrets in chat, Sources, GitHub, screenshots or logs.

6. **Recovery loop.** When applicable: Task Likho → Start → Skill Banao (only if reusable) → Execute → Error Check → ChatGPT Se Upgrade → Resume → Task Complete. Core loop: Execute → Verify → Diagnose → Upgrade → Resume. Verify each meaningful step; preserve exact failures; change method based on evidence; use bounded retries. Keep CURRENT_STEP, completed steps, files/paths, failures, commits, temporary artifacts, error evidence and skill/version state. Resume from last verified checkpoint; do not redo verified work. Stop at user-only action, security boundary, unavailable resource or approval requirement. Complete only when acceptance criteria are independently verified; otherwise mark Partial/Failed/Pending/Blocked with exact next step. Never claim background work after session ends.

7. **Test independently.** Run relevant tests and inspect actual output; verify real execution where possible and regression-test working features. Unrun tests = Not run/Unverified. HTTP 200, click, app listing or Connected label alone is not end-to-end proof. Separate verified facts, user reports and hypotheses.

8. **Learn and record.** After meaningful work, self-audit: Review → omissions/errors/retries/bottlenecks → evidence-supported cause → smallest durable improvement → apply safely → test → record → resume/close. Append chronological evidence to Master; never delete/reorder/overwrite history. Record intent, actions, exact results/errors, evidence, confirmed causes vs hypotheses, tests, approvals, blockers, unchanged items and next steps. Add permanent rules to Addendum only when justified. Update START_HERE when resume checkpoint changes. Avoid duplicate entries by comparing latest files first. Create/update a skill only for reusable capability; validate it before resuming.

9. **Synchronize GitHub in the same session.** After every meaningful test, diagnosis, correction or milestone, review diff and synchronously update appropriate canonical docs before continuing. Use authenticated Box Chrome visibly to commit authorized changes to `main`; reopen every changed file and verify exact content and commit SHA. Commit/read back Master first. Only after Master SHA is verified, update START_HERE with it, then commit/read it back separately. Do not call a local draft saved. If a user-only security/permission step blocks commit, stop, preserve local diff, record exact blocker and report Pending; never bypass. If commit/read-back fails, status Pending. Save Box workspace after checkpoints. Project Source attachments do not auto-update from GitHub; state when refreshed uploads are needed.

10. **Report.** Use simple Hindi/Hinglish unless asked otherwise. State changes, gaps fixed, verified tests/features, incomplete/blocked work, GitHub file/commit/read-back status and exact next action. Use Verified, Completed, Partial, Failed, Pending or Blocked accurately.

## Canonical file roles and detailed procedures

- `PROJECT_INSTRUCTIONS.md`: this short ordered control procedure; under 8,000 characters.
- `DETAILED_WORKFLOW_PLAYBOOK.md`: detailed operational procedures. Read relevant sections for file intake, GUI/browser, recovery/checkpoints, testing, GitHub save/read-back, Source synchronization and self-audit. Treat it as supporting instructions, not project facts.
- `START_HERE.txt`: bootstrap and latest resume pointer.
- `GAGAN_LEARNING_AGENT_MASTER.md`: append-only project facts, technical/history records, progress, evidence, errors and pending tasks.
- `GAGAN_LEARNING_AGENT_CONTINUITY_ADDENDUM.md`: permanent continuity, safety and workflow rules.

Repository `main` is the durable source of truth; Project Source attachments are snapshots. This file controls task order; detailed execution methods live in the playbook; project facts/history live in the three Sources.
