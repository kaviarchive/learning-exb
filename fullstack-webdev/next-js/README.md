# Setting up Next.js

Installation:

```
npx create-next-app@latest
```

Start commands:

- `next dev` - Dev mode.
- `next build` - Build for production.
- `next start` - Start production server.
- `next lint` - Set-up built in Next.js linting with ESLint.

Server accessible at: [localhost:3000/](http://localhost:3000).

Preset uses `next/font`. Optimizes loading of Vercel's [Geist](https://vercel.com/font) font family.

*Deploy on Vercel for free (First website only).*

## File-system Routing

Create the `app` directory in the `src` directory of the project. 

The folders in here directly correspond to the URL that will be entered into the address bar.

Each of these folders will should contain a `page.tsx` and `layout.tsx`.

## `public` and `src` Folders

You can create `public/` at the root of your project to store static websites.

You can also create `src/` to seperate your code from configuration files.

## TypeScript VSCode plugin

1. Search for TypeScript in the command palette.

2. Select "TypeScript: Select TypeScript Version".

3. Select "Use Workspace Version"


