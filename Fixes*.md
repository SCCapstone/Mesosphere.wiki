### RuntimeError: abort(TypeError: Cannot read properties of undefined (reading 'end')). Build with -s ASSERTIONS=1 for more info.
    at process.abort (/Users/divinewalker/Mesosphere/node_modules/metro-hermes-compiler/src/emhermesc.js:796:13)
    at process.emit (node:events:520:28)
    at process.emit (/usr/local/lib/node_modules/expo-cli/node_modules/source-map-support/source-map-support.js:439:21)
    at processEmit [as emit] (/usr/local/lib/node_modules/expo-cli/node_modules/signal-exit/index.js:199:34)
    at emit (node:internal/process/promises:133:20)
    at processPromiseRejections (node:internal/process/promises:260:27)
    at processTicksAndRejections (node:internal/process/task_queues:97:32)

Node.js v17.4.0


- uninstall current node version & use 16.13.2
- sudo npm install -g n
- sudo n stable
- sudo n 16.13.2