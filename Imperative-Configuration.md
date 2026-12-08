# Overview
A key component of an Imperative-based CLI is its Imperative configuration object (see [pluginDef.ts](https://github.com/zowe/zowe-cli-sample-plugin/blob/master/src/pluginDef.ts) in the sample plugin project for an example). Detailed documentation can be found in the typedoc of the [IImperativeConfig](https://docs.zowe.org/stable/typedoc/interfaces/_zowe_imperative.iimperativeconfig) interface. In summary, the configuration object is the mechanism by which you will configure the imperative framework for your CLI. Within the object, you can specify the plug-in name, command definitions,  profile types, and more.

**Note:** The general Imperative philosophy is to assume you would like all features enabled by default. This philosophy cuts down on the amount of required configuration and provides the most "out of the box" value without needing to understand all configuration or features.

# Configuration
You must supply the configuration document in your `package.json`. There are two forms of the `package.json` configuration.

## Supplying Configuration in package.json
You can supply the entire static configuration document in your `package.json` using the `imperative` property:
```json
"imperative": {
    "productDisplayName": "Example Command Line Interface",
    "definitions": [{
        "name": "hello",
        "description": "A sample command",
        "type": "command",
        "handler": "/path/to/handler"
    }],
    "rootCommandDescription": "Welcome to the Example CLI",
    "envVariablePrefix": "SAMPLE_CLI"
}
```
## Supplying a Configuration Module
You can supply the configuration document in a module and "point" to it using the `imperative` property in your `package.json`:
```json
"imperative": {
    "configurationModule": "lib/pluginDef.js"
},
```
