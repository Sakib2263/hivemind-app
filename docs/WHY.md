# Why Relvark, and not the tool itself?

You can use Claude Code, Codex, OpenCode or ZCode directly. They are good, and Relvark runs several of them for you. So what does it add?

**In one line:** those tools give you a strong worker. Relvark gives you a team that keeps working when one worker stops, and does not take "done" for an answer.

## The same job, both ways
| What happens | In the tool directly | With Relvark |
|---|---|---|
| **The limit is reached in the middle** | You wait, pay for more, or switch the model yourself | The next AI you have connected takes the job over |
| **The model says "done"** | You check, or the same model checks itself | A test that belongs to the job runs as a normal program. No pass, no "done" |
| **The result is wrong** | You write another message | The model gets one repair with the error. If that fails, another model tries |
| **Which model is right for this?** | You choose, from memory | Relvark looks at which model passed this kind of work before, on your own projects |
| **Small, dull work** | Uses the same plan as the hard work | Goes to free models that do it well. Your paid plan is kept for thinking |
| **Several AI accounts** | One app, one login and one limit page each | One window for chats, jobs, limits and cost |
| **Something is missing on your PC** | You search for the right command | Setup shows it with a button that fixes it |

## What that brought, measured
One person, one Windows PC, 10 to 25 November 2026, from Relvark's own log:

- **49% more finished jobs** than Codex alone, from models that cost nothing.
- **28% of results that looked finished failed their test.** Without the test they would have been found later, by you.
- **12% of the finished jobs had failed at first** and were rescued by another try, mostly with another model.

And the other side: many of those jobs were small, and only about 1 in 5 free coding tries passed. The gain comes from trying at no cost and testing everything, not from free models being as good as paid ones. More, also the bad numbers: [Findings](FINDINGS.md).

## Compared with each one
**OpenCode.** Open source, very many providers, its own free models, a desktop and a phone app, and helpers that can each have their own model. When a limit is hit it tries the same model again; moving to another one needs a plugin that you set up. Relvark uses OpenCode as one of its workers and adds the change of model, the test and the memory of what worked.

**ZCode (Z.ai).** A free desktop app made around the GLM models, with a goal mode that looks after each round whether the goal is reached, helpers and phone control. Best if GLM is your main model. Relvark mixes companies in one job, so the model that checks need not be the model that wrote it.

**Claude Code and Codex.** The strongest at hard work, and in Relvark they stay in the lead. You can also stay in them: press **Connect** in Settings, and they hand small jobs to Relvark and get short results back. That also keeps their own chat shorter.

## Use the tool directly when
- you have one plan and never reach its limit;
- you want to talk through one hard problem with one strong model;
- you need open source, a phone app from the store, or a tool for work: Relvark is free for personal use only;
- you have no way to test the result. Relvark's advantage is the test; without one it is only another way to send a message.

<sub>From the tools' public pages and docs, December 2026. They change quickly. Is something wrong? Open an issue and we fix it.</sub>
