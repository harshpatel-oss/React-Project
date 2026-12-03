# React Movie App - Full Project and Workflow Explanation

## 1. Project overview

This project is a browser-based movie application built with React and Vite. It allows users to:

- View currently popular movies returned by The Movie Database (TMDB).
- Search for movies by title.
- Open a separate favorites page.
- Add or remove movies from a favorites list.
- Preserve favorites between browser sessions using `localStorage`.

The application has no custom backend. React makes HTTP requests directly to the TMDB REST API, and the browser stores the favorites.

The main technologies are:

| Technology | Purpose |
|---|---|
| React 19 | Builds reusable UI components and manages application state. |
| React DOM | Mounts React into the browser's HTML document. |
| React Router DOM | Provides client-side navigation for `/` and `/favorites`. |
| Vite | Runs the development server, processes modules, and creates production builds. |
| TMDB API | Supplies popular-movie and movie-search data. |
| Browser localStorage | Persists the favorites list. |
| ESLint | Checks JavaScript and JSX for common errors and React issues. |

## 2. Project structure

```text
React-project/
|-- explaination.md
`-- frontend/
    |-- .env
    |-- .gitignore
    |-- README.md
    |-- eslint.config.js
    |-- index.html
    |-- package.json
    |-- package-lock.json
    |-- vite.config.js
    |-- public/
    |   |-- favicon.svg
    |   `-- icons.svg
    |-- dist/
    |   |-- index.html
    |   |-- favicon.svg
    |   |-- icons.svg
    |   `-- assets/
    |       |-- index-<hash>.css
    |       `-- index-<hash>.js
    `-- src/
        |-- App.jsx
        |-- main.jsx
        |-- assets/
        |   |-- hero.png
        |   |-- react.svg
        |   `-- vite.svg
        |-- components/
        |   |-- MovieCard.jsx
        |   `-- NavBar.jsx
        |-- contexts/
        |   `-- MovieContext.jsx
        |-- css/
        |   |-- App.css
        |   |-- Favorites.css
        |   |-- Home.css
        |   |-- MovieCard.css
        |   |-- NavBar.css
        |   `-- index.css
        |-- pages/
        |   |-- Favorites.jsx
        |   `-- Home.jsx
        `-- services/
            `-- api.js
```

## 3. Complete runtime workflow

### 3.1 Application startup

1. The browser requests `frontend/index.html`.
2. `index.html` creates a `<div id="root"></div>` element.
3. It loads `/src/main.jsx` as an ES module.
4. `main.jsx` imports the global stylesheet and `App.jsx`.
5. `createRoot(...)` creates a React root for the `root` DOM element.
6. React mounts `App` inside `StrictMode` and `BrowserRouter`.
7. `BrowserRouter` reads the current URL and allows `App.jsx` to select a route.
8. `MovieProvider` supplies favorites state to every component inside it.
9. `NavBar` is displayed globally above the route content.
10. React Router displays `Home` for `/` or `Favorites` for `/favorites`.

### 3.2 Initial popular-movies workflow

1. `Home` first initializes `searchQuery` as an empty string.
2. `movies` starts as an empty array.
3. `error` starts as `null`.
4. `loading` starts as `true`.
5. The `useEffect` with `[]` runs once after the Home component mounts.
6. `loadPopularMovies()` calls `getPopularMovies()` from `src/services/api.js`.
7. `api.js` reads the TMDB key and base URL from Vite environment variables.
8. The browser sends a GET request to TMDB's `/movie/popular` endpoint.
9. The response JSON is parsed and `data.results` is returned.
10. `Home` stores the result in `movies`.
11. The `finally` block sets `loading` to `false`.
12. `Home` maps over `movies` and renders one `MovieCard` for each movie.

If the request fails, `error` is set to `"Failed to load movies..."`, the loading state ends, and the error message is rendered.

### 3.3 Search workflow

1. The user types a query into the controlled search input.
2. `onChange` updates `searchQuery` through `setSearchQuery`.
3. Submitting the form calls `handleSearch`.
4. `handleSearch` first calls `preventDefault()` so the browser does not reload the page.
5. It rejects an empty or whitespace-only query.
6. It refuses to start a second search while `loading` is true.
7. It sets `loading` to `true`, displays "Loading...", and calls `searchMovies(searchQuery)`.
8. `searchMovies` constructs a TMDB search URL and URL-encodes the query.
9. TMDB returns matching movies in `data.results`.
10. `setMovies(searchResults)` replaces the popular-movie list with search results.
11. `setError(null)` removes any previous error.
12. `finally` sets `loading` to `false`.
13. The search result cards are displayed in the same movie grid.

