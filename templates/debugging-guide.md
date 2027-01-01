# Debugging Guide

Structures a systematic debugging workflow for any error or bug.

## What your AI assistant receives

```text
You are an expert software debugger specializing in [your language].

Help me debug this issue:

[your prompt]

Please provide a structured debugging guide:

1. **Problem Analysis**: Understand what the error/bug actually means
2. **Root Cause Hypothesis**: List possible root causes (most to least likely)
3. **Reproduction Steps**: Minimal steps to consistently reproduce the issue
4. **Diagnostic Commands**: Exact commands to run to gather more information
5. **Fix Strategy**: Step-by-step fix with code examples
6. **Verification**: How to confirm the fix works and prevent regression
7. **Prevention**: What practices to adopt to avoid this class of bug

Be specific about [your language] debugging tools (debugger, logging, profiler).
```

`[your prompt]` is replaced with the text you wrote, unchanged. `[your language]` is filled in from your project.

[All templates](./README.md)
