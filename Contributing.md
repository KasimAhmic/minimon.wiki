# Getting Started
Contributing to Minimon works the same as most other projects; clone, initialize, run, commit.

1. Clone the repo
   - `https://github.com/KasimAhmic/minimon.git`
2. Initialize the project
   - `yarn run init`
3. Start the project in dev mode
   - `yarn start`

# IDE Setup
There are no real IDE setup requirements though I will ask that you install/enable code formatters and code linters, specifically Prettier and ESLint. Git hooks have been added to the project that should cover you when you push a commit though some extra safety checks couldn’t hurt.

## VS Code
There is a `.vscode` folder at the root of the project that contains some basic configuration options for VS Code. It will recommend a handful of extensions such as ESLint and Prettier and will configure Prettier to run on save.

## IntelliJ IDEA/WebStorm
I'm not sure how to include the `.idea` folder in the project so I've opted to leave it out. The JetBrains IDE's have good defaults so you should be good to go out of the box with the exception of Prettier which is a plugin you'll have to install via their plugin store. If anyone knows of a good way to include the `.idea` folder, please feel free to send a PR!

# Project Overview
Minimon is a monorepo comprised of three primary packages:

- `@ahmic/minimon-core`
- `@ahmic/minimon-client`
- `@ahmic/minimon-server`

## Minimon Core
The `@ahmic/minimon-core` package contains all the types and constants that are shared between the `@ahmic/minimon-client` and `@ahmic/minimon-server` packages. Since it’s primarily just types, the package is built with `tsc` as it provides good enough build performance.

## Minimon Client
The `@ahmic/minimon-client` package contains the React web app that displays the data being streamed from the server. The package was bootstrapped with `react-scripts` and then the build process was overridden with `@craco/craco` to use `esbuild` for much higher build performance.

## Minimon Server
The `@ahmic/minimon-server` package contains the Nest server that handles retrieving system vitals and exposing them via RESTful endpoints, as well as serving up the compiled version of client package. System vitals are retrieved using the `systeminformation` package and are served up using `fastify` via the `@nestjs/platform-fastify` package. The compiled version of the client is included in the server build during the build process as a Nest "asset" and is served up with the `@fastify/static` package.

# Code Style
Minimon uses Prettier for code formatting and the style is defined in the `.prettierrc` file at the project root. The version as of July 31, 2022 is below:

```json
{
  "arrowParens": "always",
  "bracketSpacing": true,
  "endOfLine": "lf",
  "jsxSingleQuote": true,
  "printWidth": 110,
  "singleQuote": true,
  "semi": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "useTabs": false
}
```

Ideally, Prettier should be configured to run whenever you save a file so that there is no guess work. If you are unable to do so, Prettier will still run as a pre-commit hook.

# Linting
TODO: Finish

# Testing
TODO: Finish

# Performance
TODO: Finish

# Reference Material

- [Nest Documentation](https://docs.nestjs.com/)
- [React Documentation](https://reactjs.org/docs/getting-started.html)
- [systeminformation Documentation](https://systeminformation.io/gettingstarted.html)
- [Fastify Documentation](https://www.fastify.io/docs/latest/)