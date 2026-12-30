# Ryloc Parts

Website for Ryloc: classic Mercedes-Benz restoration parts and subcontract engineering.

<p align="center"><img src="docs/screenshot.png" width="760" alt="Ryloc home page with the cart panel"></p>

## Run it

You need Node.js.

```bash
git clone https://github.com/grey-chair-dev/ryloc.git
cd ryloc
npm install
npm run dev
```

Open <http://localhost:3000>.

## Commands

| Command | Does |
|---|---|
| `npm run build` | Production build |
| `npm run lint` | TypeScript check |

## Content review flags

Client review questions are hidden unless `VITE_SHOW_REVIEW_FLAGS` is set. See [REVIEW-FLAGS-INTEGRATION.md](REVIEW-FLAGS-INTEGRATION.md) and `.env.example`.

Built with Vite, React, Tailwind CSS and Express.
