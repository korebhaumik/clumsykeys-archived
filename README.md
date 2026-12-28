# Clumsy Keys

> [!WARNING]
> **This project has been archived and is no longer maintained.** It has moved to a new home:
>
> - **Web app:** https://clumsykeys.vercel.app
> - **GitHub:** https://github.com/korebhaumik/clumsykeys

Clumsy Keys is a fun and interactive typing test that helps you improve your typing speed and accuracy.

<img width="1392" alt="Clumsy Keys typing test" src="https://github.com/korebhaumik/clumsykeys-archived/assets/106856064/529757ae-e126-45c7-94de-0d79b854f3e6">
<img width="1392" alt="Clumsy Keys results page" src="https://github.com/korebhaumik/clumsykeys-archived/assets/106856064/9b113e55-3ef2-4cb4-a6b0-20d85f78560a">

## Features

- Typing speed (WPM) and accuracy tracking
- Timed, word count and quote tests, with optional punctuation and numbers
- English, JavaScript and Python word lists
- Charts of your speed, accuracy and errors after each test
- GitHub and Google sign-in, personal bests and leaderboards

## Built with

[SvelteKit](https://svelte.dev/docs/kit), [TypeScript](https://www.typescriptlang.org/), [Tailwind CSS](https://tailwindcss.com), [Chart.js](https://www.chartjs.org/), [Supabase](https://supabase.com) and [Vercel](https://vercel.com).

## Running locally

You will need [pnpm](https://pnpm.io) and a [Supabase](https://supabase.com) project.

1. Install the dependencies:

   ```bash
   pnpm install
   ```

2. Create a `.env` file in the project root:

   ```bash
   PUBLIC_SUPABASE_URL=
   PUBLIC_SUPABASE_ANON_KEY=
   ```

3. Start the dev server, then open [localhost:5173](http://localhost:5173):

   ```bash
   pnpm dev
   ```
