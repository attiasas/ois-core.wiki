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
<br>

In a simulation, there are various phases or "states" (e.g., menus, gameplay, pause screens) that can occur. The `IState` interface allows you to define how these states behave when they are entered, updated, or exited, among other lifecycle methods.

The core methods in the IState interface include:

* `enter`: Invoked when entering the state.
* `exit`: Invoked when exiting the state.
* `pause`: Pauses the state.
* `resume`: Resumes the state after a pause.
* `resize`: Handles resizing the state (e.g., when the window changes size).
* `render`: Handles drawing the state.
* `update`: Updates the state logic.
* `dispose`: Releases resources when the state is no longer needed.

create a class that implements the `IState` interface. Each method in the interface must be implemented, even if some methods are left empty

```java
package org.mypackage;

import org.ois.core.state.IState;

public class MyState implements IState {
    
    @Override
    public void enter(Object... parameters) {
        // Logic when entering the state.
        // Optional: Handle any parameters passed to this state.
    }

    @Override
    public void exit() {
        // Logic when exiting the state.
    }

    @Override
    public void pause() {
        // Logic when the application is paused at the state.
    }

    @Override
    public void resume() {
        // Logic when the application is resume at the state.
    }

    @Override
    public void resize(int width, int height) {
        // Logic to handle state resizing.
    }

    @Override
    public void render() {
        // Logic to render the state (e.g., drawing elements on screen).
    }

    @Override
    public boolean update(float dt) {
        // Update the state logic (e.g., physics, game events).
        // Return true to keep the state active, or false to exit the state.
        return true;
    }

    @Override
    public void dispose() {
        // Clean up resources when the state is no longer needed.
    }
}

```

</details>


## 4. Add a simulation configuration directory to the project
<details>

Create a directory named `simulation` in your project directory, this...

#### Simulation configuration file
A file named `simulation.ois`

```json
{
    "title": "My Simulation Title"
    "initialState": "MyState",
    "states": {
        "MyState": "org.mypackage.MyState"
    },
    "runner": {
        "platforms": [ "Html", "Desktop", "Android" ],
        "screenWidth": 0,
        "screenHeight": 0
    }
}
```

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