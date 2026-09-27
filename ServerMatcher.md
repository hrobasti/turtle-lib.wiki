Guardrail for Paper plugins: declare which Minecraft versions you support and decide whether to warn or auto-disable when the server falls outside that list.

## Why Use It? 🎯
- Match explicit Minecraft versions (`1.21.1`, `1.21.10`, etc.).
- Define inclusive ranges (e.g., `1.20.5` through `1.21.10`).
- Combine ranges and single versions in the same matcher.
- Choose the fallback policy: warn and continue, or log an error and disable the plugin.
- Hook into mismatches with a custom consumer if you need additional reporting/telemetry.

## Highlights ✨
- Fluent builder that mixes ranges + singles with optional open-ended bounds.
- Built-in `MatchResult` summary for logging and telemetry.
- Automatic enforcement mode that logs + disables on unsupported servers when configured.

## Quick Start 🚀
1. Build a matcher inside `onEnable()` using explicit versions and/or ranges.
2. Decide how to react via `incompatibleAction(...)` (warn or disable) and optional mismatch consumer.
3. Call `enforce()` during startup; use the returned `MatchResult` for custom messaging.

## References 📚
| Accessor | Meaning |
| --- | --- |
| `supported()` | `true` when the running server matches your allow list. |
| `serverName()` | Brand reported by Bukkit (e.g., `Paper`). |
| `minecraftVersion()` | Detected MC version (e.g., `1.21.1`). |
| `supportedDescription()` | Human-readable summary of your allowed versions. |
| `message()` | Pre-built message useful for logging or error screens. |

## Builder Reference 🧱
| Method | Description |
| --- | --- |
| `allowVersion(String)` | Adds an exact Minecraft version (from `Bukkit.getMinecraftVersion()`). |
| `allowVersions(Collection<String>)` | Bulk add multiple exact versions. |
| `allowRange(String min, String max)` | Adds an inclusive range. Pass `null` for open-ended bounds (e.g., `>= 1.20`). |
| `incompatibleAction(IncompatibleAction)` | Choose between `WARN_AND_CONTINUE` (default warn) or `ERROR_AND_DISABLE` (default behaviour). |
| `onMismatch(Consumer<MatchResult>)` | Optional hook called before the action executes—log metrics, notify ops, etc. |

`build()` produces a matcher. Call `check()` if you only need the `MatchResult` and will handle everything yourself, or `enforce()` to apply the configured policy automatically.

## Examples 🧪
```java
import com.github.hrobasti.turtlelib.helper.ServerMatcher;

public final class MyPlugin extends JavaPlugin {
    private ServerMatcher matcher;

    @Override
    public void onEnable() {
        matcher = ServerMatcher.builder(this)
            .allowRange("1.20.5", "1.21.10")
            .allowVersion("1.20.4") // optional singles
            .incompatibleAction(ServerMatcher.IncompatibleAction.WARN_AND_CONTINUE)
            .build();

        ServerMatcher.MatchResult result = matcher.enforce();
        if (!result.supported()) {
            getLogger().warning(result.message());
        }
    }
}
```

## Tips & Notes 💡
- Pair with `VersionComparator` logic elsewhere (e.g., commands) to keep all compatibility checks consistent.
- When using ranges, the matcher relies on `VersionComparator`, so exotic version strings (custom forks) should still compare sanely as long as they resemble semantic versions.
- If you disable the plugin on mismatch, remember Paper will log the disable event automatically—no need to spam the console twice.
- Keep the allow list close to your release process (e.g., load from config or constants) so updates only require changing one place.

## Relationships to Other Helpers 🔗
- Uses `VersionComparator` internally for numeric + prerelease comparisons.
- Often tied to `UpdateChecker` so incompatible servers are prompted to upgrade instead of running unsupported builds.
