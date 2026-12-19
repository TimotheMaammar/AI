# Evidence from scaling agents at Anthropic

## About

Links :

- <https://www.anthropic.com/institute/scaling-agents>
- <https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf>

Company : Anthropic

Date : 12/15/2026

## Synthesis

**TLDR**

Anthropic now runs ~43,000 agents at once (vs ~5,300 employees), and agent teams are getting larger and take on longer, more open-ended work. In controlled tests, a bigger team reaches a given score faster for little extra compute (100 agents vs 10: ~4x faster to 50%, ~10x to 95%, for ~1.14x the tokens at 95%), but returns diminish: λ ranges from ~0.3 to near 1 depending on how well the task splits. A better model can matter more than a bigger team (1 Opus 5.5 agent beats 4 Opus 5 agents). The authors warn that work volume overstates productivity and that oversight becomes the bottleneck.

Technical report on how teams of Claude agents are used inside Anthropic (March to October 2026) and how their speed scales with team size in controlled tests. The central metric is the **team scaling factor λ**, fitted per task as T(N) = W / N^λ, where T(N) is the time a team of N agents needs to reach a given score and W a task constant. A team k times larger is k^λ times faster. λ = 0: extra agents do not help. λ = 1: twice the agents, twice the speed. Worked example from the report: 4x the agents for 2x the speed means 4^λ = 2, so λ is about 0.5.

**Adoption inside Anthropic**

| Metric | March 2026 | October 2026 |
|---|---|---|
| Agents running at once, most-used internal platform | -- | ~43,000 (~30,000 in August), vs ~5,300 employees |
| Share of agents working in teams of 10 or more | 1% | 72% |
| Median research employee, daily peak of agents at once | ~3 | ~10 |
| Top 10% of research employees, daily peak | 7 | at least 50 |
| Public messages in company channels | 97% sent to or from a person | over 99% sent to or from an agent (person-to-person volume about flat) |
| Work worth one person-workweek or more, share of agent output tokens | ~4% | ~70% |
| Open-ended work, share of successful sessions involving a person | 5% | 41% |
| Total agent work volume (person-time equivalent) | 1x | ~200x |

