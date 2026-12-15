# FileLab OS

**An animated, interactive explainer of how operating systems store files and recover from crashes.** Built for a university Operating Systems seminar on file-system implementation and recovery, and used to teach a class of 70 students.

## What it covers

**1. Disk allocation.** Contiguous, linked and indexed allocation, shown as animated disk blocks with the pointers between them.

**2. Directory search.** A linear directory scan compared with hash-bucket lookup, including a visible hash collision.

**3. Crash and recovery.** A five-step file save that is interrupted by a crash, followed by three simplified recovery demonstrations.

Each chapter has shared playback controls (play/pause, replay, previous/next and progress). The layout is responsive and respects the reduced-motion setting.

## Tech stack

React and TypeScript, Vite, Tailwind CSS, Motion for React (`motion/react`) and Lucide icons. It runs entirely in the browser, with no backend or external APIs.

## Run locally

```bash
npm install
npm run dev
```

## Verify

```bash
npm run lint
npm run build
```
