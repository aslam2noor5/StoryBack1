# StoryBack Project

This zip file contains the source code for the StoryBack web application.

## About the App
StoryBack uses AI to generate polaroid-style images of a person reimagined in the iconic styles of different decades.

## How to Run
This project is set up to run in an environment that supports ES modules and import maps directly in the browser (like Google AI Studio).

To run this in a standard development environment (e.g., with Vite or Create React App):

1.  **Set up a new project:** Create a new React + TypeScript project with your preferred tool.
2.  **Copy files:** Copy the files from this zip into your project's `src` directory.
3.  **Install dependencies:** Install the dependencies listed in `package.json` using npm or yarn.
    ```bash
    npm install
    ```
4.  **Environment Variable:** Create a `.env` file in the root of your project and add your Gemini API key:
    ```
    VITE_API_KEY=YOUR_GEMINI_API_KEY
    ```
    *Note: If using Vite, you'll need to update `services/geminiService.ts` to use `import.meta.env.VITE_API_KEY` instead of `process.env.API_KEY`.*
5.  **Run the dev server:** Start your development server (e.g., `npm run dev`).