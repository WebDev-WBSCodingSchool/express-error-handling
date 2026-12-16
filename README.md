# Express Error Handling

The starter for the Error handling lesson: an Express 5 app in TypeScript with native ES modules and one route, `GET /`. In development Node runs the `.ts` files directly, and for production TypeScript compiles the project to JavaScript in `dist/`.

## Quick start

You need the latest LTS of Node.js.

```bash
git clone https://github.com/WebDev-WBSCodingSchool/express-error-handling.git
cd express-error-handling
npm install
npm run dev
```

The API listens on `http://localhost:3000`. `GET /` returns `{"message":"Hello, world!"}`.

## Environment variables

The env files are optional. Each script loads its file when it exists, and Node prints a short notice when it doesn't:

| Script        | File                     |
| ------------- | ------------------------ |
| `npm run dev` | `.env.development.local` |
| `npm start`   | `.env.production.local`  |

`PORT` defaults to `3000`. `.gitignore` excludes every `.env` file.

## Project structure

```bash
.
├── package.json          # Scripts, dependencies and the #middleware alias
├── tsconfig.json         # TypeScript configuration
└── src
    ├── app.ts            # Application entry point
    └── middleware        # Shared middleware (#middleware)
        ├── errorHandler.ts
        └── index.ts
```

## Scripts

| Command         | Description                                                                         |
| --------------- | ----------------------------------------------------------------------------------- |
| `npm run dev`   | Run `src/app.ts` with Node, restart on save, read `.env.development.local` if found |
| `npm run build` | Compile `src/` to JavaScript in `dist/`                                             |
| `npm start`     | Run `dist/app.js` after `npm run build`, read `.env.production.local` if found      |
