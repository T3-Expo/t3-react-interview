# T3 React Interview

Welcome! In this exercise you will build a small **component library** from a design.
Our designer will share an image of the design with you and work alongside you.
You are welcome to use AI tools (Copilot, Claude, ChatGPT, Cursor, etc.).

## Getting started

### 1. Install Node.js

You need **Node.js 22 or newer** (20.19+ also works). Check what you have:

```bash
node -v
```

If it is missing or older, download the LTS version from <https://nodejs.org>.
(If you use `nvm`, just run `nvm use` in this folder.)

### 2. Clone and install

```bash
git clone <this-repo-url>
cd t3-react-interview
npm install
```

### 3. Run it

```bash
npm start
```

Your browser opens to <http://localhost:5173> automatically. If it does not, open that URL yourself.
Edits to files in `src/` show up in the browser instantly.

## Useful commands

| Command         | What it does                                  |
| --------------- | --------------------------------------------- |
| `npm start`     | Start the dev server (same as `npm run dev`)  |
| `npm run build` | Type-check and build for production           |
| `npm run lint`  | Lint the code                                 |

## Where to work

- `src/App.tsx` is the page you see in the browser. Use it to show off your components.
- Put your components wherever makes sense to you (for example `src/components/`).
- Add any libraries you like with `npm install <package>`.

## Stack

React 19, TypeScript, and [Vite](https://vite.dev). Nothing else is set up, so how you style and structure things is up to you.

## Troubleshooting

- **`npm install` fails or the app will not start:** check `node -v` is 22+ (or 20.19+).
- **Port 5173 is already in use:** Vite will pick the next free port and print it in the terminal.
