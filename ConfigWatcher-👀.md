## Beschreibung 📝
`ConfigWatcher` keeps `config.yml` (or any file) in sync without manual polling. It watches disk changes asynchronously and then switches back to the Bukkit main thread so your reload logic stays safe.

## Why Use It? 🎯
- Server owners tweak configs directly on disk and expect auto-merges.
- You want lightweight polling (timestamps + CRC32) without blocking the main thread.
- A config flag should enable/disable the watcher live.

## Highlights ✨
- Async change detection with timestamp, size, and CRC32 fingerprints for accuracy.
- Main-thread callbacks keep Bukkit APIs safe while the watcher runs off-thread.
- Live enable/disable switches via `BooleanSupplier`, plus manual `refreshBaseline()` control.

## Quick Start 🚀
1. Provide a `File` (or supplier) for the file that should be watched.
2. Register an `onChange` callback that reloads configs and refreshes the baseline.
3. Wire an enable toggle + polling interval, then call `start()` on plugin enable.

## References 📚
- `ConfigWatcher` class in `com.github.hrobasti.turtlelib.helper`.
- `ConfigWatcher#builder(JavaPlugin)` for fluent construction.
- `ConfigWatcher#refreshBaseline()` to sync fingerprints after manual writes.

## Builder Reference ⚙️
| Method | Purpose | Default |
| --- | --- | --- |
| `file(File)` / `fileSupplier(Supplier<File>)` | Which file to watch. Supplier lets you recompute paths. | required |
| `onChange(Runnable)` | Main-thread callback after change detection. | required |
| `enabledSupplier(BooleanSupplier)` | Live toggle for polling (read your config). | always `true` |
| `intervalTicks(long)` | Poll every N ticks (20 ticks = 1s). | `100` (~5s) |
| `intervalSeconds(long)` | Convenience variant that clamps to ≥1 second. | `5` |

## Examples 🧪
```java
import com.github.hrobasti.turtlelib.helper.ConfigWatcher;

public final class ExamplePlugin extends JavaPlugin {
    private ConfigWatcher watcher;

    @Override
    public void onEnable() {
        watcher = ConfigWatcher.builder(this)
            .fileSupplier(() -> new File(getDataFolder(), "config.yml"))
            .enabledSupplier(() -> getConfig().getBoolean("config_watch_enabled", true))
            .intervalSeconds(5) // optional, clamps to >=1
            .onChange(this::reloadSafely)
            .build();
        watcher.start();
    }

    @Override
    public void onDisable() {
        if (watcher != null) {
            watcher.stop();
        }
    }

    private void reloadSafely() {
        reloadConfig();
        // merge defaults, rebuild caches, etc.
        if (watcher != null) {
            watcher.refreshBaseline();
        }
    }
}
```

## Tips & Notes 💡
- Exceptions inside `onChange` are logged and swallowed so the watcher keeps running.
- Call `refreshBaseline()` after manual reloads to align the stored fingerprint with the freshly-written file.
- Polling task runs async; `onChange` always executes on the Bukkit main thread via `BukkitScheduler`.

## Relationships to Other Helpers 🔗
- Pair with `ConfigWatcher` + `MessageService.reload(...)` to keep locales synced after edits.
- Combine with `LangLoader.syncLocale(...)` when locale YAML files also need automatic merges.

