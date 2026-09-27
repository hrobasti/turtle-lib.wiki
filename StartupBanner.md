Print a MiniMessage-colored splash of ASCII art (or any text) each time your plugin boots. Keeping banners in `src/main/resources/banner.txt` ensures you can tweak them like any other resource.

## Why Use It? 🎯
- Give admins an immediate status message or gratitude note when the plugin loads.
- Showcase branding without hand-rolling Adventure components.
- Keep banner logic out of your `onEnable()` boilerplate.

## Highlights ✨
- Automatic escaping keeps ASCII art intact unless you explicitly add formatting.
- Flexible input sources: resource files, inline strings, or generated lists all work together.
- Quiet failure mode—missing resources just log at `FINE` and move on.

## Quick Start 🚀
1. Drop ASCII art into `src/main/resources/banner.txt` (or plan inline lines).
2. Build a banner during `onEnable()`, set a single color for crisp console output, and append optional lines.
3. Call `.send()` to print to console before continuing startup logic.

## References 📚
| Builder Call | Purpose |
| --- | --- |
| `resource(String)` | Loads text from a resource packaged inside your plugin JAR. |
| `lines(List<String>)` / `addLine(String)` | Provide inline strings to print. |
| `color(String)` | Applies a MiniMessage color/prefix to every line. |
| `send()` | Writes the banner to console immediately. |

## Banner Sources 🧩
- turtle-lib bundles `src/main/resources/banner.txt` with starter art:

```
  _____  __   _   __  __ ___ _    ___ 
 | __\ \/ /  /_\ |  \/  | _ \ |  | __|
 | _| >  <  / _ \| |\/| |  _/ |__| _| 
 |___/_/\_\/_/ \_\_|  |_|_| |____|___|
```

- Mix `.resource(...)` with `.addLine(...)`/`.lines(...)` to combine static art and runtime hints.

## Examples 🧪
```java
import com.github.hrobasti.turtlelib.helper.StartupBanner;

public final class ExamplePlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        StartupBanner.builder(this)
            .resource("banner.txt")
            .color("<aqua>")
            .addLine("<gray>Thanks for installing!")
            .send();
    }
}
```

```java
StartupBanner.builder(this)
    .lines(List.of(
        "<gold>Custom banner line 1",
        "<gray>Line 2 pulled from config or code"
    ))
    .send();
```

## Tips & Notes 💡
- Keep multi-line art in resource files so version control captures changes cleanly.
- Stick to single-color tags for console fidelity; gradients often render poorly.
- Adventure tags (`<reset>`, `<bold>`, `<underline>`) add emphasis without extra code.

## Relationships to Other Helpers 🔗
- Shares MiniMessage formatting approaches with `MessageService`, so colors/prefixes stay consistent.
- Pair with `UpdateChecker` or `ServerMatcher` summaries by appending one-off lines that mention updates or compatibility.
