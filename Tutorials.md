# Tutorials

Hands-on guides that walk through building real applications with ALP. Each tutorial includes a standalone script you can run immediately, a TOML recipe for configuration, and a detailed walkthrough of the concepts involved.

> **Before you begin**
>
> All tutorials assume ALP is installed and an inference engine is running. If you have not completed setup yet, start with the [Quick Start guide](https://github.com/devsolux/alp/wiki/Getting-Started-Quickstart).


-  **Deep Research Assistant**

    ---

    Multi-source research with a memory-augmented orchestrator agent. Searches the web, stores findings across turns, cross-references sources, and produces a cited report.

    [Get started](https://github.com/devsolux/alp/wiki/Tutorials-Deep-Research)

-  **Scheduled Personal Ops**

    ---

    Autonomous agents on cron schedules for recurring personal tasks — morning news digests, weekly code reviews, and gym schedule checks.

    [Get started](https://github.com/devsolux/alp/wiki/Tutorials-Scheduled-Ops)

-  **Messaging Hub**

    ---

    Smart inbox assistant that triages messages by priority, drafts context-aware replies, and produces end-of-day summaries across Slack, WhatsApp, and other channels.

    [Get started](https://github.com/devsolux/alp/wiki/Tutorials-Messaging-Hub)

-  **Code Companion**

    ---

    Code review, debugging, and test generation using a ReAct agent that reads source files, runs commands, and reasons step by step before producing structured output.

    [Get started](https://github.com/devsolux/alp/wiki/Tutorials-Code-Companion)

-  **Skills Workflow**

    ---

    Install skills from Hermes Agent, use them with a local agent, discover patterns from traces, optimize with DSPy, and benchmark the impact — the complete skills lifecycle.

    [Get started](https://github.com/devsolux/alp/wiki/Tutorials-Skills-Workflow)


## What You Will Learn

Each tutorial demonstrates a different combination of ALP primitives working together:

| Tutorial | Agent | Key Primitives |
|---|---|---|
| Deep Research | `orchestrator` | Engine, Agents, Tools (web + memory), Recipes |
| Scheduled Ops | `orchestrator`, `native_react` | Agents, Tools, Scheduler |
| Messaging Hub | `orchestrator` | Agents, Tools (memory), Channels |
| Code Companion | `native_react` | Agents, Tools (git + file + shell) |

## Estimated Time

Each tutorial takes approximately 15-30 minutes to complete end-to-end, including setup and running the scripts. The TOML configuration sections and customization tips are optional reading for when you adapt the pattern to your own use case.
