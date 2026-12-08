# బైబిల్ జ్ఞాన పరీక్ష (Telugu Bible Quiz Challenge)

"మీ బైబిల్ జ్ఞానాన్ని పరీక్షించుకోండి!"

A complete, responsive Telugu Bible Quiz web game built with React, Vite, ES6+ JavaScript, CSS3, and `localStorage` persistence.

## Features

- **3 Difficulty Levels (90 Verified Telugu Questions)**:
  - **Easy (సులభం)**: 30 questions, 10 points per correct answer.
  - **Medium (మధ్యస్థం)**: 30 questions, 20 points per correct answer.
  - **Hard (కష్టం)**: 30 questions, 30 points per correct answer.
  - Dedicated **బైబిల్ పదాలు మరియు వాక్యాలు** (Bible Phrases & Verses) category.
- **Shared 5-Life System (`useLives`)**:
  - 5 shared lives (`❤️ ❤️ ❤️ ❤️ ❤️`) across all levels.
  - Wrong answers deduct 1 life; correct answers deduct 0 lives.
  - **30-Minute Timestamp-Based Life Restoration**: Restores 1 life every 30 minutes (`LIFE_RECOVERY_INTERVAL = 30 * 60 * 1000`), calculated accurately from persisted timestamps even after refreshing or closing the browser.
- **Clue System, Streak Bonuses, Daily Challenge & Local Leaderboard**:
  - 1 free clue per question (`💡 క్లూ చూడండి`) + Bible reference & explanation after answering.
  - Streak bonuses: +10 points for 3 consecutive correct answers, +25 points for 5 consecutive correct answers.
  - Daily Bible Challenge & Local Device Leaderboard.
  - Bilingual UI toggle (Telugu default / English), Light & Dark themes, and Web Audio sound effects.

## Installation & Development

```bash
npm install
npm run dev
```

## Production Build & Preview

```bash
npm run build
npm run preview
```

## Deployment (Vercel / Netlify)

- **Build command**: `npm run build`
- **Output directory**: `dist`

## Editing the Question Bank

Questions are stored in `src/data/questions.js` (`EASY_QUESTIONS`, `MEDIUM_QUESTIONS`, `HARD_QUESTIONS`) and `src/data/dailyQuestions.js` (`DAILY_QUESTIONS`). Each entry follows:

```js
{
  id: 'easy_001',
  level: 'easy',
  category: 'బైబిల్ పాత్రలు',
  question: '...',
  options: ['A', 'B', 'C', 'D'],
  correctAnswer: 'A',
  clue: '...',
  reference: '...',
  explanation: '...',
  points: 10,
}
```
