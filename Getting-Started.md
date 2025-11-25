# Getting Started 🌿

A compact checklist for pulling turtle-lib into any Paper plugin.

## 1️⃣ Clone or Download
```bash
git clone https://github.com/hrobasti/turtle-lib.git
cd turtle-lib
```

## 2️⃣ Build the Library
```powershell
# Windows
.\gradlew.bat clean build
```
```bash
# macOS / Linux
./gradlew clean build
```
Output lands in `build/libs/` (both regular + sources jars).

## 3️⃣ (Optional) Publish Locally
Need a Maven coordinate? Install to your local repo once:
```bash
./gradlew publishToMavenLocal
```
Use `mavenLocal()` in consumers to pick it up.

## 4️⃣ Wire It Into Your Plugin
```gradle
repositories {
    mavenLocal() // if you published locally
    mavenCentral()
    maven {
        name = "papermc"
        url = "https://repo.papermc.io/repository/maven-public/"
    }
}

dependencies {
    implementation("com.github.hrobasti.turtlelib:turtle-lib:1.0.0-SNAPSHOT")
}
```
Prefer drop-ins? Copy the jar into `libs/` and reference it with `implementation(files("libs/turtle-lib-<version>.jar"))`.

## 5️⃣ Pick Your Helpers
- `UpdateChecker` ➜ Modrinth/Hangar release pings.
- `VersionComparator` ➜ smart semantic comparisons.
- `ConfigWatcher` ➜ async disk watcher with main-thread callbacks.
- `StartupBanner` ➜ MiniMessage-colored ASCII art without manual boilerplate.
- `MessageService` ➜ shared MiniMessage localization loader + prefix helper.
- `LangLoader` ➜ scans bundled `lang/*.yml`, syncs them to disk, and merges missing keys.
- `ServerMatcher` ➜ guardrail ensuring your plugin only runs on supported Paper/Minecraft versions.

Each component has its own wiki page below—mix and match as needed. Happy building! 🚀

