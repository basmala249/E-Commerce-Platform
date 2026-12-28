# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

## Requirements

- **Node.js**: 24 LTS recommended. The minimum for this guide is 22.12. Download it from [nodejs.org](https://nodejs.org).
- **npm**: installed together with Node.js.

Check your versions:

```bash
node -v
npm -v
```

## Getting started

Run these commands in the project folder (the one that contains `package.json`):

```bash
npm install     # downloads the dependencies into node_modules/
npm run dev     # starts the development server
```

Open the address shown in the terminal, usually <http://localhost:5173>. Press `Ctrl + C` to stop the server.

### Creating a new project instead

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
npm run dev
```

## About `node_modules`

- `npm install` creates this folder. Do not edit it by hand.
- Do not commit it to Git. Keep `node_modules` listed in `.gitignore`.
- Do commit `package.json` and `package-lock.json`.
- If the installation breaks, delete the `node_modules` folder and run `npm install` again.

## Plugins

Two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev and build performance. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules. Install `oxlint-tsgolint`:

```bash
npm install -D oxlint-tsgolint
```

Then edit `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.
