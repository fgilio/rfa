<!-- markdownlint-disable MD033 -->

<!--
In one minute, a reader should know what changes and what was decided. Above "Technical details", use short sentences and common words. Name a file, class or function only if the change is about it.

Delete every section that does not apply. Never leave a section holding "none" or "N/A". The Deployment line is the one exception.
The title carries more weight than anything below it. It states the objective of this pull request: what is true once it merges. One simple, concrete goal, as an imperative sentence that reads on its own in `git log`. How the change gets there goes in Summary and Changes. Two goals are two pull requests.
-->

<!--
Links. One line per relation. Delete the lines that do not apply.
Name the tool and the project in every link text, also for this repository: "GitHub repo#123", "Linear DEV-123", "Nightwatch app #123", "Sentry project PROJECT-1A2", "Slack #channel thread".
Write every link as a Markdown link with the full URL: [GitHub repo#123](https://github.com/owner/repo/pull/123). GitHub turns a bare `#123` into this repository's issue or PR. A GitHub closing reference is the one exception: it stays bare.
- Closes: what this PR resolves and marks done (Linear, Nightwatch, Sentry). A GitHub issue closes on merge only with GitHub's own syntax on its own line, and only when the PR targets the default branch: `- Closes owner/repo#123`.
- Related: context this PR does not resolve (Slack thread, design doc, a partly addressed issue).
- Merge first: a PR in another repository that must merge before this one.
- Stacked on: the parent PR of a stack. The base branch is the parent's branch. Retarget to the default branch only after every PR below this one in the stack has merged there.
-->

- Closes:
- Related:
- Merge first:
- Stacked on:

## Summary

<!-- One to three sentences: what changes, for whom. Someone outside engineering can follow it. -->

## Before and after

<!--
If readers can see or measure the change, show them the evidence here.
- If the screen changes, show the same screen before and after, on desktop and phone. Include dark mode if it changes there.
- If something moves or takes several steps, add a short video or GIF of it before and after.
- If a rule, an API response or a message changes, show a table with one row per case, before and after, and say how you ran it. Keep the cases that matter here and put the rest in Test results.
- If performance, cost or size changes, give the numbers before and after and say how you measured them. Use a chart to show a trend or compare several results.
- If you changed interface files but nothing looks different, write "Nothing changes on screen." and say how you checked.
Put screenshots, videos and charts in this pull request. Readers may not have access to the chat.
Use invented data, never a customer's: only GitHub support can delete an uploaded image. Upload them to GitHub itself, for example with `gh pr edit --attach` (gh 2.99 or later). Do not link an image stored in a branch: in a private repository it opens only in a browser signed in to GitHub. A cloud session cannot upload: publish the images inside an HTML pull request artifact, with no commit set so it outlives the next push, and link it here.
| | Before | After |
| --- | --- | --- |
| Desktop, light | <img width="320" src="..."> | <img width="320" src="..."> |
| Phone, dark | <img width="200" src="..."> | <img width="200" src="..."> |
-->

## Why

<!-- In two or three sentences, the problem and who has it. Give the evidence here, such as an error or a number, even if you link to it. Rejected alternatives go in Decisions. Skip this section only for one-line changes. -->

## Decisions

<!--
List only new choices that will still matter after this PR merges. Skip decisions made earlier.
Start each bullet with one plain sentence saying what will be true from now on. If you ruled out a real alternative, say what it was.
End with "Hard to undo." or "The agent chose this on its own." when that is the case.
- When a user changes their password, every other session they have open closes, on any browser or device.
- The CPU and memory these queries use matter more than how long they take. We ruled out the faster query because it uses more memory.
-->

-

## Testing

<!-- One or two sentences: how you know it works. Results, not a list of commands. Name devices, browsers, and themes for UI changes. -->

## Risk and rollback

<!-- Optional. What could break, how you would notice, and how to undo it. -->

<!-- One line naming only the steps that apply: migrations, cache or config clear, env vars or feature flags, a PR to merge first, what to monitor after release. Write "Deployment: none" when nothing applies. -->

Deployment:

<details>
<summary>Technical details</summary>

<!-- If the main point is technical, put it and its numbers above this block. Keep decisions, risks and deployment steps visible. -->

### Changes

<!-- What changed against the target branch, from a reviewer's perspective: files, classes, behavior. One idea per bullet, nested sub-bullets when a single item carries several. Do not repeat the diff. Describe the change instead of naming its goal ("Setup overhaul"). On a multi-file diff, name the first file to read: "Start here: file-a → file-b". In a stacked PR, say "Review only this PR's commits" and give its place in the stack (2/3). -->

-

### Test results

<!-- The commands, cases and output behind Testing. -->

</details>
