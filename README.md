# AI Journal & Goal Tracker 📔🚀

A modern React Native mobile application that bridges the gap between daily journaling and actionable goal setting. 

---

## 🌟 Overview
This app uses a custom "AI Brain" logic to analyze your journal entries in real-time. It detects potential **Action Items** and suggests them as structured goals, ensuring your reflections turn into results.

## ✨ Key Features
* **AI-Powered Insights**: Automatically detects goals from your writing using keyword-based logic (prepared for Gemini/OpenAI integration).
* **Permission-Based Flow**: The AI suggests, but you decide. The app asks for permission before creating new goal entries.
* **Dynamic UI**: Features a sleek weekly date strip, monthly headers, and a dedicated AI Chat FAB (Floating Action Button).
* **Themed Experience**: Full dark/light mode support with custom themed components.
* **Progress Tracking**: Built-in streak system and history logs to keep you motivated.

## 🛠️ Technical Stack
* **Framework**: Expo (React Native) - SDK 53
* **Routing**: Expo Router (File-based navigation)
* **Language**: TypeScript
* **AI Engine**: Modular logic located in `lib/ai.ts`

* ## 🚀 Getting Started

To get a local copy up and running, follow these steps:

1. **Clone the repository**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
Install dependencies

Bash

npm install
Start the development server

Bash

npx expo start
View the app Scan the QR code with the Expo Go app (Android) or Camera app (iOS).

🗺️ Roadmap
[ ] Integration with Gemini API for advanced NLP.

[ ] Dedicated Settings page (app/settings.tsx).

[ ] Enhanced data visualization for "Insights" tab.

[ ] Fix icon clipping on journal cards.

Built with ❤️ by Jamal Scoon

## 📂 Project Structure
```text
├── app/               # Expo Router screens
│   ├── (tabs)/        # Main navigation (Home, History, Goals)
│   └── settings.tsx   # Dedicated settings route (In Progress)
├── components/        # Reusable Themed components (FAB, Cards)
├── constants/         # Theme and Color definitions
├── hooks/             # Custom React hooks (useColorScheme, etc.)
└── lib/               # Business logic & AI Engine
