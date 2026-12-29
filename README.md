# Hitech B2B Portal

A B2B storefront for industrial precision components, built with Next.js.

## Features

- Product catalogue and product pages, loaded from a catalogue API
- Solutions, support, about and contact pages
- Login, account and checkout pages

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4

## Run it locally

You need Node.js 24 (see `.nvmrc`).

```bash
git clone https://github.com/Ashutosh-Neupane/Hitech.git
cd Hitech
npm install
cp .env.example .env.local   # then fill in the values
npm run dev
```

Open <http://localhost:3000>.

### Environment variables

| Name | Purpose |
|---|---|
| `CATALOG_API_ORIGIN` | Address of the catalogue API |
| `CATALOG_API_PATH` | Path of the catalogue endpoint |
| `CATALOG_API_AUTHORIZATION` | Authorization header for the catalogue API (server only) |
| `CATALOG_FETCH_NO_STORE` | Turns off caching of catalogue requests |

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Structure

```
src/
├── app/          Routes
├── views/        Page content
├── components/   Navigation, footer and UI
├── services/     Data access
├── lib/api/      API client
└── config/, constants/, data/, types/, utils/
```

## Docker

```bash
docker compose up --build
```
