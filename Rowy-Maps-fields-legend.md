This page is a documentation for all the fields in the BAR Maps Rowy table at https://rowy.beyondallreason.dev/.

### Spring Name

The static unique reference for the map, usually created by `{name} {version}`. This field must be set. This field also needs to be unique on the list.

### Display Name

Pretty name for the map to show e.g. on the website. It's automatically derieved from Spring Name on first entry, but it can be edited to whatever other value later.

### Parsed

Automatically generated field idicating whatever the map parsed succesfully or not. This field is live interactively updates after you modify the "Spring Name" field

### Thumb

Automatically generated thumbnail of the map from the map texture.

### Dimensions

Automatically extracted map dimensions.

### DL

Automatically generated download link to the map file in CDN.

### Terrain

A tag describing the properties of the map. Check how it's used on the website: https://www.beyondallreason.info/maps

### Tittle

This is a separate Title / Tagline for the map. For example use "Fight among the big Fjords" or "Heated skirmishes in the red sand". Something short and catchy. See it's usage e.g. on https://www.beyondallreason.info/map/all-that-glitters

### Description

Give the map a short paragraph or two of description. Something about the unique bits/mechanics, or general favoured playstyle. Maybe an additional tip/hint.

### Author

Name of the author of the map.

### Game Type

What are the supported game types for the map: 1v1, ffa, team, or pve.

### Team Count

What is the optimal team count for the map.

### Player Count

What is the maximum number of players that can comfortably fit in the map. In almost all except FFA cases it's related to the team count.

### Startboxes

Subtable with configuration of the startboxes for the map. There can't be more then one configuration for the given team count.

#### Teams

Automaticaly filled in column based on number of configured startboxes.

#### Startboxes

Graphical editor for the given startbox configuration. **Remember to click save button** when leaving the editor to save changes so they are not discarded.

#### Max Players Per Starbox

How many player fit in every individual startbox. This value times number of startboxes is then compared to the top "Player Count" to verify that fields are set correctly.

### Certified

Whatever the map is BAR certified, or should show up as classic. All new maps should be marked as certified.

### Special

Some special property of the map. Not sure (?) if it has any semantic meaning at the moment, it was defined in Chobby.

### Photo

Top down shot of the map in-game and as flat as possible / use as low as FOV as possible. A good way to do this is to use the (TAB on default-keys / CTRL-T on grid-keys) + Make sure to try and align your image as close as possible to your minimap/texture - so the metal spots line-up.

Important details:

- Always use **Hide UI** for all shots (F5 on default-keys / CTRL-F7 on grid-keys)
- If needed, **tweak fog settings** in settings "Dev" Tab - if zoomed out shot is too foggy.
- **Increase feature draw distances** to as high as possible (can be done with `/featuredrawdistance 300000` and `/featurefadedistance 300000`)
- you can change the maxheight of the camera with `/OverheadMaxHeightFactor 3` (3x more range)

One way to actually get the shot:

1. Open map in skirmish, remove all AIs and move yourself to the spectator
1. Remove all startboxes
1. Start the game
1. Adjust the view and tweak it according to the points above
1. Make screenshot with F12

Min width/height: 1024px.

### TMD

You can upload your World Machine TMD file there instead of including it into the map file to reduce map file size.

### Sync To Repo

Button to click to create a PR in this maps-metadata repo with changes for this single map.

### Background image

Should be a nice overall view of the map - preferably with DOF widget enabled, so it works well as an background image
Min width 1920px

### Perspective photo

Shot with normal FOV (30-40). It should be a transparent PNG - Use a tool like Photoshop, or Remove.bg (turn of map edge extension for best results). **Not a too low angle**, you should get a nice overview of the map.

Min width: 1440px.

### In Game Shots

Should be cool/interesting/unique details of the map. Don't overload it with too many similar shots. Some units in shots are okay, as this can help convey scale.

Min width: 1920px.