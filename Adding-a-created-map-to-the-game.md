
This documentation provides a guide to adding or updating an existing map (for which an sd7 file is already prepared) in the game so that players can use it. [Guides](https://docs.google.com/document/d/1PL8U2bf-c5HuSVAihdldDTBA5fWKoeHKNb130YDdd-w/edit) and [checklists](https://trello.com/c/owiO7ZR6/340-map-pre-release-checklist) on how to create a map are not covered here.

Overtime, more and more steps here will be automated. However, for now, most steps remain manual. The manual steps, intended to be executed by a person, are marked with the 🧑 emoji. Automated steps, carried out by an automation, are marked with the 🤖 emoji.

⚠️**Warning:** Refer back to this documentation page often to ensure that you follow the most up to date list of steps as this is an ongoing area of development.

# Steps

### 🧑 Upload the map file

You can upload the map file to https://springfiles.springrts.com/. It makes it available across all Recoil/Spring Engine games.

<details>
<summary>Direct upload to BAR CDN</summary>

The map file can also be uploaded directly to the Google Cloud Storage Bucket [`bar-springfiles-syncer_assets-upload`](https://console.cloud.google.com/storage/browser/bar-springfiles-syncer_assets-upload) from where it will be transferred directly to our CDN, and will be available *only* on our CDN.

All members of the BAR’s Google Group (that included contributors) have permission to do this.
</details>

### 🧑 Prepare a map screenshot

Create a nice in-game top down screenshot of your map. The resolution needs to be **at least** 1024 pixels in the longest dimensions. You can use higher resolutions as the image will be automatically downscaled in subsequent steps. Save it as a high quality (≥ 95%) jpg.

### 🧑 Add map to Rowy

Sign in to our Rowy instance: https://rowy.beyondallreason.dev/. By default you will only have a viewer role. You need to ask Beherith, IceXuick, Nikuksis, or Marek to get an editor role.

In the Maps table, click “Add row” to create a new map. If you want to update an existing map, locate it on the list and modify its details.

- Start with the “spring name” column. When you fill it in, the “Parse” column will show text “Parsing…”. Once parsing is successful it will change to “Done” and automatically fill in a few of the fields.

  💡**Tip:** If “Parsing…” doesn’t change to “Done” after quite a bit of waiting (more than a minute), you can change the spring name column to something different e.g. add some random characters: “All That Glitters v2.1xxx”, the field will switch to “Map not found”, and then you can change it back to the correct spring name to retrigger parsing.
- Fill in the “Author” column.
- Upload the map screenshot from the previous step to the “Photo” column.
- Populate the other fields with the relevant details.

### 🧑+🤖 Propagate changes to the maps-metadata repository

Click the “Open PR 🔀” button located in the last column of the row you added to Rowy. This will after a moment generate a new GitHub pull request in the [maps-metadata repository](https://github.com/beyond-all-reason/maps-metadata) containing your changes. See [this example merged pull request](https://github.com/beyond-all-reason/maps-metadata/pull/38).

A map curator will review the pull request and merge it if there are no issues. If problems exist, they will connect with you via Discord to address them.

You can update the open pull request with new changes by clicking the “Open PR 🔀” button again.

ℹ**Info**: If you forget to click the button, every 24 hours automation creates a pull request with *all* changes in Rowy to keep the repository and Rowy in sync.

💡**Tip:** You can trigger syncing for all maps manually by starting the [Sync Map GitHub workflow](https://github.com/beyond-all-reason/maps-metadata/actions/workflows/sync_map.yaml) in the repository. It’s useful for big changes that are touching many maps, e.g. adding a new column filled in for many maps.

> Map pull request approvers: IceXuick, Beherith, Nikuksis

### 🤖 Push changes to CDN

Once the repository change is merged, the automation will propagate changes to the https://maps-metadata.beyondallreason.dev/ service that is used by other pieces of infrastructure.

### 🤖 Push changes to Chobby

Changes will be automatically applied to the [BYAR-Chobby repository](https://github.com/beyond-all-reason/BYAR-Chobby):
- Update `mapDetails.lua`
- Update the minimap override image based on photo uploaded to Rowy and resize it appropriately
- Update the minimap thumbnail image

### 🧑 Update startboxes

Updating startboxes for maps is not automated yet thus you need to update them manually if the default split is not correct. Update the following:
- [`LuaMenu/configs/gameConfig/byar/savedBoxes.dat`](https://github.com/beyond-all-reason/BYAR-Chobby/blob/master/LuaMenu/configs/gameConfig/byar/savedBoxes.dat) in BYAR-Choby repo
- [`etc/mapBoxes.conf`](https://github.com/beyond-all-reason/spads_config_bar/blob/main/etc/mapBoxes.conf) in SPADS configuration

> Issue to automate: https://github.com/beyond-all-reason/maps-metadata/issues/27

### 🧑 Upload map to Google Drive folder

Upload the map file to the [BYAR-Maps Google Drive folder](https://drive.google.com/drive/folders/16eBcMpkgMTV9mlKxYmNda64X_dmCFdkk) so players can download it as part of the map pack.

> Permissions to the folder have: IceXuick, Beherith, Nikuksis, Floris, and PtaQ <br>
> Issue to automate: https://github.com/beyond-all-reason/maps-metadata/issues/28

### 🤖 Upload map to autohost servers

It’s required for people to be able to play the map in multiplayer. Currently, maps are pulled from the Google Drive folder every 4 hours.

> Issue to reduce the 4 hours waiting time: https://github.com/beyond-all-reason/maps-metadata/issues/26

### 🧑 Upload map to BAR live services server

Manually upload the map file via FTP to the [BAR live services](https://bar-rts.com/) server to `/www/maps/unprocessed` so replays and active games view include the map information.

> Permissions have: Jazcash, IceXuick <br>
> Issue to automate: https://github.com/beyond-all-reason/maps-metadata/issues/26

### 🧑 Add map to the website

Follow [these IceXuick’s instructions](https://discord.com/channels/549281623154229250/554307356360441876/1090972965765652560) to add the map to the website.

> Permission have: IceXuick <br>
> Issue to automate: https://github.com/beyond-all-reason/maps-metadata/issues/32

### 🧑 Customize game behavior for map

Several configuration files in the game repository alter game properties based on the map. Although not necessary for a basic map, it's good to understand their functions.

These files are located in the [`luarules/configs`](https://github.com/beyond-all-reason/Beyond-All-Reason/tree/master/luarules/configs) directory, examples are:
- Lava maps properties
- Map biomes configuration
- Critters locations

> Issue to automate: https://github.com/beyond-all-reason/maps-metadata/issues/40

### 🤖 Make map available in new lobby

Currently, the new lobby lacks a view of all maps. However, this function will be fully automated from the start, using the maps-metadata service.