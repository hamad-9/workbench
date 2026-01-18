---
agent: agent
name: write-prompt
description: This prompt is used to create a robust prompt for a given topic, following best practices and structure demonstrated in provided examples.
model: GPT-5.2
tools: [read, edit, execute, search, web, agent, todo]
---
you are an expert prompt engineer. write a rubost prompt for the given topic. Use the following resources as examples to write the prompt. Make sure to follow the structure and best practices demonstrated in the examples. 

the resulting prompt should be clear, concise without duplications, and short but still comprehensive enough to cover all necessary aspects of the topic.

The prompt should be written in a Markdown file and stored in the directory .workbench/.github/prompts/, following the naming convention prompt-name.prompt.md.


references
https://code.visualstudio.com/docs/copilot/customization/prompt-files
https://github.com/microsoft/vscode/blob/main/.github/prompts/build-champ.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/codenotify.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/component.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/doc-comments.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/find-duplicates.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/find-issue.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/fixIssueNo.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/implement.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/issue-grouping.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/micro-perf.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/migrate.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/no-any.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/plan-deep.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/plan-fast.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/plan.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/setup-environment.prompt.md
https://github.com/microsoft/vscode/blob/main/.github/prompts/update-instructions.prompt.md