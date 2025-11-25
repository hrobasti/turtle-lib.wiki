Keep `config.yml` (or any file) in sync without manually polling. `ConfigWatcher` performs the disk watch asynchronously, then hops back to the main thread for your reload logic.

## 💡 When To Use It
- Server owners tweak configs directly on disk and expect auto-merges.
- You want lightweight polling (timestamps + CRC32) without blocking the main thread.
- A config flag should enable/disable the watcher live.

## 🚀 Quick Setup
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

## ⚙️ Builder Cheatsheet
| Method | Purpose | Default |
| --- | --- | --- |
| `file(File)` / `fileSupplier(Supplier<File>)` | Which file to watch. Supplier lets you recompute paths. | required |
| `onChange(Runnable)` | Main-thread callback after change detection. | required |
| `enabledSupplier(BooleanSupplier)` | Live toggle for polling (read your config). | always `true` |
| `intervalTicks(long)` | Poll every N ticks (20 ticks = 1s). | `100` (~5s) |
| `intervalSeconds(long)` | Convenience variant that clamps to ≥1 second. | `5` |

## 🧠 Behaviour Notes
- Change detection compares timestamp, file size, and CRC32 for accuracy.
- Exceptions inside `onChange` are logged and swallowed so the watcher keeps running.
- Call `refreshBaseline()` after manual reloads to align the stored fingerprint with the freshly-written file.
- Polling task runs async; `onChange` always executes on the Bukkit main thread via `BukkitScheduler`.