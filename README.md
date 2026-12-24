# VidWave translations

Help make [VidWave](https://vidwave.me) available in your language. You can correct an existing translation, translate missing interface text, or propose a new language.

Submit translation changes to [vidwave-translations](https://github.com/vistafan12/vidwave-translations). Maintainers review and copy accepted files into the application; merging a translation does not automatically publish it on the website.

## Available languages

| File | Language |
| --- | --- |
| `en.json` | English — generated source catalogue; do not translate or edit it manually |
| `de.json` | Deutsch |
| `es.json` | Español |
| `pl.json` | Polski |
| `ko.json` | 한국어 |
| `ja.json` | 日本語 |
| `zh.json` | 简体中文 — Simplified Chinese |
| `bg.json` | Български |
| `ru.json` | Русский |
| `uk.json` | Українська |
| `lt.json` | Lietuvių |

## Translating interface text

Each catalogue is a UTF-8 JSON object. Keys are the original English source text; values are translations:

```json
{
    "_meta": "Español. Keep source keys and placeholders unchanged.",
    "Add to Favorites": "Agregar a favoritos",
    "Hello, {user}": "Hola, {user}"
}
```

1. Edit the file for your language and translate only the values on the right.
2. Keep source keys exactly as they appear in `en.json`, including punctuation, capitalization and spaces. Do not remove keys just because two English phrases look similar.
3. Keep `_meta` as a short translator note. Keys beginning with `_` are metadata, not visible interface strings.
4. Save as UTF-8 and submit a focused pull request describing the language and changes.

Missing or empty translations fall back to English. Partial contributions are welcome, but do not copy English into missing values and present it as a completed translation. Aim for natural wording and review the meaning in context.

### Placeholders and links

Preserve every placeholder exactly, including its spelling and case. You may move placeholders to fit the sentence naturally:

```json
{
    "Hello, {user}": "Hola, {user}",
    "{link}Log in{/link} to create playlists.": "{link}Inicia sesión{/link} para crear listas."
}
```

- `{user}`, `{site}`, `{n}`, `{date}`, `{human}` and `{ai}` receive values from the application. Do not replace them with a particular username, number or percentage.
- Paired markers such as `{link}...{/link}`, `{login}...{/login}` and `{terms}...{/terms}` wrap application-provided links. Keep both markers and their intended text together.
- Preserve any other markers present in the source, including formatting markers. Do not invent new ones.
- Do not add HTML, scripts or Markdown to interface strings. Link and formatting markup is supplied by the application.

### Plurals

Plural keys join the singular and plural English source strings with `|`. Their translated value must remain an array, even for languages with one form:

```json
{
    "{n} rating|{n} ratings": ["{n} ocena", "{n} oceny", "{n} ocen"]
}
```

The application currently uses these integer rules:

| Languages | Array order |
| --- | --- |
| English, German, Spanish, Bulgarian | Two forms: exactly `1`; all other counts |
| Polish | Three forms: exactly `1`; counts ending in `2–4` except `12–14`; all remaining counts |
| Russian, Ukrainian | Three forms: counts ending in `1` except `11`; counts ending in `2–4` except `12–14`; all remaining counts |
| Lithuanian | Three forms: counts ending in `1` except `11`; counts ending in `2–9` except `12–19`; all remaining counts |
| Korean, Japanese, Simplified Chinese | One form for all counts |

For Polish, `21` uses the third form, while `22` uses the second and `112` uses the third. For Russian and Ukrainian, `21` uses the first form. Keep `{n}` in each form where it appears in the source.

### Dates, tone and context

- Translate full and abbreviated month/weekday names in the form needed by dates. For example, Polish full month names use the genitive: `listopada` in `29 listopada 2026`.
- Keep labels concise enough for buttons, tabs and narrow channel boxes. Do not shorten them so far that their meaning becomes unclear.
- Use friendly, clear wording consistent with a classic 2008–2009 video-sharing website. Keep terminology consistent across navigation, uploads, captions, playlists, groups, messages and account warnings.
- Preserve proper names such as VidWave, Vivi and Ko-fi unless the project explicitly provides a localized form.
- If a phrase is ambiguous, explain the uncertainty in your pull request rather than guessing. Native-speaker review is welcome.

## Adding a language

1. Copy the current `en.json` to `<code>.json`, using an appropriate two-letter language code, such as `fr.json`.
2. Update `_meta`, translate the values and adapt every plural array to the language's rules.
3. Include the native language name and explain its plural/date requirements in your pull request.

A new JSON file alone does not enable a language. Application maintainers must register it in the language picker, implement any missing formatting rules and verify rendering before release. Please do not change another language's code or rename existing files.

## Checking your contribution

Before submitting:

- Check JSON syntax: double quotes, escaped quotes/newlines inside strings, no comments or trailing commas, and no duplicate keys.
- Compare your keys with the latest `en.json`; preserve placeholders and plural-array types.
- Check spelling, punctuation and consistency. Review long labels and Unicode characters in context where possible.
- Keep the pull request limited to the intended catalogue changes; do not include credentials, user data or generated files.

If Python is installed, a basic syntax check is:

```sh
python -m json.tool pl.json > /dev/null
```

On Windows PowerShell, use `python -m json.tool pl.json > $null`. Replace `pl.json` with your file. This checks JSON syntax, not translation quality, duplicate keys or placeholder correctness.

Application maintainers additionally run the extraction freshness check and the available i18n tests in the VidWave application repository. These application tools are not required to submit a translation-only pull request.

## What these files cover

The catalogues cover translated interface strings, including Help, the AI information page, notifications and supported account/video/channel controls. They are not a list of every piece of text stored on the site.

Usernames, video titles/descriptions, comments and other user content are not translated by these catalogues. The main administration tools and legal pages intentionally remain in English; the admin sign-in heading is localized.

Blog translations are separate from interface JSON. When supplied as `blog/<code>.json` files, follow the English blog source structure, translate only titles/content, and preserve post identifiers, dates, links and Markdown structure. Coordinate blog contributions with the maintainer: reviewed versions require a separate import, and missing or outdated versions fall back to the original post. Do not insert whole blog posts into interface catalogues.

Bulgarian was originally contributed by **DreamCastYT**. Thank you to everyone improving VidWave's translations.
