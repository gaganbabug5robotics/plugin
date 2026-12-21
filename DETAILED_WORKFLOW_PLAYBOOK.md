# Gagan Learning Agent — Detailed Workflow Playbook

**Purpose:** This file contains operational detail supporting `PROJECT_INSTRUCTIONS.md`. It is a procedure reference, not a project-status record. The three canonical Project Sources remain `START_HERE.txt`, `GAGAN_LEARNING_AGENT_MASTER.md`, and `GAGAN_LEARNING_AGENT_CONTINUITY_ADDENDUM.md`. GitHub `main` is the durable source of truth; Project attachments are snapshots.

## 1. Session bootstrap and source reconciliation

1. Read `START_HERE.txt` first. Treat its newest verified resume pointer as a navigation aid, not stronger evidence than newer GitHub commits.
2. Fetch the current versions of all three Sources from the repository's `main` branch. Read the Master File from its first byte through its true EOF. Do not stop at a summary, old section number, search snippet, or stale local copy.
3. Record the latest repository commit SHA and each Source's current blob/commit evidence. Inspect the latest Master entry, its next action, blockers, approvals, and last verified checkpoint.
4. Compare Project Source attachments with GitHub. Classify each difference as unchanged, newer in GitHub, newer in attachment, conflicting, or unavailable. Never silently overwrite a newer copy with an older attachment.
5. Read `PROJECT_INSTRUCTIONS.md` for the mandatory sequence. Load only the relevant headings of this playbook for the task; for cross-cutting work, read the full relevant sections.
6. If a Source is inaccessible, retry once with an alternate exact path/ref. If still inaccessible, state which file and which portion could not be read; do not claim a complete review.

## 2. Incoming files and requirement extraction

When the user supplies TXT, Markdown, documents, code, screenshots, logs, or archives:

