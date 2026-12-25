<h1 align="left">Hey, I'm Gabriel 👋</h1>

<p align="left">
  🎓 Software Engineering student at Anhembi Morumbi<br>
  💻 Building full-stack & backend projects with Python, Java, Flask, PostgreSQL, and Flet<br>
  💪 Bodybuilder & tech enthusiast
</p>

## About Me

<img src="koi/koi.gif" width="200" align="right" alt="My koi" />

I'm a self-taught developer and Software Engineering student. I balance my degree, coding sessions, heavy training, and a full-time job as a receptionist. Since I started programming, I've focused on learning by building real projects instead of only following tutorials.

> 💡 Learning by building.

<br clear="right" />

## Featured Project

<a href="https://github.com/angeLoon77/Backbone-APP">
  <img src="https://raw.githubusercontent.com/angeLoon77/Backbone-APP/main/assets/icon.png" width="100" align="left" alt="Backbone icon" />
</a>

### [Backbone (App)](https://github.com/angeLoon77/Backbone-APP) & [API](https://github.com/angeLoon77/Backbone-API)

A workout tracker for Android and desktop that I'm building solo (currently v1.4a). Instead of typing each record by hand, you paste your whole workout as plain text—in the format I already use to log my training—and the app extracts everything automatically.

<br clear="left" />

**What it does**
- Parses free-text workouts (exercises, sets, reps, weights, tags) with a custom regex-based parser and reports unparsed logs in the background to improve coverage.
- Detects personal records (PRs) automatically, organizes them per exercise, and suggests the next objective for each lift.
- Connects a Flet front-end to a **Flask REST API** backed by **PostgreSQL** (Neon), keeping accounts, PRs, and language preferences in sync.
- Runs on mobile and desktop with signed-token authentication (`itsdangerous`) and a PT/EN interface.

**What I learned building it**
- Migrating an application from a local SQLite database to a client-server architecture.
- Building and deploying a backend API with Flask and Docker (hosted on Render), using signed-token authentication (`itsdangerous`) and `bcrypt`.
- Protecting the API with per-user and per-IP rate limiting (Flask-Limiter), including reading the real client IP behind Render's proxy (`ProxyFix`).
- Keeping the Flet UI responsive with background threads, busy-state guards, and consistent validation and error handling across HTTP status codes (`400`, `401`, `409`, `429`).
- Designing a regex parser for edge cases (decimal weights, one-sided reps, failure/warmup tags) with background parser-failure telemetry.
- Adding PT/EN internationalization (`i18n` JSON locales) persisted per user in the API.

*Tech: Python, Flet, Flask, PostgreSQL, Docker, REST APIs, Flask-Limiter, Regex, i18n*

## Spoken Languages

🇧🇷 Portuguese – Native<br>
🇬🇧 English – C1<br>

## Languages & Technologies

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="Python" title="Python" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/flask/flask-original.svg" height="40" alt="Flask" title="Flask" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="40" alt="SQL / PostgreSQL" title="PostgreSQL" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="40" alt="Docker" title="Docker" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="40" alt="Git" title="Git" />
</p>
