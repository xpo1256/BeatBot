# BeatBot

A full stack **MERN** web app that gives **AI-powered music recommendations**. Built as a team project during the General Assembly Software Engineering Immersive (2025).

## Tech stack

- **Frontend:** React 19, React Router, Vite, Sass
- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Auth:** JWT (jsonwebtoken) and bcrypt password hashing
- **AI:** OpenAI API for recommendations

## Project structure

```
BeatBot/
├── server.js          # Express server entry point
├── app-server.js      # Express app and routes
├── config/            # Database connection
└── src/
    ├── components/    # Reusable React components
    ├── pages/         # App pages
    ├── router/        # Client-side routes
    └── utilities/     # API and helper functions
```

## Getting started

```bash
cd BeatBot
npm install
```

Create a `.env` file in `BeatBot/` with your MongoDB connection string, a JWT secret and an OpenAI API key (see `config/` and the server files for the exact variable names). `PORT` defaults to `3000`.

```bash
npm run dev:full   # runs the Express server and the Vite dev server together
```

Other scripts: `npm run dev` (frontend only), `npm run server` (backend only), `npm run build`, `npm start`.

## Team

Forked from [fatimaAlku/BeatBot](https://github.com/fatimaAlku/BeatBot). Contributor: [Salman Alhashemi](https://github.com/xpo1256).
