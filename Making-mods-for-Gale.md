## Structure

Gale unpacks mods the same way as r2modman/TMM (see [this page](https://github.com/ebkr/r2modmanPlus/wiki/Structuring-your-Thunderstore-package) on r2modman's wiki).

## Config

Gale supports all of BepInEx's config API, as long as the contents of the resulting `.cfg` file is valid UTF-8. Option names are reformatted to use `Sentence case` for consistency.

> [!TIP]
> To hide a config option, set its section to `string.Empty`. This is useful for options you don't want the user to edit, for example a file version field used to migrate config files automatically.

**Dropdowns** are shown when the option type is an enum, or if you provide an `AcceptableValuesList`.

```cs
enum Difficulty {
   Easy,
   Medium,
   Hard,
   Nightmare
}

file.Bind<Difficulty>("Difficulty", "...", "...", Difficulty.Medium);
// or
file.Bind<string>("Difficulty", "...", "...", "Medium", new AcceptableValuesList<string>("Easy", "Medium", "Hard", "Nightmare"))
```

![config dropdown](https://github.com/user-attachments/assets/da431011-9455-4e1a-b3ec-35d35f75fe71)

**Sliders** are shown when the option type is a number (`int`, `float`, `double`, e.t.c) and its bounded with a min and max. Step size for integer sliders is 1 and 0.1 for decimal sliders, although any value can be entered in the input field.

```cs
file.Bind<int>("MaxPlayers", "...", "...", 16, new AcceptableValueRange<int>(4, 32));
file.Bind<int>("DuckPrice", "...", "...", 100);
file.Bind<float>("DuckDamage", "...", "...", 1.5);
```

![config options](https://github.com/user-attachments/assets/4fe352e7-07e0-49c6-b8ff-cd13c7a8349d)
