# Awesome AI Coding Tools

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

Find AI tools for working on real codebases, from tracing an unfamiliar function to fixing a failing build. Each entry links to the project or its official documentation.

⭐ **Found this list useful?** Star the repository to support its continued maintenance and easily find it again.

> **Sponsor this directory** · [Ask about the top placement](https://github.com/stackindex/awesome-ai-coding-tools/issues/new?template=sponsorship.yml) (public inquiry). Paid placements carry an **Ad** label. [Sponsorship policy](CONTRIBUTING.md#sponsorship)

## Find a tool

| I want to… | Browse |
| --- | --- |
| Choose an editor with built-in AI features | [IDEs & Editors](#ides--editors) |
| Get suggestions inside an existing editor or notebook | [Editor Assistants & Autocomplete](#editor-assistants--autocomplete) |
| Edit a local checkout from the command line | [Terminal Agents](#terminal-agents) |
| Delegate an issue and come back to a pull request | [Background Coding Agents](#background-coding-agents) |
| Trace a call or find where a feature lives | [Codebase Exploration](#codebase-exploration) |
| Split changes and write commit messages | [Git & Commits](#git--commits) |
| Catch problems before merging a pull request | [Code Review](#code-review) |
| Create unit, API or browser tests | [Test Generation](#test-generation) |
| Investigate failing builds and production errors | [Debugging & Fixes](#debugging--fixes) |
| Plan or apply changes across a legacy codebase | [Migrations & Upgrades](#migrations--upgrades) |
| Keep diagrams, guides and API references in sync with code | [Documentation](#documentation) |

Tools appear once, alphabetically within their main workflow. [How we select tools](CONTRIBUTING.md#selection-criteria) · [Suggest a tool](https://github.com/stackindex/awesome-ai-coding-tools/issues/new?template=suggest-a-tool.md)

## IDEs & Editors

- [Cursor](https://cursor.com/en-US/tab) - Predicts multi-line edits and jumps between files based on your recent changes.
- [Devin Desktop](https://devin.ai/desktop) - Formerly Windsurf, this editor lets you delegate work to local and cloud agents and review their changes.
- [Kiro](https://kiro.dev/docs/getting-started/first-project/) - Turns a feature request into requirements, a technical design, and a checklist of implementation tasks.
- [Visual Studio Code](https://code.visualstudio.com/docs/agents/run/worktrees) - Runs coding agents in separate Git worktrees so their edits stay isolated from your working files.
- [Xcode](https://developer.apple.com/xcode/) - Lets Apple platform developers use coding agents from multiple providers inside the IDE.
- [Zed](https://zed.dev/docs/ai/edit-prediction) - Predicts edits as you type using Zed’s own model or a provider you choose.

## Editor Assistants & Autocomplete

- [avante.nvim](https://github.com/avante-corp/avante.nvim) - Shows suggested edits inside Neovim and lets you apply them to your source files.
- [Cline](https://cline.bot/install) - Lets you approve individual file changes and terminal commands proposed by an agent in VS Code.
- [CodeCompanion.nvim](https://github.com/olimorris/codecompanion.nvim) - Connects Neovim buffers to chat models and external coding agents such as Claude Code and Codex.
- [Databricks Genie Code](https://docs.databricks.com/aws/en/notebooks/code-assistant) - Generates Python and SQL from prompts directly in Databricks notebook cells.
- [Gemini in Android Studio](https://developer.android.com/studio/gemini/generate-compose-previews) - Generates Jetpack Compose preview code and shows a diff for review.
- [GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/copilot-for-common-tasks/get-ide-code-suggestions) - Suggests code inline and predicts the location of your next edit in supported IDEs.
- [gptel](https://github.com/karthink/gptel) - Rewrites or refactors selected code in an Emacs buffer using a model you choose.
- [JetBrains AI Assistant](https://www.jetbrains.com/help/ai-assistant/code-completion.html) - Uses project context to complete lines or entire functions in JetBrains IDEs.
- [Posit Assistant](https://positron.posit.co/assistant) - Uses loaded data, plots, and console history to help write data analysis code in Positron.
- [Tabnine](https://docs.tabnine.com/main/getting-started/code-completion) - Suggests multi-line completions from comments and surrounding code in editors including Eclipse.

## Terminal Agents

- [Aider](https://aider.chat/) - Maps a repository for context and can commit its edits automatically in Git.
- [Amp](https://ampcode.com/docs/cli) - Runs coding sessions locally or on a connected runner from the same terminal interface.
- [Claude Code](https://code.claude.com/docs/en/overview) - Edits multiple files, runs tests and can open a pull request from the terminal.
- [Crush](https://github.com/charmbracelet/crush) - Uses language servers for code context and lets you switch models without restarting a session.
- [Factory Droid CLI](https://docs.factory.com/droid-cli/quickstart) - Reads project files and can wait for you to review a proposed change before editing.
- [Google Antigravity CLI](https://antigravity.google/docs/cli/reference/) - Explores a codebase, drafts an implementation plan and shows changes in an interactive diff viewer.
- [goose](https://github.com/aaif-goose/goose) - Edits and tests code from the command line with hosted models or models loaded directly on your machine.
- [JetBrains Junie CLI](https://github.com/JetBrains/junie) - Takes bug fixes and feature requests from the terminal or a CI pipeline.
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code) - Searches project files, edits code and uses shell output to decide what to try next.
- [mini-SWE-agent](https://mini-swe-agent.com/latest/) - Works on coding tasks through Bash commands in a local checkout or a container.
- [Mistral Vibe](https://github.com/mistralai/mistral-vibe) - Reads and edits project files and asks for confirmation before running actions it considers risky.
- [OpenAI Codex CLI](https://github.com/openai/codex) - Inspects a local checkout, edits files and shows commands and diffs as it works.
- [OpenCode](https://opencode.ai/docs/) - Switches between a planning agent with restricted editing permissions and a build agent that implements changes.
- [Pi](https://pi.dev/) - Lets you branch a coding session from an earlier message to explore a different approach.
- [Qwen Code](https://github.com/QwenLM/qwen-code) - Delegates coding tasks to subagents and supports both local models and hosted APIs.

## Background Coding Agents

- [Devin Cloud](https://docs.devin.ai/get-started/first-run) - Plans changes against a selected repository, then writes code, runs commands and opens a pull request.
- [GitLab Duo Developer Flow](https://docs.gitlab.com/user/project/merge_requests/developer/) - Turns a GitLab issue into a draft merge request and revises the changes in response to review comments.
- [OpenHands](https://docs.openhands.dev/overview/introduction) - Runs coding agents on a schedule or in response to events in hosted or self-managed workspaces.
- [Orkas](https://github.com/Orkas-AI/Orkas) - Delegates coding tasks to installed local CLI agents such as Claude Code or Codex and keeps their work in the desktop project for review.
- [Tembo](https://www.tembo.io/) - Runs coding agents in separate cloud machines and turns requests from Slack or GitHub into pull requests.
- [Warp Cloud Agents](https://docs.warp.dev/platform/) - Investigates failed builds and reviews pull requests on Warp infrastructure or your own machines.

## Codebase Exploration

- [DeepWiki-Open](https://github.com/AsyncFuncAI/deepwiki-open) - Generates a wiki from GitHub, GitLab or Bitbucket repositories on your own infrastructure.
- [GitDiagram](https://github.com/ahmedkhaleel2004/gitdiagram) - Turns a GitHub repository into an interactive diagram of its architecture.
- [GitNexus](https://github.com/nxpatterns/gitnexus) - Maps symbols and execution paths so you can ask which parts of a program depend on a function.
- [grepai](https://github.com/yoanbernabeu/grepai) - Finds code by meaning and traces calls between functions using a local index.
- [Sourcegraph Deep Search](https://sourcegraph.com/docs/deep-search) - Investigates questions across repositories and cites matching files for teams on Sourcegraph enterprise plans.

## Git & Commits

- [GitButler](https://docs.gitbutler.com/features/branch-management/commits) - Drafts a commit message from the diff while you organize changes into commits.
- [GitLens](https://help.gitkraken.com/gitlens/gl-gk-ai/) - Groups working tree changes into separate commits and explains diffs inside VS Code.
- [Lumen](https://github.com/jnsahaj/lumen) - Pairs a side-by-side terminal diff viewer with generated change summaries and commit messages.
- [OpenCommit](https://github.com/di-sukharev/opencommit) - Drafts commit messages from staged changes through a CLI or a Git hook.
- [Tower](https://www.git-tower.com/help/guides/working-copy/committing-with-ai/mac) - Generates and rephrases commit messages in Tower for Mac using configurable writing presets.

## Code Review

- [Augment Code Review](https://docs.augmentcode.com/codereview/overview) - Reviews GitHub pull requests automatically or on demand using repository-specific guidelines.
- [Bito AI Code Review Agent](https://docs.bito.ai/ai-code-reviews-in-git/overview) - Posts suggested fixes as review comments on GitHub, GitLab and Bitbucket.
- [Bugbot by Cursor](https://cursor.com/en-US/bugbot) - Flags bugs on GitHub pull requests and offers fixes in Cursor or through a background agent.
- [CodeAnt AI](https://docs.codeant.ai/pull_request/customize/rules) - Applies custom review rules to pull requests based on the repository and file path.
- [CodeRabbit](https://www.coderabbit.ai/) - Reviews pull requests and suggests patches that developers can apply directly.
- [Graphite AI Reviews](https://graphite.com/features/ai-reviews) - Checks pull requests for bugs and violations of team-defined rules.
- [Greptile](https://www.greptile.com/docs/introduction) - Uses a graph of functions, classes and dependencies to assess how pull requests affect other code.
- [Qodo](https://docs.qodo.ai/) - Applies shared engineering rules when reviewing pull requests across a team’s repositories.
- [Sourcery](https://docs.sourcery.ai/reviews/) - Posts a file-by-file review guide, a risk summary and inline fixes on pull requests.

## Test Generation

- [Diffblue Cover](https://cover-docs.diffblue.com/get-started/what-is-diffblue-cover) - Uses reinforcement learning to write Java unit tests for Java and Kotlin projects.
- [Katalon Studio](https://docs.katalon.com/katalon-studio/create-test-cases/create-test-case-overview) - Generates test cases from plain-language prompts for use in Katalon Studio.
- [Keploy](https://keploy.io/docs/keploy-explained/supported-languages/) - Generates Go unit tests and keeps the ones that pass and increase code coverage.
- [mabl](https://www.mabl.com/) - Turns a description of a user flow into a browser test and checks that it runs.
- [Meticulous](https://www.meticulous.ai/) - Builds visual regression tests from recorded browser sessions and reports changes on pull requests.
- [Momentic](https://momentic.ai/) - Creates and repairs end-to-end tests for web and mobile apps as interfaces change.
- [Playwright Test Agents](https://playwright.dev/docs/test-agents) - Explore an app, draft a Markdown test plan and turn it into executable Playwright tests.
- [Postman Agent Mode](https://learning.postman.com/docs/tests-and-scripts/write-scripts/test-scripts/) - Generates post-response scripts that check API responses against plain-language requirements.
- [Symflower](https://docs.symflower.com/docs/configuration/vs-code/) - Uses a configured language model to generate tests for a function or file in VS Code.
- [Testim Copilot Coding Assistant](https://docs.tricentis.com/testim/content/advanced-editing/coding-assistant.htm) - Generates JavaScript for custom test actions, wait conditions and validation steps.
- [Testkube AI](https://docs.testkube.io/articles/testkube-ai-overview) - Writes tests from plain-language instructions and runs them in an isolated sandbox.

## Debugging & Fixes

- [Datadog Bits Code](https://docs.datadoghq.com/bits_ai/bits_code/) - Uses monitoring data to propose fixes in pull requests and revises them using CI logs and developer feedback.
- [Gitar](https://www.sonarsource.com/products/gitar/) - Distinguishes flaky tests from code failures and checks proposed fixes against your CI pipeline.
- [Sentry Seer](https://sentry.io/product/seer/) - Investigates production exceptions, identifies likely causes and proposes code changes for review.
- [SonarQube AI CodeFix](https://docs.sonarsource.com/sonarqube-cloud/managing-your-projects/administering-your-projects/ai-features/enable-ai-codefix) - Suggests code changes for eligible issues reported by SonarQube Cloud when an administrator enables the feature.

## Migrations & Upgrades

- [AWS Transform custom](https://docs.aws.amazon.com/transform/latest/userguide/custom.html) - Applies repeatable migration instructions across projects for changes such as upgrading JUnit or switching Java APIs.
- [Codemod](https://codemod.com/) - Combines coding agents with repeatable source transformations to roll out a migration across repositories.
- [Google Cloud Modernization Hub](https://docs.cloud.google.com/modernize/hub/app-modernization-assessment) - Analyzes application code with Gemini to identify migration work before a platform upgrade.
- [IBM watsonx Code Assistant for Z](https://www.ibm.com/docs/en/watsonx/watsonx-code-assistant-4z/2.x?topic=transform-transforming-cobol-pli-programs-java-using-watsonx-code-assistant-z-chat-extension) - Translates selected COBOL or PL/I programs into Java through an IDE chat extension.
- [Konveyor AI](https://github.com/konveyor/kai) - Uses static analysis findings to guide edits when migrating application code to a different platform.

## Documentation

- [DocuWriter.ai](https://www.docuwriter.ai/) - Generates architecture notes, API documentation and diagrams from connected repositories.
- [Eraser](https://docs.eraser.io/connecting-git-repositories) - Draws architecture diagrams from a prompt and the contents of a connected Git repository.
- [Fern Clerk](https://buildwithfern.com/learn/docs/ai-features/fern-clerk) - Reads source repositories and proposes documentation changes in a separate docs repository.
- [GitBook Agent](https://www.gitbook.com/features/ai/gitbook-agent) - Uses code context from GitHub issues and pull requests to open documentation change requests.
- [Mintlify Agent](https://www.mintlify.com/docs/agent) - Drafts documentation from prompts or pull requests and submits the edits for review.
- [ReadMe AI Writer](https://docs.readme.com/main/docs/github-ai-writer) - Turns GitHub pull requests or Slack conversations into updates for a ReadMe developer hub.
- [README-AI](https://github.com/eli64s/readme-ai) - Generates a project README from a local directory or remote repository using a command-line tool.

## Contributing

[StackIndex](https://github.com/stackindex) welcomes corrections and new tools. Check the [contribution guidelines](CONTRIBUTING.md) before opening a pull request. We review official sources and check links weekly. Inclusion does not imply hands-on testing or endorsement.

## License

[CC0 1.0](LICENSE)
