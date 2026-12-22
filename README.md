# Uno.icu

ICU ([International Components for Unicode](https://icu.unicode.org/)) builds used by Uno Platform's text layout for bidirectional text and line and word breaking (`ubidi_*`, `ubrk_*`).

| Package | Contents |
|---|---|
| `Uno.icu-wasm` | `unoicu.a`, linked into the WebAssembly runtime, and the ICU data |
| `Uno.icu-macos` | `libicuuc`/`libicudata` dylibs and the ICU data |
| `Uno.icu-win` | ICU DLLs for x64 and arm64, and the ICU data |
| `Uno.icu-ios`, `Uno.icu-tvos` | static ICU libraries |

## ICU data

The data is filtered (`src/cldr_data/filters.json`) down to what text layout reads: the line and word break rules for the root locale, and the dictionaries of the scripts that need one. The two files the ICU build tools need on top (`cnvalias`, `uemoji`) are removed from the `.dat` files after the build. The WebAssembly, macOS and Windows packages embed the data in the app head; the iOS and tvOS static libraries contain it.

| File | Contents |
|---|---|
| `icudt.dat` | Rules and dictionaries (embedded by default) |
| `icudt.core.dat` | Only the rules |
| `icudt.dictionaries.dat` | Only the dictionaries |

The dictionaries are most of the data: they hold the words of Thai, Lao, Khmer and Burmese, which are written without spaces between words. An app that doesn't display those languages can leave them out:

```xml
<PropertyGroup>
    <UnoIcuDictionaries>None</UnoIcuDictionaries>
</PropertyGroup>
```

Line breaking then still follows the Unicode rules for every script, but Thai, Lao, Khmer and Burmese lines only break at spaces and punctuation instead of between words, and a run of such text counts as one word for selection.

Chinese and Japanese don't use a dictionary in either mode: lines break between characters, per the Unicode rules.

## Building

The CI workflow (`.github/workflows/main.yml`) builds everything. The ICU data alone can be built with Docker:

```bash
cd src/cldr_data
docker build --build-arg ICU_SOURCE_ZIP_URL=https://github.com/unicode-org/icu/archive/refs/tags/release-77-1.zip --output type=local,dest=. .
```
