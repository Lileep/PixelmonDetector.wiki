Following are configs that need special instructions. Other configs are as their names imply.

**Note: As Forge removed in-game config editing funtions in recent versions, it's highly recommend to edit the config before starting the game due to the special usage of configs in this mod. I'll gradually support dynamic config editing via mods like [Config Menus for Forge](https://www.curseforge.com/minecraft/mc-mods/config-menus-forge).**

# General
## allowRightClickInfo `(boolean)`

Whether to allow right click to expose Pokemon details(ivs, nature, ability) like how Ras's lens do when players' hands are empty.

This config is a bit harmful to servers since it performs like a free Ras's len, so its default value is `false`. If a server does not have Pixelmon Detector installed, no players will be able to use this function, even if their client has this mod and this config is set to `true`.

**If you're a server owner, set to `true` at your own risk!**

[markers]
	#The scale of markers' font size
	#Range: 1.0 ~ 5.0
	markerFontScale = 2.0
	#Whether to draw markers
	drawMarkersInWorld = true
	#Whether to draw the name and description of markers
	drawMarkersNameInWorld = true
	#No comment
	drawBossMarkers = true
	#No comment
	drawShinyMarkers = true
	#No comment
	drawSearchedMarkers = true
	#No comment
	drawSpecialMarkers = true
	#No comment
	drawPlayerPokemonMarkers = false
	#No comment
	drawNPCMarkers = false
	#No comment
	drawWormholeMarkers = true
	#No comment
	drawDenMarkers = true
	#No comment
	drawLootMarkers = true
	#No comment
	drawPokestopMarkers = true
	#No comment
	drawShrineMarkers = true
	#No comment
	drawZygardeCellsMarkers = true

[lines]
	#No comment
	drawMarkersInWorld = true
	#No comment
	drawBossMarkers = true
	#No comment
	drawShinyLines = true
	#No comment
	drawSearchedLines = true
	#No comment
	drawSpecialLines = true
	#No comment
	drawPlayerPokemonLines = false
	#No comment
	drawNPCLines = false
	#No comment
	drawWormholeLines = false
	#Whether to draw lines for dens. Note that lines still won't be drawn unless there's a pokemon inside the den
	drawDenLines = true
	#No comment
	drawLootLines = false
	#No comment
	drawPokestopLines = false
	#No comment
	drawShrineLines = false
	#No comment
	drawZygardeCellsLines = true

[searching]
	#Listed forms can be selected as searching filters in the searching screen. Feel free to add your custom palettes
	formFilter = ["alter", "strike", "ashen", "spirit", "pink", "valentine", "valencian", "summer", "christmas", "creator"]