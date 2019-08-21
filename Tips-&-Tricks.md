* Running Mocha tests in TypeScript without compiling:

```
 "testify.additionalArgs": "-r ts-node/register"
```

* Skipping uninteresting code when debugging (e.g. node modules and node internals):

```
 "testify.skipFiles": [
   "<node_internals>/**/*.js",
   "${workspaceFolder}/node_modules/**/*.js",
 ],
```