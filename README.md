# ThoughtTap

**Better prompts for ChatGPT, Claude, Gemini and Copilot, without leaving VS Code.**

Select a rough prompt and ThoughtTap adds what the AI needs to know: facts about your project and what a good answer should cover. Your own words stay exactly as you wrote them.

Free, with no account. It runs on your computer.

[**Install from the VS Code Marketplace**](https://marketplace.visualstudio.com/items?itemName=ntanwir.thoughttap) · [Website](https://v0-thought-tap.vercel.app) · [What's new](https://marketplace.visualstudio.com/items/ntanwir.thoughttap/changelog)

## Example

You write:

```
Add an endpoint that lets users reset their password
```

In an Express project, ThoughtTap gives you:

```
Add an endpoint that lets users reset their password

**Project:**
- Programming language: JavaScript/TypeScript
- Frameworks: Express.js
- Tests live in tests/
- Runs in Docker

**Please:**
- Specify methods, paths, request and response formats, and status codes
- Validate input and define error responses
- Say how authentication and authorization apply
```

![The ThoughtTap panel in VS Code, with a prompt, three strategies and the improved prompt](https://v0-thought-tap.vercel.app/panel.webp)

## Install

In VS Code, open **Extensions**, search for **ThoughtTap** and choose **Install**. Or run:

```bash
code --install-extension ntanwir.thoughttap
```

## How to use it

1. Select a prompt in any file.
2. Press `Ctrl+Alt+O` (`Cmd+Alt+O` on a Mac).
3. The improved prompt opens beside it. Choose **Copy** and paste it into your AI assistant.

You can also right-click the selection and choose **ThoughtTap**, or write prompts in the panel.

| To do this | Windows and Linux | Mac |
| --- | --- | --- |
| Optimize the selection | `Ctrl+Alt+O` | `Cmd+Alt+O` |
| Open the panel | `Ctrl+Alt+T` | `Cmd+Alt+T` |
| See every command | `Ctrl+Shift+A` | `Cmd+Shift+A` |

## Strategies

| Strategy | What it adds |
| --- | --- |
| Light | Facts about your project |
| Balanced (default) | Also asks for what a good answer should cover |
| Aggressive | Also adds checklists for topics you mention, such as security or Docker. If you set up AI, it rewrites the prompt instead |

## Templates

[29 templates](./templates/README.md) cover code generation, debugging, reviews, tests, documentation, refactoring, architecture and DevOps. Choose one in the panel, or run **ThoughtTap: Optimize with Template**.

## Custom rules

Find and replace text in every prompt. For example, turn `\bTS\b` into `TypeScript`. Run **ThoughtTap: Create Custom Rule**. You can have as many as you like, and share them by exporting to a file.

## AI rewriting (optional)

ThoughtTap works without AI. If you have an OpenAI API key, run **ThoughtTap: Set Up AI** and choose a model. The Aggressive strategy will then rewrite your prompt with AI. OpenAI bills you directly.

## Privacy

- Your prompts stay on your computer, unless you set up AI and use the Aggressive strategy. Then your prompt, language and frameworks are sent directly to OpenAI.
- Project facts come from file names and files such as `package.json`. ThoughtTap does not read your source code.
- There is no tracking, and ThoughtTap has no server.
- Your OpenAI key is kept in VS Code's encrypted storage.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| `thoughttap.strategy` | `balanced` | The strategy to use |
| `thoughttap.contextAnalysis.enabled` | `true` | Add facts about your project |
| `thoughttap.ai.model` | empty | OpenAI model for the Aggressive strategy |
| `thoughttap.tokenBudget.maxTokens` | `10000` | Prompt length limit, in tokens (an estimate, about 4 characters each) |
| `thoughttap.tokenBudget.warningThreshold` | `80` | Warn at this percentage of the limit |
| `thoughttap.tokenBudget.enforced` | `false` | Refuse prompts over the limit |

## Problems

- **"There was nothing to add":** Light only adds project facts, so open a project folder or use Balanced.
- **The project details look wrong:** run **ThoughtTap: Show Project Details** to read the project again.
- **A shortcut does nothing:** another extension may use it. Change it in **Preferences: Open Keyboard Shortcuts**.

For anything else, [open an issue](https://github.com/ntanwir10/ThoughtTap/issues).

## About this repository

This is the place for documentation, bug reports and ideas. It does not hold the extension's source code.

- **Found a bug, or have an idea?** [Open an issue](https://github.com/ntanwir10/ThoughtTap/issues). For a bug, add your ThoughtTap and VS Code versions and the prompt you used.
- **Had a Pro subscription?** There is no paid plan any more. Everything became free in version 1.4.0.

## License

[MIT](./LICENSE)
