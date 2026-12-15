# Tēnā Koe

A thank-you message board. People write a short thank-you with their name, and it shows up on a shared timeline for everyone to read. "Tēnā koe" is a te reo Māori greeting, often used to say thanks.

Built in two days (5–6 Nov 2026) as a group project at [Dev Academy Aotearoa](https://devacademy.co.nz), with [Chris Barclay](https://github.com/Chris-Barclay-git) and [Dave Lepou](https://github.com/dave-lepou).

## Screenshots

![The timeline of thank-you messages](docs/screenshots/timeline.jpg)

![The form for writing a thank-you](docs/screenshots/write-a-message.jpg)

## What it does

- **Timeline:** shows every thank-you message with who wrote it.
- **Write a message:** a form for your name and message, which saves it to the database and clears itself, ready for the next one.
- An Express API with `GET` and `POST` routes for messages, stored in SQLite.

## My part

- Set up the database: the `messages` migration and the seed data.
- Built the React routes and the home page.
- Built the **Timeline** page and **Message** component, using React Query to load and cache the messages.
- Built the **form page** that posts a new message, using a React Query mutation.
- Merged the team's pull requests and finished off the MVP.

## Built with

React · TypeScript · React Query · React Router · Vite · Express · Knex · SQLite · Sass

## Run it locally

```bash
npm install
npm run knex migrate:latest
npm run knex seed:run
npm run dev
```

Open <http://localhost:5173>.

## Credit

Originally built in the Dev Academy cohort's GitHub ([Koanga-2026/tena-koe](https://github.com/Koanga-2026/tena-koe)). The full history is kept here so everyone's commits still show.
