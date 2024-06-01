This article covers how to add support for games to Gale.

## Add element to the `GAMES` array

1. In `src-tauri/src/games.rs`, add a new element to the `GAMES` array, like so:

```rs
pub static ref GAMES: [Game; 78] = [
    ...,
    new Game(<Display name>, <Steam ID>),
];
```

- **Display name** is the name shown in the UI, and should be the "normal" name of the game.
- **Steam ID** is the interal ID steam uses for the game. You can get it by going to https://steamdb.info/ and searching for the game.

2. Increase the length of the array (the **78** in this example) by one.
3. If **Display name** does not correspond with the 
