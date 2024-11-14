When your simulation is ready for release, the OIS plugin provides an `export` task to bundle your project for distribution across all supported platforms. This guide will cover the steps to export your simulation and how to access the generated files.

## Exporting the Simulation

The export process creates a distribution package for each target platform, making it easy to share or publish your simulation.
<details open>
<summary>windows</summary>

```bash
./gradlew.bat export
```
</details>
<details>
<summary>Mac / Linux</summary>

```bash
./gradlew export
```
</details>

Once executed, this command will:

* Compile your simulation for all supported platforms.
* Package each platform's output in a dedicated directory under the `build/ois/distribution` folder.

#### Output Structure

After running the `export` task, you will find the exported simulation files in the following structure:
```css
build/
└── ois/
    └── distribution/
        ├── desktop/
        |   └── <project-title>.zip
        ├── android/
        |   └── <project-title>.zip
        └── html/
            └── <project-title>.zip
```
---

### Exporting for HTML

The `<project-title>.zip` file will contain the entire HTML-based simulation. This archive is ready to be deployed directly to web hosting services. The content inside includes all necessary JavaScript, HTML, and assets for your simulation to run in a browser.
the HTML export is designed to be easily uploaded to hosting platforms like `Itch.io`, `GitHub Pages`, or similar.

### Exporting for Desktop

### Exporting for Android