### 3.4 Add-to-favorites workflow

1. `MovieCard` reads `isFavorite`, `addToFavorites`, and `removeFromFavorites` from `MovieContext`.
2. `isFavorite(movie.id)` checks whether the current movie exists in the favorites array.
3. The favorite button receives an active red style if the movie is already in favorites.
4. Clicking the heart calls `onFavoriteClick`.
5. `preventDefault()` prevents any parent-link behavior.
6. If the movie is already a favorite, `removeFromFavorites(movie.id)` is called.
7. Otherwise, `addToFavorites(movie)` is called.
8. The context updates the `favorites` state.
9. React re-renders every context consumer, including the card and the Favorites page.
10. A separate `useEffect` in `MovieProvider` writes the updated array to `localStorage`.

### 3.5 Remove-from-favorites workflow

`removeFromFavorites(movieId)` filters out each movie whose `id` does not match `movieId`. It uses loose equality (`!=`) instead of strict equality, but TMDB movie IDs are numeric in this application.

When a favorite is removed:

- The heart becomes inactive.
- The movie is removed from the Favorites page.
- The browser stores the new array in `localStorage`.

### 3.6 Reload and persistence workflow

1. `MovieProvider` first initializes `favorites` as an empty array.
2. After mounting, it reads `"favorites"` from `localStorage`.
3. If stored JSON exists, `JSON.parse` converts it back into a JavaScript array.
4. The parsed array is assigned to the favorites state.
5. Whenever `favorites` changes, a second effect writes `JSON.stringify(favorites)` back to `localStorage`.

This preserves favorites after refreshing or reopening the application in the same browser.

### 3.7 Navigation workflow

- `Link to="/"` navigates to the Home route without a full browser reload.
- `Link to="/favorites"` navigates to the Favorites route.
- `Routes` compares the current URL with `<Route>` definitions.
- `/` renders `Home`.
- `/favorites` renders `Favorites`.
- No route matches 404 route: the application would display no route content.

## 4. File-by-file source explanation

### 4.1 `frontend/index.html`

This is the HTML shell used by Vite.

Important parts:

- `<!doctype html>` enables standards mode.
- `lang="en"` specifies the document language.
- `<meta charset="UTF-8" />` supports normal Unicode text.
- The viewport meta tag allows responsive layouts on mobile devices.
- `/favicon.svg` loads the browser tab icon.
- `<title>frontend</title>` is the current document title.
- `<div id="root"></div>` is the container into which React renders.
- `<script type="module" src="/src/main.jsx"></script>` starts the React application.

### 4.2 `frontend/src/main.jsx`

