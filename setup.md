# Setup and local development

## Requirements

- Node.js 20 or newer
- npm
- A MongoDB database, if review submissions are used

## Install

```bash
git clone https://github.com/Qasim-Jakhar/Color-Converter.git
cd Color-Converter
npm install
```

## Environment variables

Create a `.env.local` file in the project root:

```dotenv
CHROMEXA_DB_MONGODB_URI=mongodb://127.0.0.1:27017/chromexa
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

`CHROMEXA_DB_MONGODB_URI` is used to connect the review system to MongoDB.
`NEXT_PUBLIC_SITE_URL` is used for canonical and Open Graph URLs.

## Run locally

```bash
npm run dev
```

Open `http://localhost:3000`.

## Quality checks

```bash
npm run lint
npm run build
```

The production server can then be started with:

```bash
npm start
```
