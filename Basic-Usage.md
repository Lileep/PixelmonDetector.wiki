# Showing lines & marks

This mod is able to show markers(include names, extra essential infos and some descriptions, with a beacon beam) of certain entities like pokemons and pokeloots, then draw lines between those entities and players' view.

![img1.1](https://github.com/Lileep/PixelmonDetector/blob/main/tutorial_imgs/1.1_pixelmon%20detector.png)

In particular, lines of dens won't be drawn even when its corresponding config is set to `true`, unless there're pokemons in dens.

# Searching

If you would like to search specific pokemons, you can press `\` button(by default) to open the searching GUI. This searching function works regardless of the character case.

![img2.1](https://github.com/Lileep/PixelmonDetector/blob/main/tutorial_imgs/2.1_searching%20GUI.png)

![img2.2](https://github.com/Lileep/PixelmonDetector/blob/main/tutorial_imgs/2.2_searching%20filters%20applied.png)

* Localized searching

When you're going to search a pokemon, you can enter either its English name or its localized name.

Searching parameters also support writing in this way, include prefixes and contents of the searching string.

e.g., Lileep in French is Lilia, so if your in-game language is French, you can write either lileep or lilia to search it. But you can't use languages other than English and your selected language, e.g. if your in-game language is French and you write Lileep's Japanese name リリーラ in the search bar, it won't work.

* Fuzzy searching

The searching system supports simple fuzzy searching. Now you can write any characters in the name of the pokemon that you would like to search, no matter if those chars are in your language or English.

* Separators

Use the separator `,` to separate multiple pokemon names while searching. Additionally, I've added `;` and separators in other languages like `、`,`，`,`；` for non-native English speakers.

![img2.3](https://github.com/Lileep/PixelmonDetector/blob/main/tutorial_imgs/2.3_multiple%20keywords%20searching.png)

![img2.4](https://github.com/Lileep/PixelmonDetector/blob/main/tutorial_imgs/2.4_multiple%20keywords%20searching%20applied.png)

* Filter modes

Filters can be switched in two modes using the button below the search bar: AND mode, OR mode

**AND mode** means that if all conditions in the filter are satisfied, the searching result will be shown.

**OR mode** means that if any condition in the filter is satisfied, the searching result will be shown. It's the default mode.

* Searching parameters

In more recent versions (>=1.2), you can write several kinds of parameters(specs) to search certain attributes. The relationship between multiple contents is in "OR" mode, you can use separators mentioned above to separate them.

> **growth:** Search pokemons in one or more given size.
> > aliases: **gr, grow**

> **form/palette:** Search pokemons in one or more given forms/palettes.
> > aliases: **f, p, pl**

> **gender:** Search pokemons in one or more given forms/palettes.
> > aliases: **f, p, pl**

> **type:** Search pokemons in one or more given forms/palettes.
> > aliases: **f, p, pl**

> **evgain:** Search pokemons in one or more given forms/palettes.
> > aliases: **f, p, pl**

In old versions, there're 4 filters that can search pokemons conditionally. The usage is exactly what it looks like.

# Master switch

By default, `,` button can temporarily disable/enable all functions in this mod except showing info after right-clicking. The result of the triggered action won't be saved, thus you may need to press it every time you join the game if you don't want the lines and markers to block your view.

![img3.1](https://github.com/Lileep/PixelmonDetector/blob/main/tutorial_imgs/3.1_pixelmon%20detector(disabled).png)

# Showing info after right-clicking

Make sure you've set `allowRightClickInfo` to `true` in config before using this function. Then, when you right-click a pokemon with nothing in your hands, the info(such as ivs, natures and abilities) of the pokemon would be exposed, just like how Ras's lens do.

Although this function can be freely used in client, you can't use it in any server unless that server also has Pixelmon Detector installed and the corresponding config is set to `true`.