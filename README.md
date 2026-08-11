# Quiz CLI

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts.

## Overview

This repository contains a single Node.js CLI application located in `test-app/`. When you run the app, it:

- displays a colored terminal banner,
- lets you choose a quiz category,
- lets you choose how many questions to answer,
- asks multiple-choice questions one at a time,
- shows immediate feedback and explanations,
- summarizes your score at the end,
- allows you to replay the quiz.

The application is implemented with native Node.js features only; no external runtime dependencies are declared in `package.json`.

## Features

- Interactive terminal UI built with Node.js `readline`
- ES modules (`"type": "module"`)
- Randomized question order using the Fisher–Yates shuffle
- Multiple quiz categories:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Answer explanations shown after each question
- Final score summary with performance message
- Review of missed questions at the end
- Simple ANSI color output for a better terminal experience

## Requirements

- [Node.js](https://nodejs.org/) **18.0.0 or newer**

The app uses modern Node.js features such as ES modules and `node:test` in the npm scripts, so Node 18+ is required.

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
- `test-app/data/questions.json` — quiz content and categories
- `test-app/src/quiz.js` — quiz logic and scoring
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

> Note: the project does not declare runtime dependencies, but running `npm install` will still prepare the local npm workspace as usual.

## Usage

Start the quiz CLI from the `test-app/` directory:

```bash
npm start
```

Or run the entry file directly:

```bash
node index.js
```

### What you will be prompted for

1. Choose a category.
2. Choose how many questions to answer.
3. Answer each multiple-choice question by entering the option number.
4. Review your final score and incorrect answers.
5. Decide whether to play again.

## Available Categories

The quiz data currently includes these categories:

| Category | Display Name | Question Count |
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

At the time of writing, this repository does not include dedicated test files, so there is no application-specific test coverage in the codebase.

## How It Works

- `index.js` loads `data/questions.json`.
- The user selects a category and question count.
- `Quiz` shuffles the questions and runs the session.
- Each question is shown with numbered choices.
- The app checks the selected answer against the stored correct index.
- Final results include score, percentage, a performance message, and a review of missed questions.

## Configuration

No environment variables or external service configuration are required.

## Development Notes

- The project uses built-in Node.js modules only (`fs/promises`, `url`, `path`, and `readline`).
- The UI relies on ANSI escape codes for colors, so it works best in a terminal that supports colored output.
- Questions are stored in JSON and can be extended by editing `test-app/data/questions.json`.

## Extending the Quiz

To add or change quiz content, edit `test-app/data/questions.json`:

- Add a new category under `categories`
- Provide a `name`
- Add a `questions` array
- Each question should include:
  - `question`
  - `options` (array of strings)
  - `answer` (zero-based index)
  - optional `explanation`

## Troubleshooting

### "Node.js version not supported"

Make sure you are using Node.js 18 or later.

### Colored output does not display correctly

Use a terminal that supports ANSI colors.

### No tests are running

This repository currently does not contain any test files, even though the `test` script is defined.

## License

This project is licensed under the MIT License, as declared in `test-app/package.json`.
