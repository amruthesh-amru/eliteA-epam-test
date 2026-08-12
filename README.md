# Quiz CLI

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts.

## Overview

`test-app/` contains a small Node.js CLI quiz application. When you run it, the app:

- shows a colored welcome banner,
- lets you choose a category,
- lets you choose how many questions to answer,
- asks multiple-choice questions one at a time,
- shows immediate feedback and explanations,
- summarizes your score at the end,
- lets you play again.

The project uses only built-in Node.js modules; no external runtime dependencies are declared in `package.json`.

## Features

- Interactive terminal UI built with Node.js `readline`
- ES modules (`"type": "module"`)
- Fisher–Yates question shuffling
- Three quiz categories:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Per-question explanations
- Final score summary with a performance message
- Review of missed questions
- ANSI color output for a better terminal experience

## Requirements

- [Node.js](https://nodejs.org/) **18.0.0 or newer**

The app uses modern Node.js features such as ES modules and the built-in `node:test` runner in its scripts.

## Repository Structure

```text
.
├── README.md
├── test-app/
│   ├── package.json
│   ├── index.js
│   ├── data/
│   │   └── questions.json
│   └── src/
│       ├── colors.js
│       ├── input.js
│       └── quiz.js
├── .idea/
└── __MACOSX/
```

### Key files

- `test-app/index.js` — application entry point
- `test-app/data/questions.json` — quiz categories and question content
- `test-app/src/quiz.js` — quiz logic, scoring, and results output
- `test-app/src/input.js` — terminal input helpers
- `test-app/src/colors.js` — ANSI color helpers

## Setup

1. Clone the repository.
2. Change into the application directory:

```bash
cd test-app
```

3. Install dependencies:

```bash
npm install
```

There are no declared runtime dependencies, so this step mainly prepares the local npm workspace as usual.

## Usage

Start the quiz CLI from the `test-app/` directory:

```bash
npm start
```

Or run the entry file directly:

```bash
node index.js
```

### Quiz flow

1. Choose a category.
2. Choose how many questions to answer.
3. Enter the number of your selected answer.
4. Review your score, feedback, and missed questions.
5. Decide whether to play again.

## Available Categories

The quiz data currently includes these categories:

| Category key | Display name | Question count |
| --- | --- | --- |
| `javascript` | JavaScript Basics | 5 |
| `nodejs` | Node.js Fundamentals | 5 |
| `general` | General Programming | 5 |

## Scripts

Defined in `test-app/package.json`:

| Script | Command | Description |
| --- | --- | --- |
| `start` | `node index.js` | Starts the quiz CLI |
| `test` | `node --test` | Runs Node.js tests |

## Testing

Run the test script from `test-app/`:

```bash
npm test
```

At the time of writing, there are no dedicated test files in the repository, so this command does not execute application-specific tests.

## How It Works

- `index.js` loads `data/questions.json`.
- The user selects a category and question count.
- `Quiz` shuffles the selected questions and runs the session.
- Each question is shown with numbered choices.
- Answers are checked against the zero-based `answer` index in the JSON data.
- Final results include score, percentage, a performance message, and a review of incorrect answers.

## Configuration

No environment variables or external service configuration are required.

## Customizing Questions

To add or change quiz content, edit `test-app/data/questions.json`:

- add a new category under `categories`
- provide a human-readable `name`
- add a `questions` array
- include these fields for each question:
  - `question`
  - `options` (array of strings)
  - `answer` (zero-based index)
  - optional `explanation`

## Troubleshooting

### "Node.js version not supported"

Use Node.js 18 or later.

### Colored output does not display correctly

Use a terminal that supports ANSI colors.

### `npm test` reports no tests

This repository currently does not contain any test files.

## License

This project is licensed under the MIT License, as declared in `test-app/package.json`.
