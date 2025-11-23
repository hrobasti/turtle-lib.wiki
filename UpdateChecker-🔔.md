Poll Modrinth and/or Hangar for fresh releases, then let your plugin decide how to notify players.

## 🌐 Providers
- **Modrinth** → supply the project slug (e.g., `timberella`).
- **Hangar** → supply the namespace `User/Project` (case sensitive).

## ⚡ Quick Start
```java
UpdateChecker checker = new UpdateChecker(
    this,
    0,          // 0: both, 1: Modrinth, 2: Hangar
    false,      // include prereleases?
    "my-slug",
    "User/Plugin"
);

checker.checkAsync().thenAccept(info -> {
    if (info.hasUpdate()) {
        getLogger().info(() -> "Update available: " + info.latestVersion());
    } else {
        getLogger().fine("Already up to date.");
    }
});
```

## 🤝 Handling Failures
- Each provider result includes its own success flag + error text—log at DEBUG/FINER level.
- When every provider fails, treat it as "no data" rather than crashing startup.
- Back off to hourly checks (`>= 1 hour`) to avoid rate limits.

## 🧩 Suggested Config Keys
| Key | Type | Purpose |
| --- | --- | --- |
| `update-check.enabled` | boolean | Master switch |
| `update-check.providers` | int | `0` both, `1` Modrinth, `2` Hangar |
| `update-check.include-prereleases` | boolean | Whether to treat beta/rc builds as upgrades |
| `update-check.modrinth-slug` | string | Project slug |
| `update-check.hangar-namespace` | string | `User/Project` namespace |
| `update-check.interval-hours` | int | How often to poll (clamp to ≥1) |

## 🔐 Security & Networking
- Uses only public REST endpoints; no API tokens required.
- If a provider rate-limits you, the checker surfaces the HTTP status so you can log it and try again later.
