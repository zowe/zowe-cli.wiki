## Overview

The following functionality is deprecated. It remains available to provide a transition period. It may be removed in a future release. Warning messages will be displayed from Zowe-cli profile commands stating that the commands are deprecated. The commands will still work successfully.

However, if you place a team configuration file (`zowe.config.json`) into operation, you are opting-into the team configuration environment. The old style profile commands will then return an error and will not perform their functions. You can return the old style profile commands to a merely deprecated (but operational) state by removing or renaming your `zowe.config.json` file.

## Deprecated functionality

You can access the users profiles using the [Basic Profile Manager](https://github.com/zowe/imperative/tree/master/packages/profiles/src/BasicProfileManager.ts).

Imperative provides a mechanism to define user configuration profiles. Profiles are simple configuration documents (stored in YAML format) that are intended to persist user configuration properties. A common use case for user profiles is storing multiple sets of *connection details* (for example, host, port, and credentials) to a remote host (for example, sessions in Putty).

* [Accessing loaded profiles](#accessing-loaded-profiles)
* [Programmatic usage](#programmatic-usage)
* [Auto-generated profile commands](#auto-generated-profile-commands)
* [Validate profiles](#validate-profiles)

## Accessing loaded profiles
Once Imperative has loaded the required/optional profiles for a command, they are passed to the command handler on the handler parameters object. You can get the loaded profiles by `type` using `params.profiles.get()`.

Assume the command issued is: `fruit eat --banana-profile tasty`

**Example Handler:**
```typescript
export default class Handler implements ICommandHandler {
    public async process(params: IHandlerParameters): Promise<void> {
        const banana = params.profiles.get("banana");
        params.response.console.log(banana.name);
    }
}
```

The handler prints `tasty` to the console/terminal. 

## Programmatic usage
Outside of a CLI (from a client app or IDE/Editor extension), you may want to access the users profiles. You can access the users profiles using the [Basic Profile Manager](https://github.com/zowe/imperative/tree/master/packages/profiles/src/BasicProfileManager.ts).

**Example Profile Load:**

The following example illustrates the instantiation of the Basic Profile Manager [(BasicProfileManager.ts)](https://github.com/zowe/imperative/tree/master/packages/profiles/src/BasicProfileManager.ts). You must supply the directory of the CLI's profiles and a `type`.

**Note:** The example assumes that the users "Fruit-CLI" profiles are stored in their home directory (Imperative automatically generates the hidden CLI directory and the `/profiles/` directory). 
```
const tastyProfile = await new BasicProfileManager({
    profileRootDirectory: require("os").homedir() + "/.fruit-cli/profiles/",
    type: "banana"
}).load({name: "tasty"});
```
## Auto-generated profile commands
Unless explicitly disabled, Imperative CLI Framework generates a set of profile management commands automatically.  You disable auto-generated profile commands by specifying `autoGenerateProfileCommands: false` in your Imperative configuration.

For each type of profile defined in your Imperative configuration, one of each of the below types of commands will be generated. For instance, if you have `strawberry` and  `banana` profile types defined, a `profiles create strawberry-profile` command and a `profiles create banana-profile` command will be generated for you. 

##### `sample-cli profiles --help`

![Profiles Help](images/profiles_help.png?raw=true "Profiles Help")

#### Auto-generated Create Profile command

The user of your CLI uses these commands to create new profiles. In the `schema` property of your profile configuration, you can specify an `optionDefinition` field for properties that you would like to be exposed. For most simple profiles,  options specified by the user can be automatically mapped to fields in the resulting profile fields.

**Example Schema:**
```
    {
        type: "strawberry",
        schema: {
            type: "object",
            title: "The strawberry command profile schema",
            description: "The strawberry command profile schema",
            properties: {
                age: {
                    optionDefinition: {
                        description: "Amount of strawberries",
                        type: "number",
                        name: "amount", aliases: ["a"],
                        required: true
                    },
                    type: "number",
                },
                ripe: {
                    optionDefinition: {
                        description: "The strawberries are ripe",
                        type: "boolean",
                        name: "ripe", aliases: ["c"],
                        required: true,
                    },
                    type: "boolean",
                },
            },
            required: ["age", "ripe"],
        }
    }
```

If you specify `optionDefinitions` instead of `optionDefinition` to map multiple option definitions to a single profile field, or if you need to transform the options provided by the user, you will need to specify a `createProfileFromArgumentsHandler` in your profile configuration. The handler is the same type as any other command handler for your CLI, but it should output the completed profile object by calling `commandParameters.response.data.setObj(yourNewProfile)`. If you do implement a `createProfileFromArgumentsHandler`, the resulting profile will still be automatically written to the user's disk.

* `sample-cli profiles create --help`
* `sample-cli profiles create banana-profile old-banana --age 100000`

![Profiles Create](images/profiles_create.png?raw=true "Profiles Create")

Example createProfileFromArgumentsHandler specification: 
``` javascript
  profiles: [ 
    { 
     type: "banana",
     createProfileFromArgumentsHandler: "lib/profiles/CreateBananaProfileHandler"
     // ... 
    }]
```

#### Auto-generated List Profiles command
 The `profiles list` commands list profiles that the user created. They can also display the contents of each profile if the –show-contents option is specified. 
* `sample-cli profiles list --help`
* `sample-cli profiles list banana-profiles`

![Profiles List](images/profiles_list.png?raw=true "Profiles List")

#### Auto-generated Delete Profiles command
The following commands let users delete existing profiles. 
* `sample-cli profiles delete --help`
* `sample-cli profiles delete banana-profile old-banana`

![Profiles Delete](images/profiles_delete.png?raw=true "Profiles Delete")


#### Auto-generated Update Profile command
The following commands let users update particular fields of their existing profiles.

Similar to the [`profiles create`](#auto-generated-create-profile-command) command, you can specify a custom `updateProfileFromArgumentsHandler` on your profile configuration if you need special logic for updating the profile. Otherwise, the contents of the new and old profiles will automatically be merged together, with the new profile fields taking precedence over the old ones in case of conflict.
* `sample-cli profiles update --help`
* `sample-cli profiles update banana-profile old-banana --color blue`

![Profiles Update](images/profiles_update.png?raw=true "Profiles Update")

Example updateProfileFromArgumentsHandler specification: 
``` javascript
  profiles: [ 
    { 
     type: "banana",
     updateProfileFromArgumentsHandler: "lib/profiles/UpdateBananaProfileHandler"
     // ... 
    }]
```

#### Auto-generated Validate Profile command
The following commands let users check the validity of their existing profiles. For more information, see [Validate Profiles](#validate-profiles). 
* `sample-cli profiles validate --help`
* `sample-cli profiles validate banana-profile old-banana`

## Validate profiles
Imperative CLI Framework contains profile validation infrastructure that lets you (command line developers and users) test the profiles that you create. You can use the infrastructure (for example) after you use the auto-generated `profiles` commands or your own custom-generated commands to create new configuration profiles.    

To use the profile validation infrastructure, build an object that corresponds to the structure of the `IProfileValidationPlan` interface. The *plan* contains a list of tasks to perform against the user’s profile to test its validity. Each task, when finished, provides a result (`Success`, `Warning`, or `Failure`), a description of the result, and a list of any associated REST endpoints for the task. Having these specific tasks can make it easier for you to safely test credentials, URLS, file paths, and other data that is stored in the profile before the user starts using your CLI.

**Example:**    
The following example illustrates how to provide a file name that contains a profile validation plan on your profile configuration:
```
"profiles": [
     {    
                "type": "banana", 
                "validationPlanModule":   "lib/profiles/banana/ValidationPlan"
```
When you specify a `validationPlanModule` on the profile configuration, and you also let `profiles` commands generate automatically, a `profiles validate banana-profile` command is generated when you call `Imperative.init()`. CLI users can issue the validate profile command to generate a report that contain the results of the tasks listed in the validation plan.  Users can use the report to correct any problems with their profile and run the validation again to confirm the changes.

![Profile Validation](images/profile_validation.png?raw=true "Profile Validation")

Users can also issue the command with the `--print-plan-only` option to generate a table that details which tasks are contained in the plan without actually executing them.
