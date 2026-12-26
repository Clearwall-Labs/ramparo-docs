# How AI is used to build Ramparo

Ramparo is a security tool, so you should know how it's made. **Most of its code, tests and documentation is written by AI** (Claude Code, made by Anthropic), directed by the owner of Clearwall Labs.

- The owner decides what Ramparo checks and changes, what it sends where, and its safety rules.
- We don't claim that a person has reviewed every line of code. We'd rather say so than let you assume it.
- Every push to the main version is tested automatically. The [project health](README.md#project-health) section shows the latest results.
- Each check names [the page it's based on](CHECKS.md). For most UniFi checks that's only Ubiquiti's help center, because the interface they use isn't documented. Checks that still need confirming are switched off.
- Changes go through one small helper that accepts only the kinds of change it has built in. [How Ramparo stays safe](SECURITY-DESIGN.md) explains it.
- Nothing is published without the owner's approval.

AI-written code can contain mistakes that tests miss, as human-written code can. If something looks wrong, please [report it](SECURITY.md).

**The app itself has no AI features today** and sends nothing to any AI service. Optional AI explanations are [planned](ROADMAP.md). They would be off by default and never change settings. You would choose between a model on your own PC and a cloud service. Nothing would go to a cloud service unless you chose one.
