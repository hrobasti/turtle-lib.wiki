Poll Modrinth and/or Hangar for fresh releases, then let your plugin decide how to notify players.

## Why Use It? 🎯
- Keep fleets of servers informed about new builds without manual checks.
- Provide redundant providers so your update notices still work if one API is down.
- Control prerelease inclusion, console spam, and join reminders through config.

## Highlights ✨
- Parallel polling of Modrinth + Hangar with per-provider error info.
- Filter by prerelease status or server version before nagging admins.
- Async API calls with simple `CompletionStage` handling.

## Quick Start 🚀
1. Decide which providers to poll (both, Modrinth only, or Hangar only).
2. Instantiate `UpdateChecker` with provider flag, prerelease toggle, and provider identifiers.
3. Schedule `checkAsync()` on a repeating task and act on `info.hasUpdate()`.

## References 📚
| Key | Type | Purpose |
| --- | --- | --- |
| `update-check.enabled` | boolean | Master switch |
| `update-check.providers` | int | `0` both, `1` Modrinth, `2` Hangar |
| `update-check.include-prereleases` | boolean | Whether to treat beta/rc builds as upgrades |
| `update-check.modrinth-slug` | string | Project slug |
| `update-check.hangar-namespace` | string | `User/Project` namespace |
| `update-check.interval-hours` | int | How often to poll (clamp to ≥1) |

## Provider Details 🌐
- **Modrinth** → supply the project slug (e.g., `timberella`).
- **Hangar** → supply the namespace `User/Project` (case sensitive).
- Set providers to `0` to poll both simultaneously and pick whichever reports the freshest build.

## Examples 🧪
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

## Tips & Notes 💡
- Each provider result includes its own success flag + error text—log it at DEBUG/FINER level.
- When every provider fails, treat it as "no data" instead of crashing startup and retry later.
- Back off to hourly checks (`>= 1 hour`) to avoid rate limits and HTTP 429 responses.
- Uses only public REST endpoints; no API tokens required.

## Relationships to Other Helpers 🔗
- Pair with `VersionComparator` to ensure reported versions are newer before notifying admins.
- Surface update summaries via `MessageService` so locale files control how notifications look.
