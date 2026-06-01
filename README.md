Spotlight 🌿
A full-stack mobile language-learning app built with Expo (React Native), Clerk, Stream, and PostHog — featuring onboarding, lessons, AI teacher practice, progress tracking, and analytics.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Expo Router (React Native) |
| State | Zustand |
| Authentication | Clerk |
| Styling | NativeWind (Tailwind for React Native) |
| AI / Voice | Stream Voice Agents |
| Analytics | PostHog |
| Data | Local lesson content + AsyncStorage |
| Navigation | Expo Router |

## Features

- Clerk authentication with sign in / sign up flows
- Language selection onboarding experience
- Lesson library with detail screens and progress tracking
- AI teacher voice interaction for conversational practice
- XP tracking and lesson completion persistence
- Reusable mobile UI built with NativeWind
- Real-time audio/video support via Stream
- Analytics-ready event tracking with PostHog

## Project Structure

```
app/
  _layout.tsx            # Root layout, routing, and providers
  index.tsx              # Launch / home redirect
  language-select.tsx    # Language choice screen
  onboarding.tsx         # Onboarding and goal setup
  (auth)/
    _layout.tsx          # Clerk auth route wrapper
    sign-in.tsx          # Sign in screen
    sign-up.tsx          # Sign up screen
  (tabs)/
    _layout.tsx          # Bottom tab navigator
    ai-teacher.tsx       # Voice teacher screen
    chat.tsx             # Chat interface
    index.tsx            # Main learning home
    learn.tsx            # Lesson library screen
    profile.tsx          # User profile
  lesson/
    [id].tsx             # Lesson detail screen
components/
  LessonCard.tsx         # Lesson preview card
  SocialButton.tsx       # Branded social auth button
  TabBar.tsx             # Custom bottom tab bar
  VerificationModal.tsx  # Auth verification UI
constants/
  images.ts              # Centralized image exports
  theme.ts               # Shared color tokens
data/
  languages.ts           # Language options
  lessons.ts             # Lesson content
  units.ts               # Lesson unit metadata
lib/
  posthog.ts             # PostHog analytics helper
  api.ts                 # Backend / service helpers
store/
  languageStore.ts       # Selected language state
  learningStore.ts       # XP & completion state
types/
  learning.ts            # Shared data models
vision-agent/
  main.py                # Local AI / vision-agent helper
  pyproject.toml         # Python dependencies
assets/
  fonts/
  images/
```

## Data Model

- `languages` — available languages, emoji, level, and titles
- `lessons` — lesson id, title, summary, content, and duration
- `store` — selected language, completed lessons, XP, and progress
- `vision-agent` — backend helper for secure AI calls and environment-specific workflows

## Getting Started

### Prerequisites

- Node.js 18+
- npm
- Expo CLI (optional, but recommended)

### Environment Variables

Create a `.env` file at the project root with:

```env
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=
STREAM_API_KEY=
STREAM_API_SECRET=
VISION_AGENT_URL=http://localhost:8000
OPENAI_API_KEY=
```

> Do not commit secrets to source control.

### Install & Run

```bash
npm install
npx expo start
```

Open the app from the Expo CLI on your simulator or device.

## Scripts

| Command | Description |
| --- | --- |
| npx expo start | Start the Expo development server |
| npm run android | Run on an Android device or emulator |
| npm run ios | Run on an iOS simulator |
| npm run web | Run the app in a web browser |
| npm run lint | Run ESLint checks |

## Notes

- This app is implemented as a prototype-level portfolio project.
- Authentication is handled with Clerk for secure sign-in flows.
- Analytics and event tracking are ready for PostHog integration.
- Lesson content is stored locally for a teachable demo experience.

## License

MIT © Mehdi