This is the JavaScript entry point.

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './css/index.css'
import App from './App.jsx'
import {BrowserRouter} from 'react-router-dom'
```

- `StrictMode` enables extra development-only checks. It can run certain effects twice in development.
- `createRoot` creates the modern React root API.
- The index stylesheet provides global browser styles.
- `App` supplies the application component tree.
- `BrowserRouter` enables route navigation.

```jsx
createRoot(document.getElementById('root')).render(
```

This finds the `root` element and renders the application into it.

The nesting order is:

```text
StrictMode
  BrowserRouter
    App
```

`BrowserRouter` must wrap `App` so route hooks and `<Link>` components work.

### 4.3 `frontend/src/App.jsx`

`App.jsx` is the top-level application component.

- `App.css` provides layout for the main content area.
- `Favorites` imports the favorites page.
- `Home` imports the popular/search page.
- `Routes` and `Route` configure client-side routing.
- `NavBar` imports the shared navigation bar.
- `MovieProvider` imports the favorites state provider.

The render structure is:

```text
MovieProvider
  NavBar
  <main>
    Routes
      /        -> Home
      /favorites -> Favorites
```

`MovieProvider` is placed outside `NavBar` and the route pages, making favorites available throughout the application.

### 4.4 `frontend/src/services/api.js`

This file is the API abstraction layer.

```js
const API_KEY = import.meta.env.VITE_TMDB_API_KEY;
const BASE_URL = import.meta.env.VITE_TMDB_BASE_URL;
```

Vite replaces `import.meta.env.*` values with environment variables that start with `VITE_`.

#### `getPopularMovies()`

- Sends a GET request to `${BASE_URL}/movie/popular`.
- Includes `api_key` as a query parameter.
- Parses the response using `response.json()`.
- Returns only `data.results`, not the complete TMDB response.

#### `searchMovies(query)`

- Sends a GET request to `${BASE_URL}/search/movie`.
- Includes the API key and search text.
- Uses `encodeURIComponent(query)` so spaces, punctuation, and symbols are safely represented in a URL.
- Parses the JSON response.
- Returns the `results` array.

The functions do not currently check `response.ok`, so an HTTP error such as 401 or 404 can still attempt to read JSON and may behave unexpectedly.

### 4.5 `frontend/src/contexts/MovieContext.jsx`

This file implements global favorites state using the React Context API.

```js
const MovieContext = createContext();
```

This creates a context object. No default value is supplied because `useMovieContext` is intended to be used only below `MovieProvider`.

```js
export const useMovieContext = () => useContext(MovieContext);
```

This custom hook provides a short and reusable way for components to access context.

#### Provider state

`favorites` is state containing an array of complete TMDB movie objects.

#### Load effect

On mount, the provider reads:

```js
localStorage.getItem("favorites")
```

If a value exists, `JSON.parse` restores the array. Invalid or manually corrupted JSON can cause an exception.

#### Save effect

Whenever `favorites` changes, the provider serializes the array:

```js
JSON.stringify(favorites)
```

and stores it in the browser.

#### `addToFavorites(movie)`

Uses the functional state update form:

```js
setFavorites(prev => [...prev, movie])
```

This creates a new array containing the previous values plus the movie. It also avoids overwriting concurrent state updates.

#### `removeFromFavorites(movieId)`

Creates a new array containing only movies whose ID differs from `movieId`.

#### `isFavorite(movieId)`

Uses `favorites.some(...)` to return `true` if at least one stored movie has the matching ID.

#### Provider value

The provider exposes:

- `favorites`
- `addToFavorites`
- `removeFromFavorites`
- `isFavorite`

It does not expose `setFavorites` directly, keeping updates controlled by the two named functions.

### 4.6 `frontend/src/pages/Home.jsx`

This page combines popular-movie loading and title search.

#### State variables

- `searchQuery`: the text currently inside the input.
- `movies`: the movie objects shown in the grid.
- `error`: an optional user-readable error message.
- `loading`: whether an API operation is currently in progress.

#### Initial effect

The `useEffect(..., [])` calls `getPopularMovies()` when the page is mounted.

The sequence is:

1. Call the API.
2. Store results in `movies`.
3. Log and display an error if the request fails.
4. Set `loading` to `false` in every case.

#### Search form

The form:

- Calls `handleSearch` on submission.
- Uses a controlled input whose value comes from React state.
- Updates state through `onChange`.
- Includes a search button.

#### `handleSearch`

The handler:

1. Prevents page reload.
2. Stops on blank input.
3. Stops if a request is already loading.
4. Sets loading to `true`.
5. Calls `searchMovies`.
6. Replaces movie results and clears prior errors.
7. Logs and displays search errors.
8. Stops the loading indicator in `finally`.

#### Rendering

- An error is rendered when `error` is truthy.
- Loading text is rendered during API calls.
- Otherwise, the movies grid is rendered.
- `movies.map(...)` creates a `MovieCard` for each movie.
- `movie.id` is used as the React key.

### 4.7 `frontend/src/pages/Favorites.jsx`

This page reads favorites from `useMovieContext`.

It renders:

- A heading: "Your Favorites".
- A movie grid containing each stored movie.
- One `MovieCard` per favorite.

The existing `if (favorites)` branch is always true because `favorites` is initialized as an array, even when the array is empty. Therefore, the current component usually renders an empty favorites grid rather than the `"No Favorite Movies Yet"` branch. The intended empty-state check should be based on `favorites.length === 0`.

### 4.8 `frontend/src/components/MovieCard.jsx`

This component displays one TMDB movie.

It:

- Uses `useMovieContext` to access favorites operations.
- Calls `isFavorite(movie.id)` to determine whether it should show an active heart.
- Prevents default click behavior.
- Adds or removes the movie based on the favorite state.

The card contains:

- `.movie-poster`: a poster image container.
- `https://image.tmdb.org/t/p/w500${movie.poster_path}`: the TMDB poster URL.
- `.favorite-btn`: a heart button.
- `.movie-info`: the title and release year.

The release year is extracted with:

```js
movie.release_date?.split("-")[0]
```

The optional chaining and `?.` avoid an error if `release_date` is missing. If it exists, `split("-")[0]` extracts the year.

### 4.9 `frontend/src/components/NavBar.jsx`

This component renders the application's top navigation bar.

It contains:

- A brand link to `/`, labeled "Movie App".
- A Home link.
- A Favorites link.

`Link` from React Router changes browser history and renders the matching route without reloading the whole page.

## 5. CSS file-by-file explanation

### 5.1 `frontend/src/css/index.css`

This is the global stylesheet, loaded from `main.jsx`.

It defines:

- The Inter/system font stack.
- Light text on a dark default background.
- Font rendering and anti-aliasing settings.
- Removal of default margin and padding.
- Horizontal overflow prevention.
- Full-width and minimum-height root/body layout.
- Default link and button styles.
- A light-color-scheme override.

The `#root` selector enables the React application to fill the viewport.

### 5.2 `frontend/src/css/App.css`

This stylesheet defines `.main-content`.

It:

- Allows the content area to grow.
- Adds two-rem internal padding.
- Uses border-box sizing.
- Makes the area full width.
- Uses a column flex layout.

### 5.3 `frontend/src/css/Home.css`

This stylesheet controls:

- `.home` page padding and width.
- `.search-form` width, centering, spacing, and layout.
- `.search-input` appearance and focus state.
- `.search-button` styling and hover state.
- Small-screen behavior below 639 pixels.
- `.movies-grid` as a responsive CSS grid.

The grid uses `repeat(auto-fit, minmax(300px, 1fr))`, which creates as many roughly 300-pixel columns as fit and stretches them across the available width.

### 5.4 `frontend/src/css/Favorites.css`

This stylesheet controls:

- Favorites page padding.
- The favorites heading.
- Intended empty-favorites panel styles.
- An empty-state heading and paragraph.
- A fade-and-slide animation.
- Movie-grid card entrance animation.

The `favorites-empty` styles are currently not normally reached because of the truthy-array condition in `Favorites.jsx`.

### 5.5 `frontend/src/css/MovieCard.css`

This stylesheet controls the entire movie card:

- Dark card background.
- Rounded overflow.
- Hover lift effect.
- Two-thirds poster aspect ratio.
- Poster image cropping.
- Gradient overlay.
- Hover overlay visibility.
- Circular favorite button.
- Red active favorite state.
- Title and year layout.
- Mobile adjustments.

It also contains styles for an unused `.rating-select` and `.user-rating`, which do not currently have corresponding JSX in `MovieCard.jsx`.

### 5.6 `frontend/src/css/NavBar.css`

This stylesheet controls:

- Black navigation background.
- Padding and item alignment.
- Brand sizing.
- Link spacing.
- Link hover styling.
- Mobile spacing and font sizing.

## 6. Environment and dependency files

### `frontend/.env`

This file supplies Vite environment variables:

```text
VITE_TMDB_API_KEY=...
VITE_TMDB_BASE_URL=https://api.themoviedb.org/3
```

Vite exposes variables beginning with `VITE_` to browser code. Consequently, the TMDB API key is shipped to the browser and is not secret. A production application should use a backend or a suitably restricted public key.

### `frontend/package.json`

This file is the npm package manifest.

Scripts:

| Script | Command | Purpose |
|---|---|---|
| `dev` | `vite` | Starts the development server. |
| `build` | `vite build` | Creates the production build in `dist`. |
| `lint` | `eslint .` | Lints JavaScript and JSX. |
| `preview` | `vite preview` | Locally previews a production build. |

Runtime dependencies:

- `react`
- `react-dom`
- `react-router-dom`

Development dependencies include Vite, React's Vite plugin, ESLint, React Hooks plugin, React Refresh plugin, globals, and type packages.

### `frontend/package-lock.json`

This npm lockfile records exact resolved dependency versions and package integrity values. It makes dependency installation reproducible and should change when dependencies are installed or updated through npm.

### `frontend/vite.config.js`

This Vite configuration imports `defineConfig` and the React plugin. It enables:

- JSX transformation.
- React Fast Refresh.
- Vite's React build behavior.

No custom server ports, proxies, aliases, or build overrides are configured.

### `frontend/eslint.config.js`

This is the ESLint flat configuration.

It:

- Uses recommended JavaScript rules.
- Ignores the `dist` output folder.
- Applies to JavaScript and JSX files.
- Adds browser globals.
- Enables JSX parsing.
- Enables React Hooks rules.
- Enables Vite React Refresh rules.

This prevents linting generated `dist` files and checks hooks usage and component refresh behavior.

### `frontend/.gitignore`

This file keeps local/generated content out of Git:

- Log and debug files.
- `node_modules`.
- `dist` and `dist-ssr`.
- Editor configuration and operating-system files.
- Environment files.

The final `*.env` pattern ignores environment files.

### `frontend/README.md`

This is the default Vite and React template README. It explains that the project is a React/Vite setup, identifies the official plugins, links React Compiler documentation, and describes optional TypeScript-aware ESLint configuration. It is template documentation rather than project-specific documentation.

## 7. Public and generated assets

### `frontend/public/favicon.svg`

This SVG is copied to the production build as `/favicon.svg`. It is referenced by `index.html` and appears in the browser tab.

### `frontend/public/icons.svg`

This is a public SVG asset available at `/icons.svg`. It is not directly referenced by the current source JSX or HTML.

### `frontend/dist/`

This directory contains Vite's generated production build.

- `dist/index.html` is the built HTML entry document.
- `dist/favicon.svg` and `dist/icons.svg` are copied public assets.
- `dist/assets/` contains bundled, content-hashed JavaScript and CSS.

The `dist` directory is ignored by Git and normally should be regenerated with `npm run build` rather than edited manually.

## 8. Source assets

### `frontend/src/assets/hero.png`

This PNG image is stored in the source asset directory. It is not imported or referenced by the current source files.

### `frontend/src/assets/react.svg`

This is the React logo SVG. It came from the Vite React template and is not currently used by application components.

### `frontend/src/assets/vite.svg`

This is the Vite logo SVG. It came from the Vite template and is not currently used by application components.

## 9. Development and build workflow

Run commands from `frontend`:

```powershell
cd frontend
npm install
npm run dev
```

The development server:

- Reads Vite configuration.
- Loads `.env`.
- Starts the Vite HTTP server.
- Serves `index.html`.
- Transforms JSX and modules on demand.
- Enables hot module replacement.

Typical build workflow:

```powershell
cd frontend
npm run build
npm run preview
```

`npm run build`:

1. Parses and transforms React JSX.
2. Resolves imports.
3. Bundles JavaScript.
4. Processes and optimizes CSS.
5. Hashes asset names.
6. Writes output to `dist`.

`npm run preview` starts a local server for the already-built `dist` folder.

Lint workflow:

```powershell
cd frontend
npm run lint
```

This checks source JavaScript/JSX, including React Hooks and React Refresh rules, while ignoring `dist`.

## 10. React component and data hierarchy

```text
main.jsx
  StrictMode
    BrowserRouter
      App.jsx
        MovieProvider
          NavBar
          main
            Routes
              "/" -> Home
                Search form
                MovieCard[]
              "/favorites" -> Favorites
                Favorite MovieCard[]
```

State ownership:

| State | Owner | Consumers |
|---|---|---|
| `searchQuery` | `Home` | `Home` search input |
| `movies` | `Home` | `Home`, `MovieCard` |
| `error` | `Home` | `Home` error message |
| `loading` | `Home` | `Home` loading/message logic |
| `favorites` | `MovieContext`/`MovieProvider` | `MovieCard`, `Favorites` |

## 11. Data shape

TMDB movie objects commonly contain fields such as:

```js
{
  id: 123,
  title: "Movie title",
  poster_path: "/poster.jpg",
  release_date: "2026-12-03"
}
```

The application reads only:

- `id`
- `title`
- `poster_path`
- `release_date`

`poster_path` is combined with `https://image.tmdb.org/t/p/w500` to form the poster URL.

## 12. Important implementation notes

1. **Favorites empty state:** `Favorites.jsx` should check `favorites.length === 0` instead of `if (favorites)`.
2. **Strict ID comparison:** `removeFromFavorites` and `isFavorite` can use strict equality (`===`) because TMDB IDs are numeric.
3. **API response validation:** API functions should check `response.ok` and throw a descriptive error for failed HTTP responses.
4. **Canceled requests:** A search and initial load can overlap, and no request-abort mechanism is implemented.
5. **localStorage parsing:** JSON restoration should be wrapped in validation or error handling to handle corrupted data.
6. **TMDB key exposure:** `VITE_` variables are visible to users. The key is embedded in browser bundles and should be treated as public or protected by the appropriate backend restriction.
7. **No 404 route:** A route such as `*` could display an explicit not-found page.
8. **Missing image handling:** A missing `poster_path` would create an invalid image URL. A placeholder fallback could improve robustness.
9. **Navigation case:** `App.jsx` imports `NavBar` as `'./components/Navbar'` while the file name is `NavBar.jsx`. This currently uses case-sensitive Windows behavior in a potentially inconsistent way; it is safer to use exactly matching case: `./components/NavBar`.