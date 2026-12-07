
> Originally published on X: [How we do PR review when MiniMax Code writes most of our PRs](https://x.com/yujiachen_y/status/2120732437886201880)

As MiniMax Code started writing most of our PRs, we ran into a familiar problem that people stopped reading the diff and just commented "LGTM".

Over the past few weeks we settled into three small workflow habits that helped bring our attention back. Sharing them here in case any of them are useful for your team too.

## 1. Delegate code review to MiniMax Code too

![How we keep our PR review quiet enough to read: match the PR size, double-check blockers, keep verdicts predictable](attachments/pr-review-fig1.png)

First, we delegated code review to MiniMax Code too. Small changes get one quick pass. Larger or riskier ones split across 5 focused angles:

- behavior.
- contracts.
- security.
- cross-feature impact.
- duplication.

To keep false alarms down, any blocking finding needs `file:line` evidence. A small script picks the final status (`pass`, `changes`, or `needs a person`) to replace straightforward human "LGTM".

We run the exact same pr-review skill in CI and locally in our agents before opening a PR (actually MRs in our internal GitLab). Running the skill locally provides a quicker feedback loop to agents. It also moves some workload from our CIs (we are also actively optimizing our CIs).

## 2. Add a required author quiz

![An author quiz on a PR: question 2 of 4, a failure-mode question about what the user sees after three failed retries](attachments/pr-review-fig2.png)

Even with automated review, human attention still drifts. When an agent writes a 300-line diff in two minutes, it's surprisingly easy for both the author and the reviewer to miss how an edge case behaves.

So on larger or risky PRs, MiniMax Code leaves 4 short multiple-choice questions on failure modes and design intent.

Authors tick their answers right on the PR. It takes less than a minute, and everyone's head comes back into the code.

## 3. Measure the review skill every week

![The weekly audit loop: audit recent PRs, trace fix PRs, replay rule edits, update the skill; 93% of replied defect threads fixed or accepted; north star of 0 follow-up fix PRs](attachments/pr-review-fig3.png)

For a while we tweaked review prompts by gut feel. Recently we started auditing the skill on a regular loop instead.

In our last 7-day audit across 357 internal PRs, 93% of the defect threads people replied to got fixed or accepted.

More importantly, follow-up fix PRs (**post-merge PRs fixing bugs that slipped past review**) are the main signal we use to iterate on the review skill. Each week we trace those fix PRs back to what review missed, replay candidate rule edits on real past PRs, and update the skill once a human signs off. Our goal is 0 follow-up fix PRs over time.

## Borrow whatever is useful

This is still very much a work in progress. Static review still misses plenty of UI and environment bugs, and we're still learning every week.

We cleaned up the skills (`pr-review`, `pr-quiz`, `pr-review-tuning`, `pr-description`, `pr-review-ci`), CI workflows, and weekly audit scripts and put them in our public stack repo under MIT. Feel free to borrow any pieces of it, and would love to hear what works on your team 🤞

<https://github.com/MiniMax-AI/mcode-stack/tree/main/stacks/jiachen>

## Cite this article

APA:
Yu, J. (November 12, 2026). How we do PR review when MiniMax Code writes most of our PRs. Jiachen Yu. https://www.yujiachen.com/minimax-code-pr-review/

BibTeX:
```bibtex
@online{yu2026minimaxcodeprreview,
  author = {Yu, Jiachen},
  title = {How we do PR review when MiniMax Code writes most of our PRs},
  year = {2026},
  publisher = {Jiachen Yu},
  url = {https://www.yujiachen.com/minimax-code-pr-review/},
  urldate = {2026-12-07},
}
```
