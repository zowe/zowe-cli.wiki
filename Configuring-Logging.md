Imperative CLI Framework supports [log4js](https://www.npmjs.com/package/log4js) and [winston](https://www.npmjs.com/package/winston) as frameworks for logging. Logging is available after `Imperative.init()` and in your command handlers.

You can direct logs to be written to the same log file that is used by Imperative CLI Framework or to a custom log file that contains information that is relevant to the application and is isolated from the imperative log files. You can control the log file names to use, the level of logging, and to which log files the data is written using the logging configuration. The level of logging (for example, `TRACE`, `DEBUG`, `INFO`, and so on) are also controllable programmatically.

The [Imperative configuration document](https://github.com/zowe/imperative/wiki/Imperative-Configuration) allows you to configure logging via the `logging` property. See the [IImperativeLogsConfig](https://github.com/zowe/imperative/blob/master/packages/imperative/src/doc/IImperativeLogsConfig.ts) interface for full typedoc.

- [Migrating from log4js](#migrating-from-log4js)
- [Setting up logging](#setting-up-logging)
- [Logging using the logging API](#logging-using-the-logging-api)
  - [Log to an isolated application log file](#log-to-an-isolated-application-log-file)
  - [Log to an Imperative CLI Framework log file](#log-to-an-imperative-cli-framework-log-file)
  - [Log to a console](#log-to-a-console)
- [Logging when the Logging API is not available](#logging-when-the-logging-api-is-not-available)

## Migrating from log4js

Imperative recently migrated from the log4js library to winston to avoid clobbering downstream logging configurations. Winston encapsulates logger instances and avoids the use of global state. In most cases, existing log4js configurations will continue working with the new library without having to introduce changes to your application. You can continue to use the `Logger.initLogger` function to initialize a log4js logger.

However, if you want to start using winston, use the `Logger.fromLog4jsToWinston` function with your log4js configuration. Note that if you are specifying a **tcp** appender in your log4js config, there is no direct replacement with Winston. To continue using TCP for a winston logger, you can initialize the logger using `Logger.fromWinstonConfig` instead, providing a Winston configuration object with a custom transport that leverages a TCP socket.

## Setting up logging
To set up Imperative CLI Framework, configure the following configuration files:

- `IImperativeLoggingConfig.ts` (Imperative CLI Framework Logging):

  The following example illustrates how to configure the `IImperativeLoggingConfig.ts` configuration file:
  ```typescript
  export interface IImperativeLoggingConfig {
  /**
   * Specify a log level name.  An app's logging object is accessible via the
   * Imperative.api.appLogging object.
   *
   * Default will direct log output to
   * ~/.<app-name>/logs/<app-name>.log

   *
   * <app-name> is controlled via "name" setting in IImperativeConfig.
   */
  logFile?: string;

  /**
   * Select a specific log level setting, for example, if a log setting of "fatal"
   * is used, only "fatal" level messages will appear within the log.  However,
   * if "debug" level messages are selected, "debug", "info", "warn", "error",
   * and "fatal" messages will appear within the log.
   *
   * Accepted values are:
   *  trace, debug, info, warn, error, fatal
   *
   * Default:
   *  debug
   */
  level?: string;

  /**
   * "imperative", "app", and "console" are reserved.  Use this field to
   * create additional log API entities.
   * There is no default.  This field is required when defining extra entries,
   * and its content is ignored for predefined loggers (imperative, console, and app loggers)
   */
  apiName?: string;
  ```

- `IImperativeLogsConfig.ts` (Imperative CLI Framework Logs):

  The following example illustrates how to configure the `IImperativeLogsConfig.ts` configuration file:
  ```typescript
  export interface IImperativeLogsConfig {

  /**
  * Use this property to configure imperative logging preferences.  Defaults are provided and this
  * property must only be supplied to override defaults.  See the IImperativeLoggingConfig document for more
  * information.
  */
  imperativeLogging?: IImperativeLoggingConfig;

  /**
  * Use this property to configure your applications logging preferences.  Defaults are provided and this
  * property must only be supplied to override defaults.  See the IImperativeLoggingConfig document for more
  * information.
  */
  appLogging?: IImperativeLoggingConfig;

  /**
  * Use this property to configure additional log files and preferences if needed.
  */
  additionalLogging?: IImperativeLoggingConfig[];

  [key: string]: any;
  }
  ```
- `IImperativeConfig.ts` (Imperative CLI Framework Command Line Application Configuration): The following interface illustrates how to configure your command line application to use Imperative CLI Framework, including `IImperativeConfig.ts`.

## Logging using the logging API
The following examples illustrate how to configure logging using the logging API.

### Log to an isolated application log file
Use the following syntax:
```typescript
import { Logger } from "@zowe/imperative";
const appLogger = Logger.getAppLogger();
appLogger.debug("My debug data");
```
### Log to an Imperative CLI Framework log file
Use the following syntax:
```typescript
import { Logger } from "@zowe/imperative";
const imperativeLogger = Logger.getImperativeLogger();
imperativeLogger.debug("My debug data");
```

### Log to a console
Use the following syntax:
```typescript
import { Logger } from "@zowe/imperative";
const consoleLogger = Logger.getConsoleLogger();
consoleLogger.debug("My debug data");
```

***Important!:*** Use console logging for only debugging purposes. You should remove console logging after you diagnose the problem. We recommend this approach because console logging can become interleaved with JSON output commands that are invoked with `--response-format-json`, which prevents the output from being parsed properly.

## Logging when the Logging API is not available
You cannot create the Imperative CLI Framework API object when `Imperative.init()` fails. As a result, you cannot use the `Imperative.api` logging objects. Optionally, you can use `Imperative.console` to write error messages and issue general debugging messages when `Imperative.init()` fails.

The following syntax illustrates the syntax that you can use when `Imperative.init()` fails:
```typescript
import { Imperative } from "@zowe/imperative";
Imperative.console.debug("My debug data");
```
