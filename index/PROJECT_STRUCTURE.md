# JAMB CBT Replica — Project Structure & React Scaffold
## Full-Stack Architecture

---

## Directory Structure (Next.js / React)

```
jamb-cbt/
├── public/
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── exam/
│   │   │   ├── ExamShell.tsx           # Main exam layout wrapper
│   │   │   ├── ExamHeader.tsx          # Timer, reg number, photo, subject badge
│   │   │   ├── QuestionArea.tsx        # Question text + options A/B/C/D
│   │   │   ├── OptionItem.tsx          # Single answer option with key badge
│   │   │   ├── NavigationBar.tsx       # Prev/Next/Submit buttons with key hints
│   │   │   └── SubmitModal.tsx         # Confirmation modal (Y to confirm / Esc cancel)
│   │   ├── sidebar/
│   │   │   ├── ExamSidebar.tsx         # Sidebar container
│   │   │   ├── SubjectTabs.tsx         # Subject navigation tabs
│   │   │   ├── QuestionMap.tsx         # Color-coded question grid
│   │   │   └── ExamStats.tsx           # Answered/Flagged/Remaining counters
│   │   ├── results/
│   │   │   ├── ResultsPage.tsx         # Full results dashboard
│   │   │   ├── SubjectCard.tsx         # Per-subject score breakdown
│   │   │   └── ReviewMode.tsx          # Answer review with explanations
│   │   └── ui/
│   │       ├── Timer.tsx               # Countdown with warning states
│   │       ├── KeyBadge.tsx            # Keyboard key indicator
│   │       └── Toast.tsx               # Action feedback notifications
│   ├── hooks/
│   │   ├── useExamKeyboard.ts          # 8-key system event listener
│   │   ├── useExamTimer.ts             # 120-minute countdown + auto-submit
│   │   └── useExamState.ts             # Central exam state management
│   ├── lib/
│   │   ├── questions.ts                # Question loader + randomizer
│   │   ├── examBuilder.ts              # Build 180-question exam from DB
│   │   ├── grading.ts                  # Score calculation + grade logic
│   │   └── storage.ts                  # Session persistence (localStorage)
│   ├── data/
│   │   └── questions.json              # 180 questions (60 ENG + 40×3)
│   ├── types/
│   │   └── exam.ts                     # TypeScript interfaces
│   ├── pages/ (or app/)
│   │   ├── index.tsx                   # Login / registration page
│   │   ├── instructions.tsx            # Pre-exam briefing
│   │   ├── exam.tsx                    # Main exam interface
│   │   └── results.tsx                 # Score report
│   └── styles/
│       └── globals.css                 # Global CSS variables + reset
├── JAMB_CBT.html                       # ← STANDALONE VERSION (use this now)
├── questions.json                      # Full question database
└── README.md
```

---

## TypeScript Interfaces

```typescript
// src/types/exam.ts

export interface Question {
  id: string;
  text: string;
  options: { A: string; B: string; C: string; D: string; };
  answer: 'A' | 'B' | 'C' | 'D';
  explanation?: string;
  subject: SubjectKey;
  subjectName: string;
  subjectColor: string;
  subjectCode: string;
  localIndex: number;
}

export type SubjectKey = 'english' | 'mathematics' | 'physics' | 'chemistry' | 'biology' | 'economics' | 'government' | 'literature';

export type AnswerKey = 'A' | 'B' | 'C' | 'D';

export interface ExamState {
  questions:     Question[];
  answers:       Record<number, AnswerKey>;
  flagged:       Set<number>;
  currentIndex:  number;
  currentSubject: SubjectKey;
  timeLeft:      number;         // seconds
  isSubmitted:   boolean;
  startTime:     number;         // Date.now()
}

export interface StudentInfo {
  name:     string;
  regNum:   string;
  subjects: SubjectKey[];
}

export interface SubjectResult {
  name:    string;
  code:    string;
  color:   string;
  total:   number;
  correct: number;
  wrong:   number;
  skipped: number;
}

export interface ExamResults {
  subjectResults:  Record<SubjectKey, SubjectResult>;
  totalCorrect:    number;
  totalQuestions:  number;
  timeTaken:       number;   // seconds
  answers:         Record<number, AnswerKey>;
  questions:       Question[];
}

export type GradeKey = 'A' | 'B' | 'C' | 'D' | 'F';
```

---

## useExamKeyboard Hook

