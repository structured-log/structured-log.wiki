structured-log is a logging framework for JavaScript that allows you to log to the console, files, over HTTP and other channels. The *structured* part of the name comes from the fact that the parameters that are used to build the log message are also preserved in a structured way, rather than destructively squashing them into strings.

### Minimal example

```js
const structuredLog = require('structured-log');

const log = structuredLog.configure()
  .writeTo(new structuredLog.ConsoleSink())
  .create();

log.info('Hello {Name}!', 'Greg');
```

The above code will print the following to the console:

    [Information] Hello Greg!

In addition, the log event will carry the property `{ Name: 'Greg' }` which can be used for filtering or manipulating the log event in the pipeline, or for analysis and correlation in an external system the log events are sent to.