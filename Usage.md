## Usage

-   [Installation](#installation)
-   [Writing tests](#writing-tests)
-   [Running tests](#running-tests)
-   [Configuration](#configuration)

### Installation

Install with your preferred package manager.

```
yarn install -D alcides
```

```
npm install --save-dev alcides
```

### Writing tests

Assertions are provided internally from [Chai](https://www.npmjs.com/package/chai).

```typescript
/* tests/example.test.ts */
suite('Example test suite.', () => {
    interface State {
        message?: string
    }

    /* Called before each test is run */
    setUp((): State => {
        return { message: 'QWERTY' }
    })

    /* Called after each test is run */
    tearDown((state: State) => {
        delete state.message
    })

    /* defines a test case */
    test('Message equals QWERTY', ({ message }: State) => {
        assert.deepEqual(message, 'QWERTY')
    })
})
```

```javascript
/* tests/example.test.js */
suite('Example test suite.', () => {
    setUp(() => {
        return { message: 'QWERTY' }
    })

    tearDown((state) => {
        delete state.message
    })

    test('Message equals QWERTY', ({ message }) => {
        assert.deepEqual(message, 'QWERTY')
    })
})
```

### Running tests

Execute the test runner with your package manager

```
npm exec alcides
```

```
yarn alcides
```

You might consider adding a test script to your package.json

```json
{
  "scripts": {
    "test": "alcides"
}
```

### Configuration

Several options are offered to configure the runner. This can be done via command-line arguments or in a file.

```typescript
/* The config interface. */
interface Config {
    /* a list of test files or globs use to match test files */
    include: string | Array<string>

    /* Set to false to show errors only.*/
    verbose: boolean

    /* maximum run time for each test.*/
    timeout: number

    /* determines whether tests should be run in parallel.*/
    parallel: boolean

    /* number of workers used when runnning in parallel.*/
    workers: number

    /* determines whether the runner should run once or monitor for changes.*/
    watch: boolean

    /* a list of files to watch. */
    files: string | Array<string>
}
```

The following are the defaults for all options.

```typescript
/* Defaults */
const config: Config = {
    include: ['tests/**/*.js', 'test/**/*.js'],
    verbose: true,
    timeout: 1000,

    watch: false,
    files: [],

    parallel: false,
    workers: 0,
}
```

#### Configuration via files

These options can be set in one of the following files:

-   A JSON file named `.alcides.json` or `alcides.json`.
    ```json
    {
        "include": "tests"
    }
    ```
-   A JavaScript file named `.alcides.js` or `alcides.config.js` exporting the values. <br/>
    CommonJs modules.
    ```javascript
    module.exports = {
        // options ...
    }
    ```
    ES Modules. Projects with `"type"="module"` set in their package.json
    ```javascript
    export default {
        // options ...
    }
    ```
-   In the project's `package.json` with the key `alcides`.
    ```json
    {
        "alcides": {
            "timeout": 2000
        }
    }
    ```

#### Configuration via arguments

All the options can be overridden via command-line arguments.
Run the following command for reference.

```bash
alcides --help
```