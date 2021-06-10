Starting with version 2.0, Fabulously Optimized will change some default options of Minecraft to improve the gameplay.

## Options

| Option | Description | Vanilla | Modpack | Why changed? |
|-|-|-|-|-|
| autoJump | Makes the player jump when approaching a 1-height block | true | false | In vanilla it is more annoying than useful, many people disable it |
| snooperEnabled | Toggles [Snooper](https://minecraft.fandom.com/wiki/Snooper), a hardware analytics service.  The feature was removed in 1.13 but it still exists in options (and defaults to enabled) for some reason.  | true | false | Just in case, to improve privacy |
| darkMojangStudiosBackground | Makes the splash screen black and white | false | true | Black background is less intrusive than red |
| fov | Field Of View setting, calculated with the formula 40 * value + 70 | 0.0 | 0.25 | Can see more of the screen at once, 80° compared to vanilla's 70° |
| gamma | Screen brightness | 0.0 | 0.5 | Better view at night and in dark caves, +50% compared to vanilla's Moody |
| guiScale | Size of the menu and interface elements | 0 | 3 | 3 is usable on all screens, 0 (Auto) can get too large on Full HD and larger screens |
| tutorialStep | The next step of [tutorial hints](https://minecraft.fandom.com/wiki/Tutorial_hints) | movement | none | If you know how to install a modpack, you probably don't need those tutorials anymore |
| skipMultiplayerWarning | Whether to skip [the legal disclaimer](https://minecraft.fandom.com/wiki/File:Multiplayer_disclaimer.png) when opening the multiplayer screen | false | true | I expect my users to already know that the third party servers are not owned or monitored by Mojang Studios or Microsoft |
| joinedFirstServer | Whether to display the hint for [Social Interactions](https://minecraft.fandom.com/wiki/Social_Interactions_screen) | false | true | I expect my users to already know that Social Interactions can be opened with P |

## Keybinds

| Option | Description | Default | Modpack | Why changed? |
|-|-|-|-|-|
| Vanilla: Save Hotbar Activator | Saves your hotbar if this key and a number key are held | c | none | This key is more often used for zoom |
| WI Zoom: Zoom | Zooms the view when the key is held | v | c | This key is more often used for zoom |
| Canvas: Debug Next Image | (I don't know, something for debugging) | ] | none | Not needed + Canvas is temporary |
| Canvas: Debug Previous Image | (I don't know, something for debugging) | [ | none | Not needed + Canvas is temporary |
| Canvas: Recompile Shaders | (I don't know, something for debugging) | = | none | Not needed + Canvas is temporary |
| Canvas: Toggle Debug View | (I don't know, something for debugging) | ` | none | Not needed + Canvas is temporary |

See also: [Minecraft Wiki: options.txt](https://minecraft.fandom.com/wiki/Options.txt#Java_Edition) and [issue #30](https://github.com/Madis0/fabulously-optimized/issues/30)