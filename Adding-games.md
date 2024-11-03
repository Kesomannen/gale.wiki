This article covers how to add support for games to Gale. Currently Gale only supports games which use BepInEx as the mod loader and are install with Steam. The game also obviously needs to be on https://thunderstore.io/.

1. In `src-tauri/games`, add an entry to the bottom of the array.

2. The fields are as follows:
  - `name` - the name as displayed on the UI. _Required_
  - `modLoader`- the mod loader to use for the game. Currently the only valid value is "BepInEx". _Required_
  - `platforms` - info about the platforms where the game is available. Currently only Steam is supported. _Required_
    - `steam` _Required_
      - `id` - Steam's internal ID for the game. You can find this on [SteamDB](https://steamdb.info/). _Required_
      - `dir_name` - The name of the game's directory when installed on Steam. Defaults to `name`.
  - `popular` - whether the game is grouped under "Popular communities" on thunderstore.io. Defaults to false.
  - `r2dirName`- r2modman's internal name for the game. This can be found by going to the path where r2modman stores profiles for the game, e.g. `r2modmanPlus/LethalCompany/profiles/Default`. Defaults to the `PascalCase` version of `slug`.
  - `subdirs` - any extra "override folders" for the game. See [this page](https://github.com/ebkr/r2modmanPlus/wiki/Structuring-your-Thunderstore-package) on r2modman's wiki for more information.
  - `slug` - the game's URL slug on thunderstore. Defaults to the `kebab-case` version of `name`. This is usually correct, however if the name contains acronyms or special characters, you may have to specify this manually.

> [!TIP] 
> You can find the slug by going to the game's thunderstore page and looking at the last segment of the URL:
> ```
> https://thunderstore.io/c/lethal-company/
>                           <--- SLUG --->

3. Add a `.webp` file to `static/games`, named the same as the game's slug. The image must be `256x256` pixels. If you can't get a hold on a webp of that size, you can use the `transform_icons.py` script to automatically convert it. Note that you need python and PIL installed for that.

4. Add the game's slug to the `publish.communities` array in `thunderstore.toml`.