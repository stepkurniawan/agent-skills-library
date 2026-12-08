---
name: plan-gen-eval
description: Automatically coordinate requests to create or implement a new software feature through separate planning, implementation, and independent evaluation agents. Use even when the user does not name this skill; exclude bug fixes and refactors.
---

# Plan, generate, evaluate

- Use for new features; exclude bug fixes and refactors.
- Run plan, implement, and evaluate phases sequentially. 

## Plan

- Have it read relevant guidance and code, then ask the user detailed implementation questions.
- Ask about consequential behavior, scope, UI, state, edge cases, architecture, acceptance criteria, and verification. 
- Do not assume unanswered details. 
- The planner may write the plan, but no application code. The plan records summary, changes, verification, assumption. Record whether UI testing is necessary, why, and the exact feature-specific test selectors to run.
- After questions are answered and the plan is complete, present its path and concise summary; ask the user to approve it.
- Do not start implementation without explicit approval.

## Implement

- Pass the original request, approved plan, approval, planner handoff, and starting worktree state.
- Request implementation and applicable build and unit tests. Run UI tests only when necessary to verify the new feature, selecting only its new or updated UI tests with exact selectors such as `-only-testing:<target>/<class>/<method>`. Do not run the full UI-test suite, directly or through broad scripts, unless the user explicitly requests or approves it. Have it report changed files, check results, log/result paths, and unresolved issues.
- Stop if implementation fails or is incomplete; Fix the issue and continue implementing. After 3x trying and still failed, report the issue. 

## Evaluate

- Before reviewing, search the project for a project-specific evaluation README or guide, including `DESIGN_EVAL.md` and similarly named files. Read and follow the relevant guide. If none exists, use this skill's review steps and the project's general guidance.
- Start a new `review` agent in the shared checkout. Pass the request, approved plan, implementation handoff, starting state, and any project-specific evaluation guidance found.
- The agent should check the diff that just have been implemented. 
- Group the findings into P1 highest priority, P2, and ignore P3.  
- Ask the user how to proceed with the findings. 

## Handoff

- After completion wakes the thread, read that task's status once and inspect its result before continuing. Handle questions and approvals in the coordinating conversation; cancel unneeded tasks.
- Summarize changes, verification, and unresolved issues. 
- Do not commit, push, publish, or deploy unless the user authorized it.
