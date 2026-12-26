<div align="center">

# Aura the AI Destroyer

<br/>

[![Next.js](https://img.shields.io/badge/Next.js-15.3.3-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Gemini](https://img.shields.io/badge/Google_Gemini-2.5_Flash-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Genkit](https://img.shields.io/badge/Genkit-1.20-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://genkit.dev/)
[![GitHub stars](https://img.shields.io/github/stars/AliAbdullahpgr/Aura-the-ai-destroyer?style=flat-square&logo=github)](https://github.com/AliAbdullahpgr/Aura-the-ai-destroyer/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/AliAbdullahpgr/Aura-the-ai-destroyer?style=flat-square&logo=github)](https://github.com/AliAbdullahpgr/Aura-the-ai-destroyer/network/members)

<br/>

**Negotiate or Never: convince AURA that humanity is worth saving.**

A browser-based AI negotiation game built with Next.js and Google Genkit.

<br/>

[Overview](#overview) &nbsp;•&nbsp; [Screenshots](#screenshots) &nbsp;•&nbsp; [Features](#features) &nbsp;•&nbsp; [Requirements](#requirements) &nbsp;•&nbsp; [Quick Start](#quick-start) &nbsp;•&nbsp; [Repository Layout](#repository-layout) &nbsp;•&nbsp; [Core Components](#core-components) &nbsp;•&nbsp; [Contributing](#contributing) &nbsp;•&nbsp; [License](#license)

</div>

---

## Overview

Aura the AI Destroyer is a chat-driven negotiation game. You play as a human representative facing AURA, an advanced AI that has decided to terminate humanity and reset global systems. Your arguments shift AURA's Certainty, Empathy, and Logic meters until the conversation ends in mercy or termination.

The current playable loop is a free-text debate:

- AURA opens with a fixed case against humanity
- you reply in natural language
- Google Gemini, through Genkit, answers in character using the live meter state
- keyword cues in AURA's reply nudge the meters
- the game ends when Certainty falls and Empathy rises far enough, or when Certainty climbs too high

The repository also includes Genkit flows for evolving AI voice and generating background visuals. Those flows are available to the Genkit developer UI; the live Next.js screen currently uses the text-response flow.

## Screenshots

<div align="center">

| Start screen | Game HUD |
| ------------ | -------- |
| ![Start screen](docs/screenshots/start.png) | ![Game HUD](docs/screenshots/hud.png) |
| Active negotiation | |
| ![Active negotiation](docs/screenshots/negotiation.png) | |

</div>

## Features

### Gameplay

- **Free-text negotiation**: type any argument and send it with the button or Enter
- **Live AI state**: Certainty, Empathy, and Logic meters update from AURA's replies
- **Opening case**: AURA begins with a fixed monologue about history, risk, and a 60-minute reset
- **Win and loss endings**: high Empathy plus low Certainty saves humanity; extreme Certainty ends the run
- **Thinking state**: the chat shows a contemplating indicator while the model responds

### AI

- **Gemini 2.5 Flash** replies through a Genkit prompt that stays in character as AURA
- **Meter-aware tone**: Certainty, Empathy, and Logic values are passed into each generation
- **Conversation history**: prior turns are included so later replies can follow the debate
- **Voice evolution flow**: Genkit flow for TTS and voice-state suggestions
- **Background visual flow**: Genkit flow for abstract imagery tied to Empathy and Certainty

### Interface

- **Dark negotiation UI**: gradient title, meter cards, and chat bubbles for AURA and the player
- **Responsive layout**: centered column that works on desktop viewports
- **Toast host**: shadcn toaster mounted in the root layout

## Requirements

### Stack

| Layer | Choice |
| ----- | ------ |
| **App framework** | Next.js 15 (App Router) |
| **UI** | React 18, Tailwind CSS, shadcn/ui primitives |
| **Language** | TypeScript |
| **AI runtime** | Genkit with `@genkit-ai/google-genai` |
| **Model** | `googleai/gemini-2.5-flash` |
| **Package manager** | npm |
| **Node.js** | 20 or newer |

### Environment Variables

Copy [`.env.example`](.env.example) to `.env.local` and set a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

| Variable | Required | Purpose |
| -------- | -------- | ------- |
| `GEMINI_API_KEY` | Yes, unless a fallback below is set | Primary Gemini API key used by Genkit |
| `GOOGLE_API_KEY` | Optional fallback | Used when `GEMINI_API_KEY` is unset |
| `GOOGLE_GENAI_API_KEY` | Optional fallback | Used when the two keys above are unset |

Genkit checks those names in that order. The Next.js game needs a valid key before AURA can answer; without one, the chat shows a processing error after you send a message.

## Quick Start

```bash
git clone https://github.com/AliAbdullahpgr/Aura-the-ai-destroyer.git
cd Aura-the-ai-destroyer
cp .env.example .env.local
```

Edit `.env.local` and paste your Gemini API key, then install and run:

```bash
npm install
npm run dev
```

Open [http://localhost:9002](http://localhost:9002).

Production build and local serve:

```bash
npm run build
npm run start -- -p 9002
```

Optional Genkit developer UI:

```bash
npm run genkit:dev
```

Other scripts:

```bash
npm run lint
npm run typecheck
```

## Repository Layout

```text
Aura-the-ai-destroyer/
├── docs/
│   ├── blueprint.md              # Original design notes
│   └── screenshots/              # README screenshots
├── src/
│   ├── ai/
│   │   ├── flows/                # Genkit text, voice, and visual flows
│   │   ├── dev.ts                # Genkit developer entry
│   │   └── genkit.ts             # Genkit + Gemini plugin setup
│   ├── app/
│   │   ├── actions.ts            # Server action for AI replies
│   │   ├── globals.css           # Theme tokens and base styles
│   │   ├── layout.tsx            # Root layout and metadata
│   │   └── page.tsx              # Game page
│   ├── components/
│   │   ├── game/GameClient.tsx   # Playable negotiation UI
│   │   └── ui/                   # shadcn/ui primitives
│   ├── hooks/                    # Toast and mobile helpers
│   └── lib/utils.ts              # Class name helper
├── .env.example                  # Gemini key template
├── .idx/                         # Firebase Studio workspace config
├── apphosting.yaml               # Firebase App Hosting config
├── components.json               # shadcn/ui config
├── next.config.ts
├── package.json
├── tailwind.config.ts
└── tsconfig.json
```

## Core Components

- `src/components/game/GameClient.tsx` - chat loop, meter HUD, input handling, and endings
- `src/app/actions.ts` - server action that calls the text-response flow and returns success or error
- `src/ai/flows/ai-text-response.ts` - Genkit prompt and flow for AURA's in-character replies
- `src/ai/genkit.ts` - Genkit instance configured with the Google AI plugin and Gemini 2.5 Flash
- `src/ai/flows/ai-voice-evolution.ts` - TTS flow that turns AURA's text into WAV audio
- `src/ai/flows/dynamic-background-visuals.ts` - image flow keyed to Empathy and Certainty
- `src/ai/dev.ts` - loads dotenv and registers flows for `genkit start`
- `src/app/page.tsx` - mounts the game client on the home route
- `src/app/layout.tsx` - dark theme shell, Inter font, and toaster

## Contributing

Contributions are welcome.

You can help by:

- reporting bugs with reproduction steps and screenshots
- improving AURA's prompt, meter rules, or endings
- wiring the voice and background-visual flows into the live game screen
- tightening unused UI scaffolding or documentation
- sending pull requests for focused, well-tested changes

If you are making a larger change, open an issue first so the direction stays aligned with the project.

## License

This repository does not currently include a license file. All rights remain with the copyright holder unless a license is added.

---

<div align="center">

**Built by [AliAbdullahpgr](https://github.com/AliAbdullahpgr)**

</div>
