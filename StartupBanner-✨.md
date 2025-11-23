Print a MiniMessage-colored splash of ASCII art (or any text) each time your plugin boots. Great for branding or quick tips without hand-rolling Adventure code.

```java
import com.hro_basti.pluginlib.banner.StartupBanner;

public final class ExamplePlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        StartupBanner.builder(this)
            .resource("banner.txt")          // src/main/resources/banner.txt
            .color("<aqua>") // any MiniMessage color
            .addLine("<gray>Thanks for installing! ")
            .send();
    }
}
```

## 🌈 Highlights
- **Automatic escaping** – Raw lines run through `MiniMessage#escapeTags()`, so literal `<` `>` stay untouched unless you add formatting yourself.
- **Flexible sources** – Load from a resource via `.resource(...)`, append inline strings with `.addLine(...)`, or feed a whole collection via `.lines(...)`.
- **Color helpers** – `.color("<gold>")`, gradients, hex colors—anything MiniMessage understands (single colors recommended for console clarity). Defaults to `<light_purple>` if unset.
- **Quiet fallback** – Missing resources simply log at `FINE` level and skip output; no stack traces during boot.

## 🧭 Tips
- Keep ASCII art in `src/main/resources/banner.txt` so packagers/shaders do not strip it accidentally.
- Combine with Adventure placeholders (`<reset>`, `<bold>`) for emphasis.
- Planning more advanced layouts? The builder will eventually support `Component` input—feedback welcome! 🌟

## 🎨 MiniMessage Color Tags
These single-color tags render reliably in most terminals:

`<dark_blue>` `<dark_green>` `<dark_aqua>` `<dark_red>` `<dark_purple>` `<gold>` `<gray>` `<dark_gray>` `<blue>` `<green>` `<aqua>` `<red>` `<light_purple>` `<yellow>` `<white>` `<black>`

Feel free to use hex colors (e.g., `<#ff7e5f>`), but stick to the tags above for guaranteed readability.