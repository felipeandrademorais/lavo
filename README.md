# Lavo

[![CI](https://github.com/felipeandrademorais/lavo/actions/workflows/ci.yml/badge.svg)](https://github.com/felipeandrademorais/lavo/actions/workflows/ci.yml)
[![Expo SDK 54](https://img.shields.io/badge/Expo-SDK%2054-000020.svg)](https://expo.dev/)
[![React Native 0.81](https://img.shields.io/badge/React%20Native-0.81-61DAFB.svg)](https://reactnative.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6.svg)](https://www.typescriptlang.org/)

A mobile garment-care assistant built with **Expo (React Native) + TypeScript** that scans clothing care labels and returns structured washing instructions. Instead of letting a single LLM hallucinate free-form laundry advice, Lavo uses a **hybrid architecture**: a **multi-provider Vision AI rotator with automatic failover and adaptive cooldowns** extracts standardized care symbol IDs, and a **deterministic rule engine** maps those IDs to verified care instructions.

---

## Architecture

### Hybrid Vision + Deterministic Pipeline

```mermaid
flowchart TD
    Cam["Camera / Image Picker (expo-camera & expo-image-picker)"] --> Base64["Base64 Care Label Image"]
    Base64 --> Rotator["VisionRotatorService (Round-Robin Cursor + Failover)"]
    Rotator --> Pool["ProviderPool (Health & Cooldown Tracker)"]

    Pool --> Gemini["GeminiVisionStrategy (gemini-1.5-flash)"]
    Pool --> Groq["GroqVisionStrategy (llama-3.2-11b-vision-preview)"]
    Pool --> GitHub["GithubModelsStrategy (gpt-4o-mini)"]

    Gemini -. "HTTP 429: 60s cooldown / Error: 30s cooldown" .-> Pool
    Groq -. "HTTP 429: 60s cooldown / Error: 30s cooldown" .-> Pool
    GitHub -. "HTTP 429: 60s cooldown / Error: 30s cooldown" .-> Pool

    Gemini --> Parser["extractSymbolsFromRawJson()"]
    Groq --> Parser
    GitHub --> Parser

    Parser --> Engine["DeterministicCareEngine (24 ISO-style Care Symbols)"]
    Engine --> Result["Structured WashingInstructions (allowed / forbidden / ordered steps)"]
    Result --> UI["Result Screen & Local History"]
```

### Architectural Decisions & Trade-offs

| Decision | Implementation | Rationale & Trade-off |
|---|---|---|
| **Probabilistic vs. Deterministic Split** | Vision LLMs output only standardized symbol IDs (e.g., `WASH_40`, `NO_BLEACH`, `IRON_110`); `DeterministicCareEngine` resolves rules from a 24-symbol catalog (`CARE_SYMBOLS_CATALOG`). | Eliminates hallucinated or contradictory garment-care guidance and keeps output formatting predictable. Trade-off: unrecognized symbols outside the 24-symbol catalog are safely ignored rather than guessed. |
| **Multi-Provider Failover & Rotation** | `VisionRotatorService` rotates across Google Gemini, Groq Cloud, and GitHub Models using a round-robin cursor and `ProviderPool`. | Avoids single-vendor downtime and free-tier rate limits without requiring a paid gateway. Failed providers enter cooldown (`60s` on HTTP 429, `30s` on transient errors; `15s` request timeout). |
| **Client-Side Execution** | `EXPO_PUBLIC_*` keys run directly from Expo during development/MVP. | Fast local onboarding with zero backend infrastructure to host. For production public release, provider calls should move behind a thin proxy/Edge Function so API keys stay server-side. |

---

## Tech Stack

- **Mobile Framework:** Expo SDK 54 (`expo ~54.0.20`), React Native `0.81.5`, React `19.1.0`, Expo Router `~6.0.13`
- **Language & Validation:** TypeScript `~5.9.2`, Zod `^3.23.8`, React Hook Form
- **Vision AI Providers:** Google Gemini (`gemini-1.5-flash`), Groq Cloud (`llama-3.2-11b-vision-preview`), GitHub Models (`gpt-4o-mini`) via Axios
- **Auth & Persistence:** Supabase Auth (`@supabase/supabase-js`) and `AsyncStorage` (themes, onboarding state)
- **Media:** `expo-camera`, `expo-image-picker`, `expo-file-system`
- **Testing & Linting:** Jest (`jest-expo`), ESLint 9 (`eslint-config-expo`), Prettier

---

## Project Structure

```text
lavo/
├── .github/workflows/ci.yml                 # GitHub Actions CI running Jest tests
├── app/                                     # Expo Router screens
│   ├── (auth)/                              # Onboarding, login, signup
│   ├── (tabs)/                              # Home & settings tabs
│   └── camera/                              # Camera capture & instruction result screens
├── src/
│   ├── services/vision/
│   │   ├── VisionRotatorService.ts          # Round-robin failover & adaptive cooldown orchestration
│   │   ├── providerPool.ts                  # Healthy provider tracking & cooldown expiry
│   │   ├── jsonParser.ts                    # Strict JSON symbol extraction
│   │   ├── strategies/                      # Gemini, Groq, and GitHub Models strategies
│   │   └── __tests__/                       # Failover, rotation & rate-limit unit tests
│   ├── features/careSymbols/
│   │   ├── catalog.ts                       # 24 standardized care symbols (wash, bleach, dry, iron, dry clean)
│   │   ├── deterministicEngine.ts           # Symbol normalization & deterministic rule builder
│   │   ├── symbolCollection.ts              # Deduplicated allowed/forbidden rules & ordered steps
│   │   └── __tests__/                       # Deterministic engine unit tests
│   ├── api/                                 # Supabase & HTTP clients
│   ├── components/                          # Reusable UI components
│   ├── contexts/                            # Auth & theme providers
│   ├── designSystem/                        # Theme tokens, typography, spacing
│   └── utils/                               # Parsing helpers & tests
└── .env.example                             # Environment variables template
```

---

## Getting Started

### Prerequisites

- **Node.js 20+** and **npm**
- **Expo Go** on iOS/Android (or Xcode / Android Studio simulators)
- At least **one** Vision provider API key (Gemini, Groq, or GitHub Models)
- A **Supabase** project for authentication

### 1. Clone and install

```bash
git clone https://github.com/felipeandrademorais/lavo.git
cd lavo
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in your keys (configure one or more Vision providers to enable automatic rotation):

```bash
cp .env.example .env
```

```env
# Vision LLM Providers (configure at least one; add multiple for automatic failover)
EXPO_PUBLIC_GEMINI_API_KEY=
EXPO_PUBLIC_GROQ_API_KEY=
EXPO_PUBLIC_GITHUB_TOKEN=

# Supabase Auth
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=
```

### 3. Run the app

```bash
npm start          # Start Expo dev server
npm run ios        # Open in iOS simulator
npm run android    # Open in Android emulator
```

---

## Demo Walkthrough

1. **Onboarding & Auth:** Sign up or log in via Supabase Auth.
2. **Scan Care Label:** Tap the capture button to photograph a garment tag (or select from gallery).
3. **Multi-Provider Vision Detection:** `VisionRotatorService` sends the base64 image to the next healthy provider (e.g., Gemini -> Groq -> GitHub Models on failover) and extracts symbol IDs such as `["WASH_40", "NO_BLEACH", "IRON_110"]`.
4. **Deterministic Instruction Output:** `DeterministicCareEngine` resolves those IDs into structured, ordered care guidance:
   - **Allowed:** Machine wash up to 40C, normal cycle
   - **Forbidden:** Do not bleach
   - **Ordered Steps:** Step-by-step washing, bleaching, drying, and ironing instructions

---

## Testing & Quality

```bash
npm test                  # Run Jest unit tests (VisionRotatorService, DeterministicCareEngine, parser)
npm run lint              # Run Expo ESLint checks
```

Tests run automatically on every push and pull request via [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

---

## License

MIT
