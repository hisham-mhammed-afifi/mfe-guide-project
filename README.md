# MFE Developer Guide

401-topic production guide for NX 22 + Angular 21 MFE platforms. One topic per session, written by Claude Code with web research.

## Setup

```bash
npm install -g @anthropic-ai/claude-code
code mfe-guide-project/
claude
```

## Usage

```
/next
```

That is the only command. Run it each time you want the next topic written. Claude Code finds the lowest-numbered unwritten topic, researches it with 4+ web searches, and writes the guide to the correct folder.

Topic 1 is pre-written as a quality reference. The first `/next` starts on topic 2.

## Structure

```
mfe-guide-project/
├── CLAUDE.md              ← Research process, template, code standards, platform context
├── source/
│   └── topics.md          ← All 401 topics
├── guides/
│   ├── 01-nx-workspace/
│   │   ├── 001-workspace-structure.md   ← Pre-written reference
│   │   └── 002-project-graph.md        ← Written by /next
│   └── ...
└── .claude/
    └── commands/
        └── next.md        ← /next command definition
```

## Resuming

Claude Code detects progress by scanning `guides/` for existing files. Close and reopen anytime — `/next` always picks up from the correct next topic automatically.
