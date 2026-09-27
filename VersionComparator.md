Need deterministic version math beyond `String#compareTo`? `VersionComparator` handles semantic-ish versions with suffixes and prerelease tags.

## Why Use It? 🎯
- Compare arbitrary numeric segment counts (`1.2.0.5` vs `1.2`).
- Understand prerelease labels like `-alpha`, `-beta2`, and `-rc1`.
- Keep version comparisons consistent across update checks, matchers, and commands.

## Highlights ✨
- Supports letter suffixes appended to base versions (`1.0a` > `1.0`).
- Unknown prerelease labels (e.g., `preview3`) still compare sanely.
- Convenience helpers (`isGreater`, `isEqual`, etc.) wrap the core comparator.

## Quick Start 🚀
1. Normalize empty/null version strings to `""` (treated as `0.0.0`).
2. Use `VersionComparator.isGreater(latest, current)` before prompting updates.
3. Reuse the static helper anywhere you need deterministic ordering.

## References 📚
| Method | Purpose |
| --- | --- |
| `compare(String a, String b)` | Returns `<0`, `0`, or `>0` for version ordering. |
| `isGreater(String a, String b)` | Convenience `compare(a, b) > 0`. |
| `isEqual(String a, String b)` | Checks if two versions are equivalent. |
| `isLessOrEqual(String a, String b)` | Useful for guardrails (e.g., minimum versions). |

## Comparison Rules 🧠
- Missing numeric segments default to `0` (`1.2` == `1.2.0`).
- Letter suffixes on the base version rank above plain releases (`1.0b` > `1.0`).
- Prerelease order: `alpha` < `beta` < `rc` < release. Unknown labels fall before `alpha` but still compare their numeric suffix (`preview5` > `preview2`).
- When two prerelease labels share a rank, the numeric suffix (or lexicographic fallback) decides the winner.

## Examples 🧪
```java
int result = VersionComparator.compare("1.2.0", "1.1.9");
boolean newer = VersionComparator.isGreater("1.2.0-beta2", "1.2.0-beta1");
boolean same = VersionComparator.isEqual("1.2", "1.2.0");
```

## Tips & Notes 💡
- Wrap update logic with `VersionComparator.isGreater(latest, current)` before pinging users.
- Normalize null/empty API responses to `""`; the comparator already treats blanks as release `0.0.0`.
- The class is static—no need to instantiate anything or keep global state.

## Relationships to Other Helpers 🔗
- Powers `ServerMatcher` range and version comparisons.
- Helps `UpdateChecker` decide whether remote releases truly outrank the currently running version.
