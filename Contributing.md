# IDE Setup
There are no real IDE setup requirements though I will ask that you install/enable code formatters and code linters, specifically Prettier and ESLint. Git hooks have been added to the project that should cover you when you push a commit though some extra safety checks couldn’t hurt.

# Project Overview
Minimon is a monorepo comprised of three primary packages:

- `@ahmic/minimon-core`
- `@ahmic/minimon-client`
- `@ahmic/minimon-server`

## Minimon Core
The `@ahmic/minimon-core` package contains all the types and constants that are shared between the `@ahmic/minimon-client` and `@ahmic/minimon-server` packages. Since it’s primarily just types, the package is built with tsc as it provides good enough build performance.

## Minimon Client
The `@ahmic/minimon-client` package contains the React web app that displays the data being streamed from the server. The package was bootstrapped with `react-scripts` and then the build process was overridden with `@craco/craco` to use `esbuild` for much higher build performance.

## Minimon Server
TODO: Finsih

# Code Style
TODO: Finish

# Linting
TODO: Finish

# Testing
TODO: Finish

# Performance
TODO: Finish