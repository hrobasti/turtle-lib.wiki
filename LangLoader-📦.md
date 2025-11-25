Low-level helper that discovers bundled `lang/*.yml` resources, copies them into the plugin data folder, and keeps user-edited files in sync with new defaults.

## Why Use It?
- Central place to list every locale shipped with your plugin.
- Syncs missing files on startup (and whenever you call it) without overwriting end-user translations.
- Returns the list of keys that were merged so you can log or audit changes.
- Powers `MessageService`, but can also be used independently if you prefer your own rendering pipeline.

## Basic Operations
```java
// Discover locales bundled in src/main/resources/lang/
List<String> bundled = LangLoader.getBundledLocales(this); // e.g., ["en_US", "de_DE"]

// Load a locale file (merging missing keys) and get it as FileConfiguration
FileConfiguration cfg = LangLoader.loadLocale(this, "en_US");

// Force sync for a specific locale and obtain added keys
List<String> mergedKeys = LangLoader.syncLocale(this, "de_DE");
```

### Methods Overview
| Method | Description |
| --- | --- |
| `getBundledLocales(JavaPlugin)` | Scans `lang/` resources in your plugin JAR and returns locale codes (without `.yml`). |
| `loadLocale(JavaPlugin, String locale)` | Copies the locale into `plugins/<Plugin>/lang/` if missing, merges defaults, and returns a `FileConfiguration`. |
| `syncLocale(JavaPlugin, String locale)` | Runs the merge logic and returns a list of keys that were newly inserted. Handy for logging. |
| `DEFAULT_LOCALE` | Constant (`en_US`) used as the fallback when the requested locale is blank or unavailable. |

## Usage Tips
- Accept config values with or without `.yml` (`en_US` = `en_US.yml`). `LangLoader` normalizes them automatically.
- After calling `syncLocale`, reload your in-memory caches (e.g., via `MessageService.load(locale)`) so changes take effect.
- Pair with `ConfigWatcher` to re-run `syncLocale` when admins edit files externally.
- Log the merged keys during upgrades so server owners know what changed.

## Relationship to MessageService
`MessageService` builds on top of `LangLoader` to deserialize MiniMessage components. If you only need raw `FileConfiguration` access (for example, to feed strings into another formatter), you can call `LangLoader` directly.
