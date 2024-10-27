This page provides step-by-step instructions for setting up a minimal OIS project.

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

#### Update Your build File
Open the `build.gradle` file generated in the project root directory and add the following configuration to apply the OIS simulation plugin:
```groovy
plugins {
    id 'org.ois.simulation' version '1.0-SNAPSHOT'
}
```

#### Configure Plugin Management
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

## 3. Create your first `IState` class
<details>



</details>


## 4. Add a simulation configuration directory to the project
<details>

Create a directory named `simulation` in your project directory, this...

#### Simulation configuration file
A file named `simulation.ois`

#### Assets directory
This (Optional) directory holds...

#### Reflection configuration file
For `HTML` supported project, this (Optional) `reflection.ois` file....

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
    └── main
        └── java
            └── org
                └── mypackage
                    └── MyState.java
```
#### Continue to [Running and Debugging the Simulation](https://github.com/attiasas/ois-core/wiki/Running-and-Debugging-the-Simulation)