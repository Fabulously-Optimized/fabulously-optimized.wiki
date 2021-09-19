I support people using Minecraft in their language and would like to promote that in the modpack too. However, this is a _pack of mods_, so if you want to translate the pack, you must translate the mods.

### Tutorial

1. [Check out the list of mods](https://github.com/Madis0/fabulously-optimized#included-mods)
2. On every page, find the Issues or Source link at the top
3. Read the readme, wiki and/or issues to see if there is already a translation platform. If yes, go there.
4. If not, go to Code tab and browse the folders in order:
`src` -> `main` -> `resources` -> `assets` -> `(mod's name)` -> `lang` -> `en_us.json`
5. Open the file and copy it's full text
6. Go back to `lang` folder, click Add file -> Create new file
7. You'll fork the project and have a new file window open. Name the file as `language_country.json`, such as `et_ee.json`. [Language-country codes can be found here](https://minecraft.gamepedia.com/Language#Available_languages)
8. Paste the text you copied and start translating the values **on the right**, e.g. in the example below you only replace the _Coolmod Options_ text:

```
"coolmod.config.title": "Coolmod Options",
```


9. Save the file and create a pull request. If you're lucky, the mod author accepts it
10. If the language has been accepted, wait for the mod author to update their mod on Curseforge
11. Once the mod has been updated on Curseforge, simply wait for the next Fabulously Optimized update to see it :P