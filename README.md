# English Learning Project — Piyapong

Daily 30-minute structured English learning with progress tracking.

## Project Structure
```
english-learning/
├── PROGRESS.md          ← Main progress tracker (sessions, scores, streak)
├── lessons/
│   └── lesson-plan.md   ← 12-week curriculum
├── tests/
│   └── assessment-template.md
├── vocabulary/
│   └── vocab-list.md    ← Spaced repetition vocabulary
└── exercises/           ← Daily exercise files (created per session)
```

## How Sessions Work
Each 30-minute session with Claude Code:
1. Claude reviews your progress from PROGRESS.md
2. Warm-up: review previous vocabulary/grammar
3. New content: vocabulary or grammar lesson
4. Practice exercise
5. Quiz + score recorded to PROGRESS.md

## Quick Start
```
"Let's do today's English lesson"
```

## Commands
- `"Start today's lesson"` — Begin 30-min session
- `"Quiz me on vocabulary"` — Vocabulary review only
- `"Test my grammar"` — Grammar test
- `"Show my progress"` — Display progress summary
