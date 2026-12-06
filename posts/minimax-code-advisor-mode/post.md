
> Originally published on X: [Advisor Mode in MiniMax Code: Flagship Performance at a Lower Cost](https://x.com/yujiachen_y/article/2129119869828579500)

When a coding agent takes on a real engineering task that runs for hundreds of steps, picking a model is usually a trade-off between cost and quality. Run the whole task on the flagship M4 and you get the most reliable reasoning and the best handling of edge cases, but routine work such as reading files, searching code and running tests still draws on flagship quota. Run it on the lightweight M3.1-Flash and everyday execution is fast and cheap, but if the model misreads your intent early or wanders into a dead end, it rarely notices, and it can spin for hundreds of steps without getting anywhere.

**Advisor Mode in MiniMax Code splits the work between two models, one that executes and one that oversees.** The main model, M3.1-Flash, has all the tools and drives the task from start to finish. The advisor model, M4, has no tools. At key moments it reads the conversation so far and suggests course corrections.

The side-by-side comparison below shows the effect. With just a few short notes from the advisor, M3.1-Flash comes close to the visual detail of M4 running alone, with only a small increase in usage.

![First frame of the comparison video: M3.1 Flash alone (top), M3.1 Flash with M4 as advisor (middle), M4 alone (bottom)](attachments/advisor-mode-compare.jpg)

*Side-by-side comparison, first frame. [Watch the video](https://db59tg8da7gpi.space.mcode.cn/goldengate_compare_v1_1080x1536.mp4)*

## Cost and quality on hard tasks

To measure what this division of labor actually buys on hard tasks, we first needed a test set that can tell the two model generations apart.

The problem is that M3.1-Flash already scores well on everyday English coding work and on mainstream public benchmarks, so standard English questions rarely trigger the drift-and-correct loop. Take BrowseComp. On a sample of 211 original English questions, M3.1-Flash alone reaches 74.4%, and Advisor Mode lifts it to 85.0%, while the released M4 scores close to 88% on the full English BrowseComp set. When the questions are not hard enough, the two generations score about the same, and there is little room left for the advisor to show what it adds.

So we built a harder stress test. We took 96 multi-hop retrieval questions from BrowseComp and translated them into six low-resource languages, including Swahili, Yoruba, Amharic and Burmese. This makes it much harder both to understand each question and to plan the long chain of searches it requires. The chart below compares three configurations tested during development, all on the same model snapshot and software build:

- **Success rate nearly matches the flagship.** M3.1-Flash alone solves **33.3%** of the tasks (32/96). With Advisor Mode on, that jumps to **49.5%** (47/95), closing **79%** of the gap to M4 alone (**53.1%**, 51/96). The remaining gap is not statistically significant (p = 0.672).
- **Flagship output drops by more than 95%.** Running alone, M4 averages **160** calls and **196K** output tokens per task. In Advisor Mode it is called only **3.6** times per task and writes **8,614** output tokens, a **95.6%** cut in flagship output.
- **Lowest cost per solved task.** At public API rates (per million tokens, input / output / cache reads: \$0.80 / \$3.10 / \$0.05 for M4 and \$0.15 / \$0.60 / \$0.015 for M3.1-Flash), Advisor Mode costs only **15%** more per task than M3.1-Flash alone (\$1.29 vs. \$1.12) and **27%** less than M4 alone (\$1.78). Per solved task, it comes to **\$2.61**, **22%** below either single-model setup (\$3.36 and \$3.34).

![Figure 1: Per-task cost vs. pass rate on the 96-case low-resource BrowseComp stress test at published API pricing](attachments/advisor-mode-fig1.en.jpg)

*Figure 1: Per-task cost vs. pass rate on the 96-case low-resource BrowseComp stress test at published API pricing*

We then reran the experiments with the released M4 and MiniMax Code 0.8.2. Both code repair and retrieval show the same pattern.

**Code repair.** On 27 multilingual, repository-level repair tasks built from the public DeepSWE benchmark, M3.1-Flash alone passes 44.4% (12/27). With periodic review on, that rises to 59.3% (16/27), closing 57% of the gap to the released M4 alone (70.4%, 19/27).

**Retrieval in low-resource languages.** On the same 96 stress-test tasks, the released M4 alone now passes 75.6%, up from 53.1% on the earlier snapshot, at \$1.36 per task. M3.1-Flash with on-demand consultation gains 11.2 points while generating only 4.9% of the flagship's output tokens, at \$0.65 per task and \$1.59 per solved task, the lowest of the three configurations.

Both results point the same way. Advisor Mode brings a mid-tier model close to flagship quality on hard tasks while keeping costs down. The rest of this post walks through real traces to show how the two models work together and where the approach stops paying off. Full benchmark results and ablation data for M4 and MiniMax Code will appear in the upcoming MiniMax Code technical report.

## Catching drift before it burns through the budget

When we reviewed the failed M3.1-Flash traces, one pattern stood out. In most of the long tasks it got wrong, the right clue was already in the conversation, pulled in by a search or a file read. The model just stayed locked into the wrong approach, trying one variation after another. A few advisor reviews cost little, and they can save the main model hundreds of later turns spent re-reading its own history.

Take one multi-hop retrieval task. The question asks for a US state's state bird, with clues including the year its governor married, the height of a building in the state capital, and the state's population growth.

Without Advisor Mode, the main model downloaded a US Census table at step 6, saw that Idaho's three-year growth was 6.83%, not the 2.1% in the translated question, and hastily ruled out every US state. From there it kept hitting rate limits and failed database queries. It spun for 298 steps, re-read 55.31 million cached tokens, spent \$1.17, and finally answered West Bengal.

With Advisor Mode on, M4 stepped in twice. At step 10 it told the model to check the neighboring states' data and the building's year before giving up on a promising lead. At step 20 it cut short a script loop fixated on the 2.1% figure and pointed the model to the governors' association archives and single-year bulletins instead. The main model changed course and answered correctly at step 27 with the mountain bluebird, Idaho's state bird. The whole task cost \$0.26, 77% less than the solo run.

![Figure 2: Single-case step, cache-read, and API cost ledger on case bc[93] without vs. with Advisor Mode](attachments/advisor-mode-fig2.en.jpg)

*Figure 2: Single-case step, cache-read, and API cost ledger on case bc\[93\] without vs. with Advisor Mode*

Across the full rerun, Advisor Mode rescues tasks in three main ways. It catches constraints that were misread early on, pulling the main model back before it drifts too far. It uses data already in the context to rule out wrong assumptions, so overlooked clues finally get used. And it spots edge-case bugs in the code before delivery. The numbers back this up: on the 27 multilingual repair tasks the pass rate rose from 44.4% to 59.3%, and on the retrieval set the main model's average run dropped from 253 steps to 146.

A read-only reviewer has its limits, though. Splitting the paired traces by task length and clue density gives a clear picture of where the gains come from:

![Figure 3: Pass-rate lift by solo step horizon and the inverted-U gain curve across clue density](attachments/advisor-mode-fig3.en.jpg)

*Figure 3: Pass-rate lift by solo step horizon and the inverted-U gain curve across clue density*

**When is Advisor Mode worth turning on?**

- **Big payoff.** Tasks with many constraints, cross-file edits or long debugging chains. On hard tasks where the main model gets stuck and needs **280 or more steps** on its own, the success rate goes from **15.8% to 47.4%**, a threefold increase. On multi-hop verification tasks with **five or six clues**, the net gain peaks at **+27.8 points**.
- **Small payoff, and hard limits.** Short tasks that take two or three minutes (on tasks under 120 steps, the success rate only moves from 54.5% to 59.1%). Highly obscure lookups with more than seven rare clues, where the main model cannot even find candidate sources. The advisor has no search tool, so it cannot reason about material that never made it into the context. And large-scale rewrites beyond what the main model can code on its own.

## On-demand consultation and periodic review

Most multi-model setups put the strong model in charge as a central orchestrator. It breaks the task into subtasks, spins up separate sessions and keeps syncing state, which adds communication overhead and keeps the expensive model busy for most of the task. Advisor Mode keeps a single main loop. The advisor reads one snapshot of the conversation, returns a short note and then exits, so it never takes up the main model's context window. That leaves one question: when should the advisor step in? MiniMax Code offers two answers.

### On-demand consultation

On-demand consultation is the default. The main model gets a parameterless `advisor()` tool, and the system prompt names four moments to call it: after exploring the task and before starting real work; when debugging keeps hitting a wall; before abandoning a plan to switch approaches; and when the task looks finished and is about to be delivered. If the deliverable is a visual interface such as a web page or a chart, the model must first look at a screenshot of the latest render before calling the advisor.

In the traces, over 90% of tasks trigger two to four consultations, clustered in the first 10% of the run, where the plan takes shape, and the last 10%, where the work is checked before delivery. Each advisor reply stays under 300 words and follows a fixed structure: a checklist against the original request, concrete commands to run, and the status of earlier suggestions. If a web page or file contains suspicious prompt-injection instructions, the advisor flags that too.

![Figure 4a: On-demand consultation architecture and empirical call distribution](attachments/advisor-mode-fig4a.en.jpg)

*Figure 4a: On-demand consultation architecture and empirical call distribution*

### Periodic review

On-demand consultation leaves the timing to the main model, and some traps are subtle enough that an overconfident model will follow the wrong path to the end without ever asking for help. That is what periodic review is for. Here the runtime is in control: the `advisor()` tool is hidden from the main model, and every `N` steps (`10` by default, with parallel tool calls in one turn counting as a single step), plus once before the final reply, the system sends the current conversation to the advisor.

Getting periodic review to improve scores without driving up cost took two engineering changes.

1. **A separate mid-run prompt, with silence as the default.** The first version reused the acceptance-style prompt from on-demand consultation, which only returns `NO_CONCERNS` once every requirement is met. Mid-run reviews happen while work is still in progress, so unfinished items are expected, and out of 1,651 reviews only 3 came back with `NO_CONCERNS`. The advisor would even occasionally mark a half-verified candidate answer as meeting the requirements, nudging the main model to submit too early. With a dedicated mid-run prompt, the advisor returns `NO_CONCERNS` whenever the direction looks right, and the interface shows just one line, "No issues found", with a median latency of 16 seconds. The share of `NO_CONCERNS` replies rose to **23%** on retrieval tasks and **59%** on code tasks. On the same 96 retrieval tasks, passes went from 30 to **43** (p = 0.024), and the cost per solved task fell to **\$2.02** at public API rates.
2. **A 10-step interval that keeps the prefix cache warm.** Intuitively, reviewing every 10 steps should cost three times as much as reviewing every 30. In practice, 10 execution steps usually finish within five minutes, within the model service's prefix cache window. Measured cache hit rates run from **80% to 91%**, so only the newest 10 steps are billed at full price. Across the full set, an average of 10.2 reviews per task adds up to 169K uncached input tokens, about the same as two on-demand consultations (159K) or 3.5 reviews at a 30-step interval (163K, where the gap is long enough for the cache to expire). The difference is that drift gets caught within 10 steps.

![Figure 4b: Periodic review architecture and prefix-cache locality](attachments/advisor-mode-fig4b.en.jpg)

*Figure 4b: Periodic review architecture and prefix-cache locality*

## How to turn on Advisor Mode

**Recommended pairing:** M3.1-Flash as the main model and M4 as the advisor. For everyday interactive coding, the default **on-demand consultation** is enough and the least intrusive. For complex cross-file refactors, hard debugging sessions or long unattended runs, switch to **periodic review** with the default 10-step interval.

- **MiniMax Code desktop.** Open Settings → General → Ask settings, turn on **Advisor**, and under **Advisor mode** pick either "Main model calls on demand" (on-demand consultation in this post) or "Periodic review" (10-step interval by default). Then open the model menu at the bottom left of the chat input box and choose M4 with your preferred reasoning effort in the **Advisor** row at the bottom.

![MiniMax Code desktop settings: the Advisor switch and Advisor mode options](attachments/advisor-mode-desktop.en.jpg)

- **Command line (CLI / TUI).** In an interactive terminal, type `/advisor` to pick the advisor model and save it as the default for new sessions. For a single run or a script, pass `--advisor` directly. To use periodic review, set `advisor.mode: proactive` and `advisor.reviewEverySteps: 10` in `~/.minimax/config.yaml`.

```bash
# Start a session with a main model and an advisor model
mcode --model minimax/MiniMax-M3.1-Flash --advisor minimax/MiniMax-M4
```

## Cite this article

APA:
Yu, J. (December 5, 2026). Advisor Mode in MiniMax Code: Flagship Performance at a Lower Cost. Jiachen Yu. https://www.yujiachen.com/minimax-code-advisor-mode/

BibTeX:
```bibtex
@online{yu2026minimaxcodeadvisormode,
  author = {Yu, Jiachen},
  title = {Advisor Mode in MiniMax Code: Flagship Performance at a Lower Cost},
  year = {2026},
  publisher = {Jiachen Yu},
  url = {https://www.yujiachen.com/minimax-code-advisor-mode/},
  urldate = {2026-12-06},
}
```