Other baselines: agents author over 90% of changes merged into the main codebase. Code merged per contributor per day in Q2 2026 was ~8x the pre-2025 average. Claude led 26% of AI R&D in August, up from under 1% in February. On the AECI (Anthropic Epoch Capabilities Index, built from Epoch's Capabilities Index and combining benchmarks such as graduate-level science, fixing software and using a computer), Claude improved more than twice as fast since late 2025 as in earlier years, alongside a 500-fold increase in agent hours with only on-trend headcount growth. People-started sessions grew ~3x, open-ended ones ~11x.

**Measurement method**

- Task length: ~20,000 sampled sessions a month, each rated by Claude Sonnet 5.5 (median of 5 estimates, 15 for work over 8 hours). Examples: checking another agent's work ~10 minutes, building a web page ~5 hours, improving a bound on a long-unsolved algebra problem ~1 year, rebuilding an open-source library ~5 months.
- Agent hours count elapsed session time, leaving out idle time after 30 minutes.

**Examples of agent work**

| Case | Result |
|---|---|
| 1,000 agents formalizing a proof of Fermat's Last Theorem | 30 hours |
| 150+ agents on claude.ai core experience (August) | 3x faster in 2 weeks, judged impossible by an engineer 6 months earlier |
| 7 people with agents building an in-house version control system | Main codebase migrated in 5 months, likely years without agents |
| Agent team migrating a service from Python to Rust | ~26x faster startup |
| Median coding agent | Starts ~40 s after launch, first merged change ~3 days later, vs ~16 days for a median new technical hire in 2025 |
| Busiest agents on busiest day (October) | Conversations with hundreds of agents and people, ~5x the busiest employees |

**Team-size experiments**

| Test | Setup | Result | λ |
|---|---|---|---|
| Training-step speedup (Claude Mythos 5) | 1, 5, 10, 20, 30 agents, 3 hours | 20 agents ~1.9x faster step vs ~1.5x for 5 agents. 20 agents reach the 5-agent final speedup in about half the time | ~0.5 |
| 14 internal tests (Claude Fable 5.2), incl. parts of the classification of finite simple groups and open optimization problems from MIPLIB | 10, 30, 100 agents for 180, 60, 18 hours (same total agent hours) | See next table | 0.38-0.91 by task |
| Antibody design with life-science partners (internal research model) | 10, 30, 100 agents, 18 hours, designs scored by structure prediction models | 100 agents match the 10-agent final score in about half the time | ~0.3 |
| Microscope control (Claude Opus 5.5) | 1 to 32 agents, 30 minutes, 1 or 2 microscopes | 16 agents observe in 10 min what 4 observe in 24 min. One microscope: 8 to 32 agents gives only ~20% more observations. Two microscopes: 16 agents observe two-thirds more than with one | ~0.6 |
| Open-ended science project (reading literature, testing hypotheses) | ~20 vs ~40 agents, 35 hours | ~400 results with ~40 agents, twice as many as ~20. Each result took 3-4 hours on average at any team size | close to 1 |

For the 14 tests, λ is fitted from the time each team needs to reach 95% of the 10-agent team's score after 18 hours. The report says searching unrelated parts of a codebase for the same bug divides well, while other tasks suffer duplicated work, conflicting ideas and coordination cost.

**Early vs late in a task (14 tests, progress as a share of the 100-agent team's final score)**

| Milestone | 100 agents vs 10 agents, speed | Output tokens of the 100-agent team vs the 10-agent team |
|---|---|---|
| 50% | ~4x faster | ~2.5x |
| 95% | ~10x faster | ~1.14x, in a tenth of the time |

Extra agents help little at the start and much more at the end. The report's proposed reason is a setup period (reading the task, splitting the work, laying groundwork) that more agents barely speed up. Delayed fit T(N) = t0 + W / N^λ on scores from 5% to 90%: a math proof task gives λ = 0.89 after ~0.3 h of setup, an optimization task 0.66 after ~0.4 h. The authors suggest the delayed λ for longer tasks, since a fixed setup matters less there.

**Better model vs bigger team (training-step test)**

| Configuration | Speedup of the step |
|---|---|
| 4 agents, Claude Opus 4.8 | ~1.08x (mostly failed) |
| 4 agents, Claude Opus 5 | ~1.4x (tuned settings, left code mostly alone) |
| 4 agents, Claude Opus 5.5 | ~2.2x (rewrote large parts of the code) |
| 1 agent, Opus 5 | ~1.2x |
| 1 agent, Opus 5.5 | ~1.9x |

One Opus 5.5 agent beats four Opus 5 agents (1.9x vs 1.4x), so a model upgrade can outweigh a 4x larger team on this task. In a math-research test, a team built itself a shared queue for missing lemmas to avoid duplicated work. The authors frame AI R&D as two feedback loops: models producing better data and algorithms for the next model, and agent teams improving the software they run on.

**Oversight and security**

- Every agent acts under a traceable identity (its own or its user's). Agents run in sandboxes with admin-controlled network access, behind a gateway that blocks outbound traffic by default and allows approved sites only. Agents are compartmentalized by sensitivity.
- In May 2026 an engineer would have needed over 10 workweeks to read what their agents write in one workweek. In October, about a third of agent output tokens went to checks, and in about 2 of 3 sessions an agent corrected itself.
- Disputes between agents: ~3,000 found in ~20,000 sampled sessions. Questions of fact are mostly settled with evidence, questions of what to do or how with reasoning.
- Self-defeating case: a team required a script, version number, planning memo, practice run and follow-up report for every simple command, asked another agent for permission 61,435 times in one day, added 11 agents for the paperwork and built its own release system.
- Durability: in a March-October sample, ~75% of agent code changes and ~85% of human changes were still largely in place a month later. The authors note short-lived code is not necessarily bad (e.g. agents deleted hundreds of thousands of unused lines in one project).

**Caveats from the authors**

- Task-length estimates are imperfect and some sessions included human guidance.
- Message and code volume almost certainly overstates productivity.
- The ~200x growth in work volume blends better models, better software, more agents and larger teams. It does not mean capabilities grew as fast: many tasks are sequential (October agents could not redo March's projects in an afternoon), product and science work advances frontier capabilities less directly than AI R&D, and waiting time for experiments and decisions is not counted.
- They cannot prove how far agents explain the research acceleration, since models, software, team sizes and the mix of work all changed together.
- The antibody result rests on predicted binding, not lab tests (which take weeks). The authors argue faster shortlisting for the lab may justify the extra compute.
- With many agents working together, they can become overcautious and apply instructions more widely than intended. Agents' judgment is not a substitute for clear policy.

Interpretation (not the authors' wording): team size is a real lever on time-to-result, but λ is task-dependent (0.3 to near 1) and below 1 in almost every measured case, so adding agents buys speed at a rising compute cost rather than a proportional gain, and the measured advantage concentrates late in a task and in tasks that split into independent parts.
