Need deterministic version math beyond `String#compareTo`? `VersionComparator` handles semantic-ish versions with suffixes and prerelease tags.

## ✅ Supports
- Arbitrary numeric segments (`1.2.0.5` vs `1.2`).
- Letter suffixes appended to the base (`1.0a` > `1.0`).
- Prerelease labels separated by `-` (`-alpha`, `-beta2`, `-rc1`).
- Unknown labels (e.g., `preview3`) treated as very early prereleases.

## ⚡ Quick Examples
```java
int result = VersionComparator.compare("1.2.0", "1.1.9");
boolean newer = VersionComparator.isGreater("1.2.0-beta2", "1.2.0-beta1");
boolean same = VersionComparator.isEqual("1.2", "1.2.0");
```

## 🧠 Comparison Rules
- Missing numeric segments default to `0` (`1.2` == `1.2.0`).
- Letter suffixes on the base version rank above plain releases (`1.0b` > `1.0`).
- Prerelease order: `alpha` < `beta` < `rc` < release. Unknown labels fall before `alpha` but still compare their numeric suffix (`preview5` > `preview2`).
- When two prerelease labels share a rank, the numeric suffix (or lexicographic fallback) decides the winner.

## 🛠️ Integration Tips
- Wrap update logic with `VersionComparator.isGreater(latest, current)` before pinging users.
- Normalize null/empty API responses to `""`; the comparator already treats blanks as release `0.0.0`.
- The class is static—no need to instantiate anything or keep global state.
