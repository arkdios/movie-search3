# Movie Search, stage 3 of 3: the full app

Search movies, make an account and save a watchlist. One Express server runs the API and serves
the built React client.

CMPT 315 at MacEwan University, built from the course starter files.

| Stage | Repo | What it adds |
|---|---|---|
| 1 | [movie-search](https://github.com/arkdios/movie-search) | React client |
| 2 | [movie-search2](https://github.com/arkdios/movie-search2) | Express API, login, saved watchlist |
| **3** | **movie-search3** | **One deployable app, login survives a refresh** |

![Movie Search login page](docs/screenshot.png)

Live app: https://movie-search3.onrender.com/ (free server, so the first load can take about a minute)

## How it works

- Passwords are hashed with bcrypt. The login is kept in a session cookie for 2 hours.
- Every watchlist route needs a login, and each user sees only their own movies.
- The server refuses duplicate movies and checks usernames, passwords and movie data.
- Four report routes: recent, search by title, by year, and count.

## Stack

React 19, Vite, React Router, Express 5, express-session, bcrypt, MongoDB with Mongoose, OMDb API.

## Run it

Make a `.env` file in the repo folder (it is in `.gitignore`):

```
MONGODB_URI=your MongoDB connection string
SESSION_SECRET=any long random text
VITE_OMDB_API_KEY=your OMDb key
```

```sh
npm install
npm run build
npm run dev
```

Open http://localhost:5173. `npm run dev` starts the server (port 3001) and the client together.
