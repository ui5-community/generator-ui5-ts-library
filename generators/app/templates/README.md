# UI5 Library <%= namespace %>

Insert the purpose of this project and some interesting info here...

## Description

This app demonstrates a TypeScript setup for developing UI5 libraries. The central entry point for all information about using TypeScript with UI5 is at [https://sap.github.io/ui5-typescript](https://sap.github.io/ui5-typescript).

**The template is inspired by the [`SAP-samples/ui5-typescript-control-library`](https://github.com/SAP-samples/ui5-typescript-control-library) project. It explains how this setup is created and how all the bits and pieces fit together.**

## Requirements

Either [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/) for dependency management.

## Preparation

Use `npm` (or `yarn`) to install the dependencies:

```sh
npm install
```

(To use yarn, just do `yarn` instead.)

## Run the Library

Execute the following command to run the library locally for development in watch mode (the browser reloads the app automatically when there are changes in the source code):

```sh
npm start
```

As shown in the terminal after executing this command, the app is then running on http://localhost:8080/. A browser window with the URL pointing to your controls' test page should automatically open.

(When using yarn, do `yarn start` instead.)

## Debug the Library

In the browser, you can directly debug the original TypeScript code, which is supplied via sourcemaps (need to be enabled in the browser's developer console if it does not work straight away). If the browser doesn't automatically jump to the TypeScript code when setting breakpoints, use e.g. `Ctrl`/`Cmd` + `P` in Chrome to open the `*.ts` file you want to debug.

## Build the Library

### Unoptimized (but quick)

Execute the following command to build the project and get an app that can be deployed:

```sh
npm run build
```

The result is placed into the `dist` folder. To start the generated package, just run

```sh
npm run start:dist
```

Note that HTML page still loads the UI5 framework from the relative URL `resources/...`, which does not physically exist, but is only provided dynamically by the UI5 tooling. So for an actual deployment you should change this URL to either [the CDN](https://sdk.openui5.org/#/topic/2d3eb2f322ea4a82983c1c62a33ec4ae) or your local deployment of UI5.

(When using yarn, do `yarn build` and `yarn start:dist` instead.)

## Test the Library

To run all tests, do:

```sh
npm test
```

This includes linting and running the QUnit tests headless with code coverage, using [ui5-test-runner](https://www.npmjs.com/package/ui5-test-runner). It starts its own server with code instrumentation on port 8081 (`npm run start-coverage`), so it does not interfere with a development server you may have running via `npm start`. After the tests have completed, the task ends, so this can be used for automated tests in a continuous integration scenario. The coverage report can be found in `coverage/lcov-report/index.html`, the test report in `report/report.html`.

The tests are executed in a Chrome browser controlled by [puppeteer](https://pptr.dev/). As this project disables npm install scripts (see `.npmrc`), the browser is not downloaded during `npm install`, but by the `test-browser` script, which is run automatically before the tests (it does nothing when the browser is already present).

To run the tests against an already running server, use:

- `npm run test-runner` while `npm start` is running (without coverage)
- `npm run test-runner-coverage` while `npm run start-coverage` is running (with coverage)

To run the tests interactively in your browser, use `npm run testsuite`.

## Check the Code

Do the following to run a TypeScript check:

```sh
npm run ts-typecheck
```

Before checking, it (re-)generates the TypeScript interfaces for the control API methods (`*.gen.d.ts` files, see `npm run build:ts-interfaces`), which are otherwise only generated while `npm start` is running. This checks the libraries code for any type errors (but will also complain in case of fundamental syntax issues which break the parsing).

To lint the TypeScript code, do:

```sh
npm run lint
```

(Again, when using yarn, do `yarn ts-typecheck` and `yarn lint` instead.)

## License

This project is licensed under the Apache Software License, version 2.0 except as noted otherwise in the [LICENSE](LICENSE) file.

---

###### This template is provided to you by Wouter Lemaire and contributors :wink:
