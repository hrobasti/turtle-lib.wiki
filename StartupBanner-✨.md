Print a MiniMessage-colored splash of ASCII art (or any text) each time your plugin boots. Best practice is to keep the content in `src/main/resources/banner.txt` so you can tweak it like any other resource. Gradients technically work, but most consoles render them poorly—pick a single MiniMessage color for crisp output.

## ⚡ Quick Start
```java
import com.github.hrobasti.turtlelib.helper.StartupBanner;

public final class ExamplePlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        StartupBanner.builder(this)
            .resource("banner.txt")          // src/main/resources/banner.txt
            .color("<aqua>")                // single color recommended for consoles
            .addLine("<gray>Thanks for installing!")
            .send();
    }
}
```

## 🧱 Default banner.txt
turtle-lib bundles `src/main/resources/banner.txt` with this starter art—swap it out with your own text at any time:

```
  _____  __   _   __  __ ___ _    ___ 
 | __\ \/ /  /_\ |  \/  | _ \ |  | __|
 | _| >  <  / _ \| |\/| |  _/ |__| _| 
 |___/_/\_\/_/ \_\_|  |_|_| |____|___|
```

## 🔁 Other Ways to Supply Text
Need dynamic lines from config or code? Feed them directly:

```java
StartupBanner.builder(this)
    .lines(List.of(
        "<gold>Custom banner line 1",
        "<gray>Line 2 pulled from config or code"
    ))
    .send();
```

Mix and match `.resource(...)`, `.addLine(...)`, and `.lines(...)` in the same builder invocation to combine static ASCII art with runtime notes.

## 🌈 Highlights
- **Automatic escaping** – `MiniMessage#escapeTags()` keeps raw ASCII intact unless you add formatting.
- **Flexible sources** – Resource files, inline strings, or generated lists all work together.
- **Color helpers** – `.color("<gold>")`, hex colors, or gradients (if your console truly supports them). Defaults to `<light_purple>`.
- **Quiet fallback** – Missing resources log at `FINE` and simply skip output.

## 🧭 Tips
- Keep multi-line art in resource files so version control captures changes cleanly.
- Sprinkle Adventure tags (`<reset>`, `<bold>`, `<underline>`) for emphasis.
- Future versions aim to support Adventure `Component` input—feedback welcome! 🌟

## 🎨 Recommended MiniMessage Colors
These single-color tags render cleanly in Paper consoles:

`<black>` `<dark_blue>` `<dark_green>` `<dark_aqua>` `<dark_red>` `<dark_purple>` `<gold>` `<gray>` `<dark_gray>` `<blue>` `<green>` `<aqua>` `<red>` `<light_purple>` `<yellow>` `<white>`

Hex colors (e.g., `<#ff7e5f>`) and gradients remain available, but stick to one tag above if you care about perfect console fidelity.