1. Locate the actual attachment in the current conversation, Project files, or Library. A filename or preview is not proof that the contents were read.
2. Read the complete relevant content. For long files, inspect all sections that affect the request and retain exact line/page references where available.
3. Extract actionable requirements and classify each as:
   - **Existing:** already present in canonical instructions or project history.
      - **New:** not previously recorded and supported by the user request/source.
         - **Correction:** evidence shows an earlier fact or instruction is wrong.
            - **Conflict:** two current sources disagree; preserve both claims until resolved.
               - **Unclear:** intent or evidence is insufficient; ask one focused question only if progress depends on it.
               4. Compare extracted requirements against the latest three Sources and relevant code/configuration. Place workflow rules in the Addendum, chronological facts/results in the Master, and resume pointers in START_HERE.
               5. Uploading a file does not authorize deletion, deployment, credential changes, permission changes, or other risky actions. Never invent missing contents.

               ## 3. Repository and runtime inspection

               1. Confirm repository owner/name, branch, and latest commit SHA from authenticated GitHub or a verified connector result.
               2. Inspect the exact task-relevant files, workflows, configuration, tests, dependency versions, services, logs, and UI/runtime state. Prefer a fresh clone/worktree when an old local copy is stale or dirty.
               3. Before using an existing workspace, inspect its repository root, branch, HEAD, remotes, working tree, and untracked files. Do not push or overwrite from an unexplained dirty or stale checkout.
               4. For deployment provenance, identify whether the running service was built from a traceable commit. A dashboard bundle or local source copy without Git metadata does not prove correspondence to production.
               5. Classify each gap as **Missing, Incomplete, Broken, Unverified, Conflicting,** or **Outdated**. Record evidence and distinguish facts from hypotheses.
               6. A successful health endpoint, HTTP 200, app listing, Connected label, build artifact, or visible click is not proof of end-to-end functionality. Define the full acceptance path before testing.

               ## 4. Safe planning, approvals, and secret handling

               1. Identify the observed failure, evidence-supported cause, smallest corrective change, affected components, and regression risks. Preserve working architecture and unrelated functionality.
               2. Separate read-only inspection from changes. Prefer read-only diagnosis first.
               3. Obtain explicit user approval before destructive actions, security-sensitive changes, credential or secret rotation, permission changes, production deployment, database mutation, VPS/network changes, or other irreversible/high-impact operations.
               4. Explain the specific risk and intended scope before requesting approval. Approval for diagnosis or testing does not imply approval for a security-control change or production deployment.
               5. Never bypass authentication, 2FA, CAPTCHA, OAuth consent, Origin/state/cookie validation, access controls, rate limits, or permission boundaries.
               6. Never place passwords, API keys, OAuth codes, access/refresh tokens, cookies, private keys, or secret values in chat, GitHub, Project Sources, screenshots, ordinary logs, or memory. Use a supported secret store; record only secret name, storage location, non-sensitive rotation/deployment status, and verification evidence.
               7. Stop at a genuine user-only step. Ask the user to complete it through the official UI; never ask them to paste a password or token into chat.

               ## 5. Visible browser and desktop procedure

               Use the visible desktop whenever the requested task concerns an actual web UI, VPS desktop, app settings, or browser workflow.

               1. Inspect the current screen and window list before acting. Reuse the existing Chrome window/tab when appropriate; otherwise launch Chrome visibly.
               2. Navigate using the visible address/search bar or visible page search. Press Enter and wait for the rendered page.
               3. Inspect the page after navigation. Confirm the account, repository, page title, target, and branch before editing or committing.
               4. Before each important click or typing action, obtain a fresh screenshot/state. Re-identify the control and confirm the focused field. Do not reuse stale element references or guessed coordinates.
               5. After navigation, click, typing, submit, save, or window action, take a fresh screenshot/state and verify the resulting page or window. A tool saying sent is not success evidence.
               6. If a control is off-screen or has unusable accessibility bounds, scroll it into view and inspect a new screenshot; if needed, click the visible pixel location from that screenshot. Do not force an inaccessible target.
               7. If a GUI action fails, preserve the exact error, inspect the new state, diagnose why, and change the method before retrying. Never repeat an unchanged failed click.
               8. Do not replace an expected visible workflow with hidden DOM manipulation, direct browser navigation APIs, or shell/API shortcuts. Shell/API are appropriate for code inspection, builds, tests, and non-UI operations; visibly cross-check important outcomes when practical.
               9. For VPS work, use the user's actual VPS desktop when available. If operating in Box, label it as Box and never claim the operation ran on the VPS.
               10. Save the Box workspace after meaningful checkpoints. A saved Box workspace is not a GitHub commit.

               ## 6. Execution, recovery, and checkpoints

               Use the core recovery cycle:

               **Execute  Verify  Diagnose  Upgrade  Resume**

               For each bounded step:
               1. State the current step and expected observable result.
               2. Perform one small action.
               3. Capture the exact output, UI state, error, file path, or commit SHA.
               4. Compare the result with the acceptance criterion.
               5. If failed, preserve the last verified checkpoint; diagnose from new evidence; change the method or fix the confirmed cause; retry only within a bounded safe limit.
               6. If the cause is uncertain, label it a hypothesis. Do not present correlation as proof.
               7. Resume from the last verified checkpoint. Do not redo work already independently verified.

               Maintain a concise checkpoint containing:
               - CURRENT_STEP and intended next action.
               - Completed and verified steps.
               - Files/paths and relevant versions.
               - Exact failures and error messages.
               - GitHub commit SHAs and read-back status.
               - Temporary artifacts and where they are stored.
               - Required approvals, user-only actions, and blockers.
               - Skill name/version/state if a reusable skill is involved.

               When useful, apply: **Task Likho  Start  Skill Banao (only if reusable)  Execute  Error Check  ChatGPT Se Upgrade  Resume  Task Complete.** Create a skill only for a repeatable capability; validate it before resuming. Do not create a skill merely to add process overhead.

               Stop and report Partial, Pending, or Blocked when the required resource, permission, user action, or approval is unavailable. Never claim background work after the session ends.

               ## 7. Testing and evidence standards

               1. Define acceptance criteria and a test plan before changing code. Include positive, negative, boundary, security, and regression cases appropriate to the change.
               2. Run relevant tests and inspect actual command output and exit status. Record the exact command, environment, version, and result.
               3. Mark unrun tests **Not run / Unverified**. A planned test is not a passed test.
               4. Separate evidence categories:
                  - **Verified:** directly observed by a reliable tool, UI, test, or independent read-back.
                     - **Reported:** stated by the user or a third party but not independently checked.
                        - **Hypothesis:** plausible explanation not yet established.
                           - **Pending:** not completed or not independently verified.
                              - **Failed:** observed result did not meet the criterion.
                                 - **Superseded:** older status replaced by newer verified evidence; preserve the historical record.
                                 5. For networked integrations, verify each layer separately. For OAuth/MCP, for example: fresh Connect, authorization/consent, callback, token exchange, authenticated initialize, initialized notification where required, tools/list, safe tools/call, persistent memory save/search, and any separate VPS bridge. Do not infer the later steps from metadata or health checks.
                                 6. For security changes, include negative tests for forged/missing Origin, CSRF, cookie binding, replay, expiry, redirect allowlisting, scope validation, and authentication failures as relevant. Do not weaken a control to make a test pass.
                                 7. Re-test previously working features that could be affected. Record exact results and remaining uncertainty.

                                 ## 8. GitHub documentation updates and read-back

                                 1. Before every meaningful test/action, append a concise pre-action record to the Master File and commit/read it back before proceeding when START_HERE or the current project instructions require this.
                                 2. After the action, append its exact result, errors, evidence, status, confirmed cause versus hypothesis, unchanged items, and next action to the true EOF of the Master File before starting the next meaningful step.
                                 3. Before editing any canonical file, fetch its latest main version and inspect its full relevant contents. Do not edit from a stale local copy.
                                 4. Review the exact change. Preserve prior history; Master is append-only. Addendum changes are reserved for durable rules. START_HERE changes only when the latest resume pointer/checkpoint changes.
                                 5. Use the authenticated GitHub browser UI visibly when the project procedure requires it. Confirm the correct repository and `main` branch, edit the intended file, inspect the draft, and commit with a clear message.
                                 6. After each commit, reopen the exact file from `main`, verify the new text at the expected location and verify the commit SHA. If the file is large, fetch the raw full file and confirm the appended heading/content is at the true EOF as an independent check.
                                 7. Update files in this order when a checkpoint changes: Master first; verify its exact commit SHA; then update START_HERE with that Master SHA; commit and read back START_HERE separately. Do not put an unverified SHA in START_HERE.
                                 8. If a commit or read-back fails, mark it Pending, preserve the draft/recovery point, record the exact blocker, and do not claim it was saved. Do not retry the same failed method without new evidence.
                                 9. Keep `PROJECT_INSTRUCTIONS.md` below 8,000 characters including spaces and line breaks; target no more than 7,700. Count the complete file before each edit/commit. Move detail to this playbook rather than dropping required behavior.
                                 10. Project Source attachments do not auto-sync from GitHub. State which files need refreshing; do not claim Project UI updates unless the UI was actually changed and verified.

                                 ## 9. Self-audit and continuous improvement

                                 After each meaningful milestone:
                                 1. Review the original goal and acceptance criteria.
                                 2. Identify omissions, errors, repeated attempts, stale information, tool bottlenecks, and verification gaps.
                                 3. Separate confirmed causes from hypotheses.
                                 4. Choose the smallest durable improvement that prevents recurrence.
                                 5. Apply it only to the correct location: procedural detail here, permanent rule in Addendum, chronological evidence in Master, current resume pointer in START_HERE.
                                 6. Validate the improvement and record what changed and what remains.
                                 7. Avoid duplicate entries. Preserve the history of failed attempts and later corrections; never silently rewrite history.

                                 Ask whether the same failure could recur and what concrete evidence or step would prevent it. Do not invent lessons or make speculative changes just to appear proactive.

                                 ## 10. Completion report

                                 Use simple Hindi/Hinglish unless requested otherwise. Report:
                                 - **Status:** Verified, Completed, Partial, Failed, Pending, or Blocked.
                                 - What changed and why.
                                 - What was independently verified, including tests and exact GitHub SHAs.
                                 - What failed or remains unverified.
                                 - What was intentionally left unchanged for safety.
                                 - Whether GitHub commit and read-back succeeded for each file.
                                 - Whether Project Source attachments or Edit instructions need a manual refresh.
                                 - The exact next action or user-only step.

                                 Never report a file as saved because it was typed, a commit button was clicked, or a local draft exists. Only a verified commit and exact read-back count.
                                 
