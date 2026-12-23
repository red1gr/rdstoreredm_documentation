# How to change locales

## Set the language

Open `settings.lua` and change `Settings.Locale`. The available translations are in the `locales` folder.

Use the file name without `.lua`. For example, for `de.lua`:

```lua
Settings.Locale = "de"
```

***

## Add a language

1. Copy an existing locale file (English is recommended).
2. Name it with the language code, for example `en.lua`, `fr.lua` or `de.lua`.
3. Keep the variable declaration at the top of the file, and change its language code to match the file name.
4. Replace the translations.
