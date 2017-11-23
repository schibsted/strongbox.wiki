The general approach, for the time being, is to use the CLI and inject the secrets into your application at startup.

# Node.js

There are two ways to use Strongbox with Node:

1. If you only need readonly access to secrets/configs you can have Strongbox fill in the environment variables (see the [CLI json output docs](Fetch-Secrets-with-the-CLI))and then you can use something like the popular [`getenv`](https://www.npmjs.com/package/getenv) or [`convict` from Mozilla](https://www.npmjs.com/package/convict). Typically you would convert all your configurations from env vars to a native JS object in `./config.js` at the root of the project.
2. Run the CLI directly using Node's [child process](https://nodejs.org/api/child_process.html) module. This gives you full access to Strongbox CLI at the cost of more complexity.
