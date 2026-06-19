# StudyBuddy — AI Study Assistant

An AI-powered study assistant built for students. Powered by Groq (LLaMA 4 Scout) and [assistant-ui](https://github.com/assistant-ui/assistant-ui).

## Features

- 📚 Homework & assignment help (step-by-step)
- ✍️ Essay writing, brainstorming & grammar feedback
- 🗓️ Study planning & scheduling
- 🧪 Exam prep, quizzes & flashcards
- 🔬 Math & science problem solving
- 🌍 Language & grammar help
- 🖼️ **Image generation** — "draw me a diagram of the water cycle"
- 📎 **Image analysis** — upload photos of homework, diagrams, or worksheets

## Getting Started

### 1. Get a Groq API key (free)

Go to [https://console.groq.com](https://console.groq.com) and create a free API key.

### 2. Add it to `.env.local`

```
GROQ_API_KEY=your_key_here
```

### 3. Run the app

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to start studying!

## Deploy to Vercel

1. Push to GitHub
2. Go to [vercel.com](https://vercel.com) and connect your GitHub repo
3. Add `GROQ_API_KEY` in Environment Variables
4. Deploy — instant live URL!
