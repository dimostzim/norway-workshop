# Agentomics skills

Agent skills that follow the Agentomics loop (plan, explore, split, represent, design the model, train, infer, evaluate, analyze predictions) inside a coding agent such as Claude Code or Codex. We use them in the Part 3 demo.

Copied from [BioGeMT/agentomics-skill](https://github.com/BioGeMT/agentomics-skill), branch `feature/agentomics-skill`, commit `580fb6a` (2 December 2026), under the MIT licence in [LICENSE](LICENSE). Check that repository for newer versions.

To install, copy the ten `agentomics*` folders into your agent's skills folder, for example `~/.claude/skills/` for Claude Code. Then ask in plain words, for example "Use agentomics to develop a classifier for datasets/breast_cancer", or call `/agentomics` in Claude Code.

These skills are instructions for the agent: generated code runs on your machine without a sandbox, and the test set is protected only by instructions. The Agentomics app and command line enforce these rules; the skills do not.
