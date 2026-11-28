# 🛰️ Kepler 2.0

**What if a research desk could plan its own day, challenge its own results and learn from its misses?**

> 🔒 **Due to security reasons, I can't show the code here.**
> What follows is a high-level view of the system and the thinking behind it.

## 📌 Overview
Kepler 2.0 is a local-first research workstation for quantitative research.
A team of software agents, some helped by language models, moves ideas from
a first hypothesis to a reviewed result. A person makes the final call.

It is built to do more than run experiments. It decides what deserves one,
questions what comes back and carries the lesson into the next round.

## 🎯 The problem
- Ideas are easy to produce, but testing capacity is limited
- A strong result can be luck
- A "new" idea can repeat an old one
- Lessons get lost when nobody writes them down

## 🧭 Architecture
_Illustrative dummy architecture_

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#0f172a','primaryBorderColor':'#94a3b8','lineColor':'#64748b','titleColor':'#0f172a'}}}%%
flowchart TB
    subgraph X["1. Experience"]
        direction LR
        D[Dashboard] ~~~ CR[Control Room] ~~~ R[Reports]
    end
    subgraph C["2. Coordination"]
        direction LR
        S[Scheduler] ~~~ Q[Task Queue] ~~~ B[Budget Guard]
    end
    subgraph A["3. Agent loop"]
        direction LR
        P[Plan] --> G[Generate] --> T[Test] --> V[Review] --> L[Learn]
        V -- improve --> T
    end
    subgraph F["4. Foundation"]
        direction LR
        M[Language Models] ~~~ ST[Local Storage] ~~~ E[External Services]
    end
    X <--> C
    C <--> A
    A <--> F
    style X fill:#eff6ff,stroke:#60a5fa,color:#0f172a
    style C fill:#f5f3ff,stroke:#a78bfa,color:#0f172a
    style A fill:#ecfdf5,stroke:#34d399,color:#0f172a
    style F fill:#f1f5f9,stroke:#94a3b8,color:#0f172a
```

| Layer | Responsibility |
|---|---|
| **Experience** | Shows today's work, live agent activity and past lessons |
| **Coordination** | Schedules tasks, tracks progress and enforces limits |
| **Agent loop** | Plans, generates, tests, reviews, improves and learns |
| **Foundation** | Language models, local storage and outside services |

## 🤖 The agent loop
**Plan.** Looks at what has been done and decides where effort should go next.

**Generate.** Proposes candidates, each with a starting reason, so an idea can be questioned later.

**Test.** Queues experiments, follows them to completion and keeps within set limits.

**Review.** Questions each result: is it reliable, is it new, and is it worth keeping?

**Improve.** Takes results that come close and tries to rescue them, with a limit on attempts.

**Learn.** Writes down what worked and what did not, for the next round to use.

## ☀️ A day in the system
1. **Take stock:** see what is already done, waiting or running
2. **Choose a direction:** pick where effort is most useful
3. **Run experiments:** keep work moving without someone at the keyboard
4. **Follow up:** give promising near misses another chance
5. **Judge:** sort what is ready, what needs more checking and what should be dropped
6. **Write it down:** turn the day's results into lessons

## 🔄 Journey of one idea
```mermaid
flowchart LR
    A[Idea] --> B{Worth testing?}
    B -- No --> L[Record lesson]
    B -- Yes --> C[Experiment]
    C --> D{Review}
    D -- Close --> E[Improve]
    E --> C
    D -- Weak --> L
    D -- Strong --> F[Person decides]
    F --> L
    L -. informs .-> A
```

## ⚖️ How a result is treated
| Outcome | What happens next |
|---|---|
| **Ready** | Goes to a person for the final decision |
| **Needs checking** | More evidence is gathered first |
| **Close** | Sent for improvement, with limited attempts |
| **Rejected** | Dropped, and the lesson is kept |

## 🧠 Where language models fit
Language models help with creative work, such as proposing ideas and rewriting near misses.
Their output is not trusted by default: it is tested and reviewed like any other idea.

## 🤝 Design tensions
| Tension | Approach |
|---|---|
| **Autonomy vs control** | Agents do the routine work, a person makes the final call |
| **Exploring vs repeating success** | Try new directions while building on what has worked |
| **Speed vs trust** | Check early, and review before accepting |
| **Persistence vs waste** | Retry near misses, but know when to stop |

## 🧱 Design principles
| Principle | Meaning |
|---|---|
| **Doubt good news** | A strong result has to survive review |
| **Spend carefully** | Weak directions should stop early |
| **Close the loop** | Outcomes shape what is tried next |
| **Stay visible** | Agent activity can be watched, not guessed |
| **Keep it local** | Research history stays on the user's machine, apart from calls to outside services |

## 🛡️ Reliability and safety
- Long-running work is tracked until it finishes
- Lost or unclear requests are checked before being sent again
- Usage limits are enforced before work is sent out
- Access keys are stored encrypted
- Interrupted or stalled work is handled instead of being left waiting

## 🔐 Not on this page
- How the quality gates decide
- How the planner picks its next target
- How the learning loop changes what happens next
- What broke along the way, and how it was fixed
