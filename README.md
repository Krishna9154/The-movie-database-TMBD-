# Movie discovery with TMDB

I built this React app to browse popular movies, search by title and open a movie's details. It uses Vite, React Router, Redux Toolkit, Axios and Tailwind CSS.

![Local preview of the movie search component before a query](movie-search.png)

## Try a search

Open `/search` and type a title. The [search page](src/pages/Search.jsx) waits one second after the last change before requesting results. Each new keystroke cancels the pending timer. Pressing **Search** submits immediately.

Each [result](src/components/SearchItem.jsx) links to `/detail/:id` using the movie ID from TMDB. The [router](src/App.jsx) loads the search and detail pages on demand.

## Run locally

Use Node.js 22.12+ and a [TMDB API key](https://www.themoviedb.org/settings/api).

```sh
git clone https://github.com/Krishna9154/The-movie-database-TMBD-.git
cd The-movie-database-TMBD-
npm install
```

Create `.env.local` beside `package.json` with your TMDB v3 key.

```dotenv
VITE_TMDB_KEY=your_tmdb_api_key
```

Run `npm run dev` and open the URL printed by Vite. Restart the server after changing the key. Vite includes client variables in the browser bundle, so keep private credentials out of them.

## TMDB requests

The [API module](src/api/tmdbAPI.js) sends GET requests to `https://api.themoviedb.org/3` with the `api_key` parameter.

| Endpoint | Used for |
| --- | --- |
| `/movie/popular`, `/movie/top_rated`, `/movie/upcoming` | Browse movie lists |
| `/trending/movie/day` | See today's trending movies |
| `/search/movie?query=Arrival` | Find titles and read the results array |
| `/movie/{id}` | Fetch details for one movie |

To check the debounce, open the browser's Network panel, filter for `search/movie`, then type **Arrival** quickly without submitting. Expect one request after you pause. If TMDB returns 401, check the key and restart Vite.

## Other commands

- `npm run lint` checks the source with ESLint.
- `npm run build` creates a production build in `dist/`.
- `npm run preview` serves that build locally.

The genre labels on the search screen are currently visual only.

This product uses the TMDB API but is not endorsed or certified by TMDB.
