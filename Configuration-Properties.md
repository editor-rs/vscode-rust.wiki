The extension supports the following configuration properties:

* racerPath
* rustfmt
* rustsym
* rustLangSrcPath
* showOutput
* cargoPath
* cargoHomePath
* cargoEnv
* formatOnSave
* actionOnSave
* buildArgs
* checkArgs
* clippyArgs
* runArgs
* testArgs
* customBuildConfigurations
* customCheckConfigurations
* customClippyConfigurations
* customRunConfigurations
* customTestConfigurations

The configuration properties are used for [passing arguments to a cargo invocation](passing-arguments-to-a-cargo-invocation).

# Passing Arguments To A Cargo Invocation
## Motivation
To allow a developer to invoke a cargo command with certain arguments instead of using of a terminal.
## Description
The extension supports passing of arguments to the following *cargo* commands: *build*, *check*, *clippy*, *run*, *test*.
The extension defines certain configuration properties to support that, namely:

* For *build* command:
  * *buildArgs*
  * *customBuildConfigurations*
* For *check* command:
  * *checkArgs*
  * *customCheckConfigurations*
* For *clippy* command:
  * *clippyArgs*
  * *customClippyConfigurations*
* For *run* command:
  * *runArgs*
  * *customRunConfigurations*
* For *test* command:
  * *testArgs*
  * *customTestConfigurations*

If the *Cargo: Build* command is invoked, then *cargo build* is invoked with *buildArgs*.
If the *Cargo: Build using custom configuration* command is invoked, then *cargo build* is invoked with arguments from chosen custom configuration.

All aforementioned *cargo* commands share same behavior. This is why explanation is given only for the *build* command.

## Example
```json
"buildArgs": ["--all-features"],
"customBuildConfigurations": [
  {
    "title": "Release",
    "args": ["--release"]
  },
  {
    "title": "Release; All Features",
    "args": ["--release", "--all-features"]
  }
]
```