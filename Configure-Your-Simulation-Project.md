This page provides step-by-step instructions for setting up a minimal Java library project using Gradle, specifically tailored for the `open-interactive-simulation-core` library.

## 1. Create a Minimal Java Library Project with Gradle
<details>

To get started, create a new directory for your project and navigate into it:
```bash
mkdir my-simulation-project
cd my-simulation-project
```
Next, initialize a new Gradle project:
```bash
gradle init --type java-library
```

</details>

## 2. Configure your project to OIS ecosystem
<details>

### Update Your `build.gradle` File
Open the `build.gradle` file generated in the project root directory and add the following configuration to apply the OIS simulation plugin:
```groovy
plugins {
    id 'org.ois.simulation' version '1.0-SNAPSHOT'
}
```

### Configure Plugin Management
Next, you need to modify the `settings.gradle` file to specify where to find the OIS simulation plugin since it is not publicly available. Open the `settings.gradle` file and add the following configuration:
```groovy
pluginManagement {
    repositories {
        mavenLocal()
    }
}
```
> This configuration tells Gradle to look for plugins in your local Maven repository.

</details>

---
### You are done configuring your OIS project!
After making these changes, your project structure should look like this:
```css
my-simulation-project/
├── build.gradle
├── settings.gradle
├── simulation
│   ├── assets
│   └── simulation.ois
└── src
    ├── main
    │   └── java
    │       └── org
    │           └── mypackage
    │               └── MyState.java
    └── test
        └── java
            └── org
                └── mypackage
                    └── MyStateTest.java

```
#### Continue to [Running and Debugging the Simulation](https://github.com/attiasas/ois-core/wiki/Running-and-Debugging-the-Simulation)