---
name: change-requirement-implement
description: Skill for implementing change requirements. Only applicable for repositories which use openspec.
disable-model-invocation: true
metadata:
  tags: developing, process
  version: 1.3.2
---

In this skill the "change-name" means the name of the openspec-change.
The skill must be invoked in a source-code-repository and with a given change-name. Otherwise reject the invocation.
If the repository implements the common project structure using ScriptCollection in the sense of the `common-project-structure`-skill, then use the paths defined by the common project structure for certain files with hardcoded locations (for example `<repository>/Other/Reference/Glossary.md` as glossary-file).
Do the following things:

1. Do `git fetch` for all available origins. Checkout working branch which contains the change-name and pull the latest changes from that branch if there are any. Then merge the latest main-branch-commit from the remote repository into the working branch if not already contained in it.
2. Verify specification using `openspec validate <change-name> --strict` and `openspec status --change <change-name>` if the specification is implementable. If not: Reject the invocation as the specification is not implementable.
3. Ensure preconditions are set. This means the usual build-pipeline-command including build-step and run-testcases-step must be working with no errors.
4. Implement changes using the `/opsx:apply <change-name>`-skill. This step is finished when the change is implemented and the usual build-pipeline-command including build-step and run-testcases-step is working with no errors.  Use the `tdd`-skill where it makes sense. Use the `code-review`-skill to review the changes and fix the findings from the review.
5. Verify changes using the `/opsx:verify <change-name>`-skill.
6. Archive changes using the `/opsx:archive <change-name>`-skill.
7. Suggest a git commit-message for the change. Ask the user if the changes should be committed. If yes: Do that.
8. Ask the user if the branch should be pushed to the remote repository. If yes: Do that.
