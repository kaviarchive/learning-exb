# Setting up Typescript for Express

Reference link: [LogRocket](https://blog.logrocket.com/how-to-set-up-node-typescript-express/#generating-typescript-configuration-file-tsconfigjson)

Prerequisite: 

- Init npm and install express.

- Create `src/` directory for code (used by TS).


Install TypeScript:

```
npm i -D typescript @types/express @types/node
```

Generate TypeScript config:

```
npx tsc --init
```

Uncomment the following code and change `outdir` value to `./dist` in `tsconfig.json`:

```
{
  "compilerOptions": {
    ...
    "outDir": "./dist"
    ...
  }
}
```

TypeScript will compile from `src/` to `dist/`

Then set the `main` field in `package.json` to `dist/index.js`:

```
{
  ...
  "main": "./dist/index.js"
  ...
}
```

Create `src/index.ts`:

```
// src/index.ts
import express, { Express, Request, Response } from "express";

const app: Express = express();
const port = 3000;

app.get("/", (req: Request, res: Response) => {
  res.send("Express + TypeScript Server");
});

app.listen(port, () => {
  console.log(`[server]: Server is running at http://localhost:${port}`);
});
```

Difference of this from the regular `index.js` is the inclusion of type annotations.

However, you cannot run `.tsx` files with `node` directly. To do so, we must install and use `ts-node` (and `nodemon` & `concurrency` for code watch):

```
npm i -D ts-node nodemon concurrently
```

Then update npm scripts in `package.json` for easily running production, build and dev:

```
{
  "scripts": {
    "build": "npx tsc",
    "start": "node dist/index.js",
    "dev": "nodemon src/index.ts"
  }
}
```

Setup nodemon for TS code watch. Edit `nodemon.json`:

```
{
  "watch": ["src"],
  "ext": "ts",
  "exec": "concurrently \"npx tsc --watch\" \"ts-node src/index.ts\""
}
```

Setting up path aliases: [LogRocket](https://blog.logrocket.com/how-to-set-up-node-typescript-express/#generating-typescript-configuration-file-tsconfigjson)
