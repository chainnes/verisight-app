<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/16-PTvzKCMLt3rIA-hraZLFv-Dh3MmA1o

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

---

## Portfolio summary

**VeriSight** is listed on [charlenecordero.com/portfolio](https://charlenecordero.com/portfolio) under **AI & Automation**.

A media checker that looks at images and video frames for signs of AI generation.

- **Portfolio status:** Prototype
- **Live demo:** None published yet
- **Portfolio tags:** React, TypeScript, Gemini

## Features

- Upload an image or video frames
- Checks for signs of AI generation
- Shows the result

## Architecture

```mermaid
flowchart LR
  U[User uploads image or video frames] --> UI[React + TypeScript app]
  UI --> G[Gemini API via services/geminiService.ts]
  G --> R[Result display: signs of AI generation]
```

## Tech stack

- React
- TypeScript
- Gemini

## Usage

1. Run the app locally.
2. Upload a file.
3. Read the result.

## Project structure

Top-level files and folders:

```
.gitignore
App.tsx
README.md
components/
index.html
index.tsx
metadata.json
package.json
services/
tsconfig.json
types.ts
vite.config.ts
```

## Roadmap

- Public demo deployment
- Clearer explanations of each signal

## License

No license file is included yet. Until one is added, all rights are reserved by the author. Ask before reusing the code or content.

## Author

Charlene Cordero — [charlenecordero.com](https://charlenecordero.com) · [Portfolio](https://charlenecordero.com/portfolio) · GitHub [@chainnes](https://github.com/chainnes)
