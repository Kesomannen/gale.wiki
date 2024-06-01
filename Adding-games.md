This article covers how to add support for games to Gale. Currently Gale only supports games which use BepInEx as the mod loader and Steam as the launcher. The game also obviously needs to be on https://thunderstore.io/.

1. In `src-tauri/src/games.rs`, add a new element to the `GAMES` array, like so:

```rs
pub static ref GAMES: [Game; 78] = [
    ...,
    new Game("Display name", Steam_ID),
];
```

- **Display name** is the name shown in the UI, and should be the "normal" name of the game.
- **Steam ID** is the interal ID steam uses for the game. You can get it by going to https://steamdb.info/ and searching for the game.

2. Check Thunderstore's ID for the game, by going to its page on https://thunderstore.io/. The ID can be found in the last part of the URL. If this ID **does not** correspond with the `kebab-case` version of the display name, you have to add a call to `with_id`, like so:

```rs
new Game("Display name", Steam_ID).with_id("ID"),
```

3. Increase the length of the array (78 in this example) by one.

4. Add a `.png` file to `static/games`, named the same as the game's ID. The image must be square, and should be `256x256` in size.