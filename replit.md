# VelvetCore // EREBOS

## Overview
A high-end, immersive roleplay interface powered by Google's Gemini AI. Features include branching dialogue (swipes), character/memory management, and real-time translation.

## Project Structure
- `App.tsx`: Main application logic and UI.
- `components/`: Reusable UI components (Modals, Buttons, Viewers).
- `services/`: API integration services (Gemini, Translation).
- `constants.ts`: Default settings and mock data.
- `types.ts`: TypeScript interfaces for the project.

## Recent Changes
- Fixed incomplete GitHub import by recreating missing components and services.
- Configured Vite for Replit (Port 5000, 0.0.0.0, Allowed Hosts).
- Added `index.css` for Tailwind styles.
- Set up Dev Server workflow.
- Implemented real-time character generation (conjuring) with streaming support and abort capability.

## User Preferences
- React + TypeScript + Vite.
- Tailwind CSS via CDN (dev mode).
- Google Gemini for AI functionality.
