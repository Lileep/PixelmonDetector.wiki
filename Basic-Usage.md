# Showing lines & marks

This mod is able to show markers(include names, extra essential infos and some descriptions, with a beacon beam) of certain entities like pokemons and pokeloots, then draw lines between those entities and players' view.

In particular, lines of dens won't be drawn even when its corresponding config is set to `true`, unless there're pokemons in dens.

# Searching

If you would like to search specific pokemons, you can press `\` button(by default) to open the searching GUI. It works regardless of the character case.

* Localized searching

When you're going to search a pokemon, you can enter either its English name or its localized name.

e.g., Lileep in French is Lilia, so if your in-game language is French, you can write either lileep or lilia to search it.

* Fuzzy searching

The searching system supports simple fuzzy searching. You can write the first 2 characters of the pokemon name you would like to search no matter the chars are in your language or in English.

Additionally, there're 4 filters that can search pokemons conditionally. The usage is exactly what it looks like.

* Separators

Use the separator `,` to separate multiple pokemon names while searching. Additionally, I've added `;` and separators in other languages like `、`,`，`,`；` for non-native English speakers.

# Master switch

By default, `,` button can temporarily disable/enable all functions in this mod except showing info after right-clicking. The results of the triggered action won't be saved, thus you may need to press it every time you join the game if you don't want the lines and markers to block your view.