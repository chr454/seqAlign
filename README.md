# SeqAlign — Global & Local Sequence Alignment

A computational biology web application implementing the **Needleman-Wunsch** algorithm for global sequence alignment and **Smith-Waterman** for local alignment.

## Features

- **Global Alignment** (Needleman-Wunsch) — full end-to-end alignment
- **Local Alignment** (Smith-Waterman) — highest-scoring subsequence alignment
- **Visual Scoring Matrix** with traceback path highlighted
- **Configurable scoring**: match score, mismatch penalty, gap penalty
- **Alignment statistics**: score, matches, mismatches, gaps, % identity
- Clean dark bioluminescent UI with monospace matrix display

## Running Locally

```bash
node server.js
# Open http://localhost:3000
```

## Deploying to Render

1. Push this folder to a GitHub repository
2. Go to [render.com](https://render.com) → New → Web Service
3. Connect your GitHub repo
4. Set the following:
   - **Build Command**: (leave empty)
   - **Start Command**: `node server.js`
   - **Environment**: Node
5. Click **Deploy**

Render will auto-detect the `PORT` environment variable. Your app will be live at `https://your-app-name.onrender.com`.