```typescript
// src/hooks/useExamKeyboard.ts
import { useEffect } from 'react';
import { AnswerKey } from '../types/exam';

interface KeyboardHandlers {
  onSelectAnswer:  (key: AnswerKey) => void;
  onNext:          () => void;
  onPrev:          () => void;
  onReverse:       () => void;
  onSubmit:        () => void;
  onConfirm:       () => void;
  onCancel:        () => void;
  isModalOpen:     boolean;
}

export function useExamKeyboard({
  onSelectAnswer, onNext, onPrev, onReverse, onSubmit, onConfirm, onCancel, isModalOpen
}: KeyboardHandlers) {
  useEffect(() => {
    const handler = (e: KeyboardEvent) => {
      // Block if typing in input
      const tag = (document.activeElement as HTMLElement)?.tagName;
      if (['INPUT','TEXTAREA','SELECT'].includes(tag)) return;

      if (isModalOpen) {
        if (e.key === 'y' || e.key === 'Y') onConfirm();
        if (e.key === 'ArrowLeft' || e.key === 'Escape') onCancel();
        return;
      }

      const key = e.key.toUpperCase();
      const answerKeys: AnswerKey[] = ['A','B','C','D'];

      if (answerKeys.includes(key as AnswerKey)) {
        e.preventDefault();
        onSelectAnswer(key as AnswerKey);
      }
      switch (key) {
        case 'N': e.preventDefault(); onNext();    break;
        case 'P': e.preventDefault(); onPrev();    break;
        case 'R': e.preventDefault(); onReverse(); break;
        case 'S': e.preventDefault(); onSubmit();  break;
      }
    };

    window.addEventListener('keydown', handler);
    return () => window.removeEventListener('keydown', handler);
  }, [isModalOpen, onSelectAnswer, onNext, onPrev, onReverse, onSubmit, onConfirm, onCancel]);
}
```

---

## useExamTimer Hook

```typescript
// src/hooks/useExamTimer.ts
import { useState, useEffect, useRef, useCallback } from 'react';

const EXAM_DURATION = 120 * 60; // 120 minutes in seconds

export function useExamTimer(onExpire: () => void) {
  const [timeLeft, setTimeLeft] = useState(EXAM_DURATION);
  const intervalRef = useRef<NodeJS.Timeout | null>(null);

  const start = useCallback(() => {
    intervalRef.current = setInterval(() => {
      setTimeLeft(prev => {
        if (prev <= 1) {
          clearInterval(intervalRef.current!);
          onExpire();
          return 0;
        }
        return prev - 1;
      });
    }, 1000);
  }, [onExpire]);

  const stop = useCallback(() => {
    if (intervalRef.current) clearInterval(intervalRef.current);
  }, []);

  useEffect(() => {
    start();
    return stop;
  }, [start, stop]);

  const timerClass = timeLeft <= 300 ? 'danger' : timeLeft <= 900 ? 'warning' : '';
  const formatted = formatTime(timeLeft);

  return { timeLeft, formatted, timerClass, stop };
}

function formatTime(secs: number): string {
  const h = Math.floor(secs / 3600);
  const m = Math.floor((secs % 3600) / 60);
  const s = secs % 60;
  return [h,m,s].map(v => String(v).padStart(2,'0')).join(':');
}
```

---

## Exam Structure (JAMB Official Format)

| Subject          | Questions | Time Share | Required |
|------------------|-----------|------------|----------|
| Use of English   | 60        | Always     | ✅ Yes   |
| Mathematics      | 40        | Optional   | Choose 3 |
| Physics          | 40        | Optional   | Choose 3 |
| Chemistry        | 40        | Optional   | Choose 3 |
| Biology          | 40        | Optional   | Choose 3 |
| Economics        | 40        | Optional   | Choose 3 |
| Government       | 40        | Optional   | Choose 3 |
| **TOTAL**        | **180**   | **120 min**|          |

---

## Question Map Color Codes

| State      | Background    | Border         | Meaning              |
|------------|---------------|----------------|----------------------|
| Unanswered | `#f4f5f7`     | `#dde1e9`      | Not yet attempted    |
| Answered   | `#e6f4ed`     | `#1a7a4a`      | Answer selected      |
| Flagged    | `#fef9ec`     | `#c8960c`      | Marked for review    |
| Current    | (any)         | `3px #003d8f`  | Active question      |

---

## Grading Scale

| Grade | Range    | Label     |
|-------|----------|-----------|
| A     | 70–100%  | Excellent |
| B     | 60–69%   | Good      |
| C     | 50–59%   | Average   |
| D     | 45–49%   | Pass      |
| F     | 0–44%    | Fail      |

---

## How to Use (Standalone)

1. Open `JAMB_CBT.html` in any modern browser
2. Enter your name and registration number
3. Select your subjects (English is compulsory)
4. Read instructions and click "Begin Examination"
5. Use keyboard shortcuts or click to answer
6. Submit when done or let the timer expire
7. View detailed results and review all answers

## How to Extend (React/Next.js)

1. `npx create-next-app@latest jamb-cbt --typescript`
2. Copy the component structure above
3. Import questions from `questions.json`
4. Install: `npm install zustand framer-motion`
5. Replace useState with Zustand store for exam state
6. Add SQLite/Prisma for question bank management
