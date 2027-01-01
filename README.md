<img src="https://raw.githubusercontent.com/jeka-dev/jeka/master/docs/images/plugins/javafx.png" alt="JavaFX + JeKa" width="360">

![_dev.sample.Build Status](https://github.com/jeka-dev/javafx-plugin/actions/workflows/main.yml/badge.svg)
[![Maven Central](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Frepo1.maven.org%2Fmaven2%2Fdev%2Fjeka%2Fjavafx-plugin%2Fmaven-metadata.xml&query=%2F%2Frelease&label=maven-central&color=orange)](https://search.maven.org/search?q=g:%22dev.jeka%22%20AND%20a:%22javafx-plugin%22)

# JavaFX Plugin for JeKa

Build and run a JavaFX application from the source. 
This plugin adapts the `Project` KBean to simplify the JavaFX setup process.

## Features

- Use basic JavaFX dependencies; the plugin automatically manages native setup for you.
- Manage JavaFX modules/kit behind the scene.
- Run JavaFX apps on any platform directly from a Git repo, no packaging needed.

## Initialization

**Required.** The plugin has no effect on the build until it is initialized. Having it in `jeka.classpath`, or setting its
properties, is not enough. Either:

- add `@javafx=on` to *jeka.properties*, to [initialize it](https://jeka-dev.github.io/jeka/concepts/kbean-lifecycle/#which-kbeans-are-initialized) on every run of `jeka`;
- or name it on the command line, to initialize it for that run only: `jeka project: runMain javafx:`.

| Command | Without initialization | With initialization |
|---|---|---|
| `jeka project: compile` | The JavaFX dependencies need an explicit version. | Takes the version from `@javafx.javafxVersion` or the JDK, and adds the libraries of your platform. |
| `jeka project: runMain`, `runJar` | Runs the application without the JavaFX modules. | Runs it with the JavaFX module path and modules. |

## Configuration

*This plugin requires JeKa 0.12.0 or greater. Tested with JeKa 0.12.0.*

1- Import the plugin and initialize it with the following properties in the *jeka.properties* file.  

```properties
jeka.classpath=dev.jeka:javafx-plugin:0.12.0-0
@javafx=on

## Optional. By default, this uses the version of the project's JDK or the running JDK.
@javafx.javafxVersion=25
```

`@javafx=on` is required: see [Initialization](#initialization).

With version `0.12.0-0` or older, `javafxVersion` is named `version`.

2- Declare needed JavaFX dependencies in the *compile-only* section of your *jeka.project.deps* file.

```ini
[compile-only]
org.openjfx:javafx-controls
org.openjfx:javafx-graphics
org.openjfx:javafx-fxml
```

With JeKa 0.11.59 or older, this file is named *dependencies.txt*.

3- From here, you can now code your application and execute it using one of the classic command:
- `jeka project: runMain`
- `jeka project: runJar`
- `jeka -p` (directly run the app bypassing the JeKa engine)

## Distribute your Application

### Package-less Distribution

Thanks to the Jeka system, you don't need to package your application as a binary to make it runnable from anywhere.

Any Jeka user can install your app and run it efficiently from its Git source repository. The build happens behind the scenes on the user's machine in a portable way.

To install and run a JavaFX app stored in a Git repo:
- `jeka app: install repo=your_app_git_repo_url`
- `jeka app: install repo=your_app_git_repo_url tag=0.1.0` (to specify a Git tag, JeKa 0.11.70 or greater)

This builds then installs the binary in the PATH of the host machine. 
You may create a specific desktop shortcut for convenience.

**Tip:** Use the [catalog](https://jeka-dev.github.io/jeka/reference/kbeans-app/) to give visibility to your app.

### Binary Creation

To create self-contained application (containing the Java runtime), execute the following command:

```shell
jeka bundle: pack
```

## Run in the IDE

When running on IDE, you must supply the JavaFX modules as JVM options in your launcher.
To grab those options, execute `jeka javafx: jvmOptions` and copy-paste the result into your IDE launcher configuration.

## Examples

- https://github.com/djeang/devtools A graphical toolbox for developers, ported from Maven to Jeka.
