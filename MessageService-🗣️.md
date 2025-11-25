Shared MiniMessage helper for Paper plugins. It centralises locale syncing, placeholder injection, and prefix formatting so every plugin reads `lang/*.yml` the same way (built on top of [LangLoader](lang-loader.md)).

## Why Use It? 🎯
- Scans bundled `lang/` resources in your JAR and copies them into the plugin data folder on first run.
- Merges missing keys on every `/reload` (or manual call) without touching customised values.
- Wraps [MiniMessage](https://docs.adventure.kyori.net/minimessage/format.html) to deserialize components, strings, and console-friendly plain text.
- Injects prefix tags automatically (`<prefix>`, `<prefix_label>`) so locales stay DRY.
- Provides `format` helpers for arbitrary placeholders (maps → `Placeholder.unparsed`).

## Highlights ✨
- Locale files stay synced via built-in `LangLoader` integration.
- Prefix + label helpers keep chat formatting consistent across commands.
- Works with Adventure components, legacy strings, and console safe fallbacks.

## Quick Start 🚀
1. Instantiate `MessageService` during plugin enable with your desired prefix + fallback label.
2. Load the configured locale (defaults to `en_US`) and immediately set the `prefix_label` from config.
3. Reuse the same service to format MiniMessage components anywhere in your plugin.

## References 📚
| Method | Purpose |
| --- | --- |
| `MessageService(JavaPlugin, String defaultPrefix, String defaultLabel)` | Configure prefix styling + fallback label. |
| `load(String locale)` | Clears cache, syncs/loads `lang/<locale>.yml`, and records it as the active language. |
| `reload(FileConfiguration config)` | Convenience wrapper: reads the `language` key from your config before calling `load`. |
| `component(String key)` | Returns a `Component` built from MiniMessage markup plus `<prefix>` tags. |
| `format(String key, Map<String, String> replacements)` | Like `component`, but fills custom placeholders (e.g., `<player>`). |
| `plain(String key[, Map])` | Serialises the component to legacy-safe plain text for logs. |
| `getBundledLocales(JavaPlugin)` | Lists the locale codes found inside `src/main/resources/lang/`. Useful for config UIs. |
| `syncLocaleFile(String locale)` | Forces a merge of the given locale file on disk and returns the added keys. |

## Placeholder Reference 🔖
- `<prefix>` – full MiniMessage prefix (defaults to `<gray>[<prefix_label>]</gray>`).
- `<prefix_label>` – human-readable label controlled via config or constructor fallback.
- Any extra tokens can be added to your locale files; supply values through `messages.format(key, Map.of("token", value))`.

## Examples 🧪
```java
public final class MyPlugin extends JavaPlugin {
    private MessageService messages;

    @Override
    public void onEnable() {
        saveDefaultConfig();
        messages = new MessageService(this, "<green>[<prefix_label>]</green>", "MyPlugin");
        messages.load(getConfig().getString("language", "en_US"));
        messages.setPrefixLabel(getConfig().getString("chat-prefix-label", "MyPlugin"));
    }

    public void reloadLocales() {
        messages.load(getConfig().getString("language"));
        messages.setPrefixLabel(getConfig().getString("chat-prefix-label"));
    }
}
```

## Tips & Notes 💡
- Keep locale codes in `lang/<code>.yml` (e.g., `en_US`). `MessageService` automatically strips file extensions, so both `en_US` and `en_US.yml` config values work.
- Pair with `ConfigWatcher` to call `messages.reload(getConfig())` whenever configs change on disk.
- Ship third-party license notices for MiniMessage (MIT) if your plugin redistributes the shaded helper.

## Relationships to Other Helpers 🔗
- Builds on top of `LangLoader` for disk sync + locale discovery.
- Works well with `ConfigWatcher` to auto-reload locales whenever files change.
