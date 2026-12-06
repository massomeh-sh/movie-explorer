<div align="center">

# Movie Explorer

A responsive movie discovery application built with React, TypeScript, and Tailwind CSS.

**Search for movies, explore cast and crew details, discover recommendations, and save your favorite titles.**

[Live Demo](https://movieexplorerbym.netlify.app/)

</div>

---

## Overview

Movie Explorer is a single-page application that allows users to search for movies and explore detailed information about each title. It uses The Movie Database (TMDB) API to retrieve search results, movie information, credits, and recommendations.

The interface includes a responsive movie catalogue, dedicated movie details view, and a saved-movies page. Shared application state is managed with React Context and `useReducer`.

## Features

### Movie search and discovery
- Search movies by title using the TMDB API.
- Display search results in a responsive grid.
- Show loading, error, offline, and no-results states.
- Display movie posters and backdrop imagery.

### Movie details
- View movie overview, release date, runtime, and rating.
- Display genres, director, writer, and selected cast members.
- Explore recommended movies.
- Navigate between the search results and movie details.

### Saved movies
- Save and unsave movies using a bookmark control.
- View saved titles on a dedicated page.
- Remove individual saved movies or clear the saved list.

### User experience
- Responsive layouts for mobile and desktop.
- Sidebar navigation between Home and Saved Movies.
- Loading indicators and toast notifications.
- Horizontal carousel for recommended movies.
- Dark interface with reusable movie and information components.

## Tech Stack

| Area | Technologies |
|---|---|
| UI | React 19 |
| Language | TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS 4 |
| State management | React Context API, `useReducer` |
| API | TMDB REST API |
| Notifications | React Hot Toast |
| Icons | React Icons |

## Application Architecture

The project separates shared state, API communication, reusable UI, and page-level components.

- **Movie Context:** provides shared movie state and dispatch throughout the application.
- **Reducer:** handles search lifecycle, query updates, selected movie details, saved movies, and current page state.
- **API service:** contains functions for movie search and movie details/recommendations requests.
- **Custom hook:** `useMovieDetails` coordinates loading movie details and updating application state.
- **Pages and components:** separate Home, Movie Details, and Saved Movies views from reusable cards, navigation, search, and loading components.

## Project Structure

```text
src/
├── assets/          # Static image assets
├── components/      # Search, movie cards, sidebar, loaders, and UI
├── context/         # Movie Context and reducer
├── hooks/           # Custom hooks
├── pages/           # Home, Movie Details, Saved Movies
├── services/        # TMDB API requests
├── types/           # TypeScript interfaces and actions
├── utils/           # Date formatting utilities
├── App.tsx
├── index.css
└── main.tsx
```

## Getting Started

### Prerequisites
- Node.js
- npm
- A TMDB API Read Access Token

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd movie-explorer
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the TMDB API token

Create a `.env` file in the project root:

```env
VITE_TMDB_TOKEN=your_tmdb_api_read_access_token
```

Get an API Read Access Token from your TMDB account settings. The application reads this variable in `src/services/movieApi.ts`.

**Security note:** Vite exposes variables prefixed with `VITE_` in the client-side bundle. Use a TMDB token intended for client-side use, and do not put private server credentials or unrelated secrets in `VITE_` variables.

### 4. Start the development server

```bash
npm run dev
```

Open the local URL provided by Vite.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Run TypeScript build checks and create the production bundle |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Deployment

For deployment on Netlify or another Vite-compatible hosting provider, add the following environment variable in the project’s deployment settings:

```env
VITE_TMDB_TOKEN=your_tmdb_api_read_access_token
```

Then trigger a new deployment so the variable is included in the build.

## Current Limitations

- Saved movies are stored in React application state and are not persisted after a page refresh.
- Search is based on movie titles; genre filtering and pagination are not implemented.
- Sidebar items such as Top Rated, Popular, Now Playing, and Settings are currently marked as coming soon.
- The application uses TMDB data and requires a valid API token and an internet connection.

## What I Practiced

- Managing shared state with React Context and `useReducer`.
- Defining typed state, actions, and API response models with TypeScript.
- Fetching data from a REST API with `async`/`await` and `Promise.all`.
- Building reusable components and a custom hook.
- Handling loading, error, offline, and empty states.
- Creating responsive layouts with Tailwind CSS.
- Coordinating page-level views through shared application state.

## Live Demo

[https://movieexplorerbym.netlify.app/](https://movieexplorerbym.netlify.app/)

---

<div align="center">

Built with React, TypeScript, and TMDB.

</div>
