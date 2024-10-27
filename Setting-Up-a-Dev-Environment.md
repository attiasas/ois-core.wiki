The OIS ecosystem is not available in Maven Central and must be installed locally.

## Install Core Library

1. Clone the [core library](https://github.com/attiasas/ois-core) repository:
    ```bash
     git clone https://github.com/attiasas/ois-core.git
   ```
2. Navigate to the cloned directory and publish the library to Maven Local:
   <details open>
   <summary>windows</summary>

    ```bash
    ./gradlew.bat publishToMavenLocal
    ```
   </details>
   <details>
   <summary>Mac / Linux</summary>
   
    ```bash
    ./gradlew publishToMavenLocal
    ```
   </details>

## Install OIS Gradle Plugin

1. Clone the [plugin](https://github.com/attiasas/ois-gradle-plugin) repository:
    ```bash
     git clone https://github.com/attiasas/ois-gradle-plugin.git
   ```
2. Navigate to the cloned directory and publish the library to Maven Local:
   <details open>
   <summary>windows</summary>

    ```bash
    ./gradlew.bat publishToMavenLocal
    ```
   </details>
   <details>
   <summary>Mac / Linux</summary>
   
    ```bash
    ./gradlew publishToMavenLocal
    ```
   </details>

---
### The development environment is set up!
#### Continue to [Configure Your Simulation Project](https://github.com/attiasas/ois-core/wiki/Configure-Your-Simulation-Project)