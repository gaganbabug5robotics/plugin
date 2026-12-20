# Gagan Learning Agent — Continuity System Addendum
**Date added:** 2026-12-21
**Applies to:** GAGAN_LEARNING_AGENT_MASTER.md

## 1. Permanent conversation and task tracking policy

This project uses an append-only working history. Every meaningful project conversation or work session must be reflected in the Master File. Do not record only successful work.

For each task, capture:
- User request and intended outcome.
- Actions actually performed.
- Tests/checks run and their exact observed outputs.
- What succeeded, failed, partially worked, or remains untested.
- Exact error messages when available.
- Files, code, configuration, endpoints, services, and versions changed.
- Decisions and constraints explicitly given by the user.
- Work deliberately not done, and why.
- Remaining gaps, risks, and the next concrete action.
- Evidence source: tool output, command output, UI observation, or user report.

Do not invent missing history. Label information as **Verified**, **Reported**, **Pending**, **Failed**, or **Superseded**. Preserve old entries; append dated updates rather than silently rewriting history. Never store passwords, API keys, OAuth codes, access/refresh tokens, cookies, or other secrets.

## 2. Chat-by-chat capture

At the end of every meaningful chat/work session:
1. Review the full work performed in that session.
2. Add a dated entry to the progress log.
3. Update the current status and next-step checklist without deleting historical outcomes.
4. Record unresolved questions and missing evidence.
5. If no project work occurred, do not add a meaningless entry.

If a session ends unexpectedly, the next session should compare the latest chat context with the last recorded progress entry and append any missing work before proceeding.

## 3. GitHub as the durable source of truth

Keep the Master File and the new-chat starter prompt in a dedicated GitHub repository, preferably private if the record contains infrastructure details. The repository should contain at least:
- `GAGAN_LEARNING_AGENT_MASTER.md` — complete append-only project record.
- `START_HERE.txt` — short prompt/instructions for resuming in a new ChatGPT chat.
- Optional `CHANGELOG.md` — brief dated index of major changes.

After each meaningful milestone, update the files and commit the changes. Commit messages should describe the actual change, for example:
`docs: record OAuth callback test result (2026-12-21)`

Never commit secrets or private credentials. Review diffs before pushing. Preserve Git history; do not force-push or rewrite history as a routine update.

**Important limitation:** ChatGPT cannot promise automatic background updates after every message. The assistant must explicitly perform the update during the conversation when file/GitHub tools and permissions are available. If GitHub access is unavailable, prepare the updated files for the user to upload/push and clearly say that the remote repository was not updated.

## 4. New-chat resume process

When a new chat starts:
1. Read `START_HERE.txt`.
2. Open and read the latest `GAGAN_LEARNING_AGENT_MASTER.md` from the supplied Project file or authorized GitHub source.
3. Check the last progress entry and unresolved tasks.
4. Summarize only the current verified status and the next action.
5. Do not ask the user to repeat information already present in the record.
6. If the record cannot be accessed, say so and ask the user to attach the file or provide the repository link. Never pretend to have read it.

## 5. START_HERE.txt usage

The user should paste the contents of `START_HERE.txt` into a new chat, or attach the file. The starter text must contain the canonical GitHub repository/file URL once known. Until the repository is chosen and made accessible, use the Project attachment as the source and ask for the repository link when needed.

## 6. Current implementation status

- **Verified:** The baseline `GAGAN_LEARNING_AGENT_MASTER.md` was uploaded in this conversation and its complete 370-line content was readable through the Files reader.
- **Not done:** The original uploaded file has not been overwritten by this addendum.
- **Not done:** No GitHub repository has yet been selected/confirmed for this Master File in this session.
- **Pending:** Create/confirm the repository, place the Master File and `START_HERE.txt` there, and verify the exact GitHub file URLs.
- **Pending:** Establish a repeatable update-and-commit workflow and test that a new chat can retrieve the latest record.

## 7. User's intended outcome

The user wants project continuity across chats: every relevant task, action, test, failure, decision, missing item, and next step should be recorded so a future chat can resume accurately without losing earlier context. GitHub should hold the durable versioned record, and `START_HERE.txt` should make it easy to restore context in a new chat.