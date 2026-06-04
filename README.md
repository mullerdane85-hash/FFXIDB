# FFXIDB

Drop-in copy of the FFXIDB Windower 4 plugin (DLL + default settings + zoom
data) from a working install. Pull this repo to a clean Windower install and
the three files land at the right paths automatically.

FFXIDB is a third-party Windower 4 **plugin** (compiled DLL, not a Lua addon)
that adds an in-game minimap with PC/NPC/mob markers plus a zoom-able map
overlay. This repo doesn't contain the original source — only the working
binaries needed to run the plugin.

## What's in here

```
plugins/FFXIDB.dll              the plugin binary
plugins/settings/FFXIDB.xml     plugin settings (window pos, colors, defaults)
plugins/FFXIDB/map/zoom.json    per-zone default zoom levels
```

## Install

From your Windower 4 install root (the folder that contains `addons/`,
`plugins/`, `scripts/`, `Windower.exe` …):

```sh
# Pick whichever you prefer:

# Option A — clone next to your install and copy the plugins/ subtree in:
git clone https://github.com/mullerdane85-hash/FFXIDB.git
cp -r FFXIDB/plugins/* <windower_install>/plugins/

# Option B — pull straight into the install root (only adds these files;
# nothing existing is touched as long as you don't already have FFXIDB):
cd <windower_install>
git init   # only if you don't already have a repo here
git remote add ffxidb https://github.com/mullerdane85-hash/FFXIDB.git
git fetch ffxidb
git checkout ffxidb/main -- plugins/FFXIDB.dll plugins/settings/FFXIDB.xml plugins/FFXIDB/map/zoom.json
```

Then restart Windower so the plugin DLL gets picked up.

## After install

`FFXIDB.xml` ships with a `<global>` block plus a per-character `<Kalitzo>`
block — that's the install-of-origin's character and you don't have to keep
it. Add your own character block under `<settings>` so FFXIDB has somewhere
to remember your window position:

```xml
<settings>
    <global>
        ...
    </global>
    <YourCharacterName>
        <X>0</X>
        <Y>0</Y>
    </YourCharacterName>
</settings>
```

If you skip this, FFXIDB falls back to the `<global>` `X`/`Y` (currently
`0,0`) and parks the window in the top-left corner on first run. Drag it
where you want and the plugin will write a new block for your character on
exit.

## The minimap PNG pack (separate, not in this repo)

FFXIDB's minimap renders from a PNG-per-zone pack that lives next to
`zoom.json`. That pack is **~1.9 GB**, way too large for a git repo, so it
isn't included here. If your minimap is blank after install, that pack is
what's missing — the same place you got the FFXI HD map DAT pack is usually
where the FFXIDB minimap pack is too (community Discord / forum post).

Drop it into `plugins/FFXIDB/map/` alongside `zoom.json`.
