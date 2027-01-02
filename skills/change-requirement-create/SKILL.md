---
name: change-requirement-create
description: Skill for creating change requirements. Only applicable for repositories which use openspec.
disable-model-invocation: true
metadata:
  tags: developing, process
  version: 1.3.1
---

In this skill the "change-name" means the name of the openspec-change.
The skill must be invoked in a source-code-repository and with a given change-name. Otherwise reject the invocation.
If the repository implements the common project structure using ScriptCollection in the sense of the `common-project-structure-using-scriptcollection`-skill, then use the paths defined by the common project structure for certain files with hardcoded locations (for example `<repository>/Other/Reference/Glossary.md` as glossary-file).
Do the following things which includes multiple steps/inputs by the user in the chat to create and manage a change in the repository:

1. Do `git fetch` for all available origins. Create and checkout working branch matching the change-name from the latest main-branch-commit on the remote repository.
2. Ensure preconditions are set. This means the usual build-pipeline-command including build-step and run-testcases-step must work with no errors. Do fast-forward-merge from the latest main-branch-commit if possible.
3. Make sure the AI and the user have the same understanding and idea for the specification. Use the `grilling`-skill and use the `domain-modeling` for that.
4. Suggest the user to use the `to-spec`-skill to create the specification which is included in that change. If the user does this then create change as specification using `/opsx:new <change-name>` and include the results from the previous steps. The specification must be written in spec-issue-tracker `<repository>/openspec/changes/<change-name>/specs/<spec-name>/spec.md` in an openspec-compliant format. Never include manual test-steps in the specification.
5. Suggest the user to use the `to-tickets`-skill to specify the tickets. If the user does this then the tickets must be saved in the ticket-issue-tracker `<repository>/openspec/changes/<change-name>/tasks.md` in an openspec-compliant format. Every ticket which was produced by `to-tickets` must be represented as exactly one task-group in `<repository>/openspec/changes/<change-name>/tasks.md`. Never include manual test-steps in the tasks.
6. Check specification using `openspec validate <change-name> --strict`. If there are formatting-warnings: Fix them without changing the meaning of the specification.
7. Let the user review the results and optionally do changes. If there were changes done, go back to step 6.
8. When the specification is complete and reviewed and valid, suggest a git commit-message for the change. Ask the user if the changes should be committed. If yes: Do that.
9. Ask the user if he wants the branch to be pushed to the remote repository. If yes: Do that.
