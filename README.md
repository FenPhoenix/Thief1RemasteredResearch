# Thief: The Dark Project Remastered Research

### Disable intro movies

You can pass the argument `-skipmovies` to the game to skip the three different logo videos, and also the text screen
that cares enough about your photosensitivity to bother you every startup about it, but doesn't care enough to give
you sufficient time to actually read it.

### Keybinds

The game by default comes with a weird key setup that autoruns with shift to walk, and your walk and run speeds are
different than you may be used to with NewDark. There is, however, a `user.bnd` file in `%UserProfile%\Saved Games\Nightdive Studios\Thief Remastered`,
and you can use your NewDark keybinds to get the NewDark-like movement. It's been so long since I played OldDark Thief 1
that maybe T1R's movement is actually like the original, but if you've been playing NewDark Thief 1 with Thief 2-style
keybinds like me, then you can still do that, but you need to manually copy your user.bnd file over, or just copy certain binds into T1R's file, or whatever you want.

### FM storage format

T1R-specific FMs are packaged in `.kpf` files, which appear to be simply renamed Zip files.

The game can load FMs from folders or from `.zip` or `.kpf` files. It recognizes `.7z` files in the in-game "Campaign" selector,
but it doesn't actually load them up when you go to play. I assume this is because solid archives cannot be
performantly or efficiently loaded from. So this means that to check which FMs are installed for T1R, one should
look for `.zip` files, `.kpf` files, and folders.

`.rar` files are not recognized at all, which is unlike FMSel (although that's an FMSel feature, not NewDark).

When a `.zip` file and folder with the same names exist, the game shows both (as for example `1MIL_Alcazar_v1` and
`1MIL_Alcazar_v1.zip`), individually selectable. However, when you select either one, the one it actually loads
up for play is always the `.zip` one. To be able to actually play the folder one, you have to rename it.

I suspect the campaign selection and campaign play parts of the code may have been written by different people, as
they seem to have many differences in the details of their behavior, and don't always agree on what's valid.

### T1R FM metadata

The stock `.kpf` FM files have `campaignimage.png` (an fmthumb-like image) and `campaigninfo.json` (metadata: title/author/description etc.)

The Tarnished Mirror's `campaignimage.png` is 347x187. Unknown if this exact size is required.

The Tarnished Mirror's `campaigninfo.json` contains the following fields:  
`title`  
`version`  
`description`  
`author`  
`mod_hd`  
`requirements`  

The `description` field is multi-language, and is formatted like this for example:

```json
"description": {
    "en": "<description here>",
    "fr": "<description here>",
    "de": "<description here>",
    "it": "<description here>",
    "es": "<description here>",
    "pt": "<description here>",
    "ja": "<description here>",
    "zh-Hans": "<description here>",
    "zh-Hant": "<description here>"
}
```

 TTM's `mod_hd` value is `ttm_hd`. Not totally sure what this field means.
 
 TTM's `requirements` value is an empty array, so it's an array, but it's unknown what its contents should be.
 
 `thiefee.kpf` also has a `campaigninfo.json`, also with an empty `requirements` field.
 
 No other `.kpf` files in the basic install have `campaigninfo.json`.

In `%UserProfile%\Saved Games\Nightdive Studios\Thief Remastered\saves`, FMs have have folders with their saves
in them, and also sometimes a `missionSelect.json` with a bunch of data in it including what looks to possibly be
a played-time stamp, but with a value that doesn't really match up with what play time should be - it's too low
for milliseconds, too high for seconds etc. Anyway, this `missionSelect.json` file is not always there, and I
don't know what causes it to be there or not.

### Mods

NewDark mods are supported, you have to enable them in-game through Extras -> Mods. They appear to only apply to
that one session, and you have to keep re-applying them every time you play, annoyingly.

However, I'm not sure if you can pass mod enables/disables to the game, as the way you do that with NewDark is
through the API, which T1R doesn't appear to have. It can't support the NewDark FM loader API because that
requires loaders to be 32-bit by necessity of NewDark game executables all being 32-bit, but T1R doesn't appear
to have a 64-bit version of the API either. So the only way to pass mod includes/excludes would be temporarily
mucking with `cam_mod.ini`, as far as I know.

### FM filenames

The game appears to support FMs with arbitrary length names and every legal Windows path char except `+` and `;`.

Note: NewDark says that file/dir names over 30 chars "may have worked" or "may sometimes work", but that it
shouldn't be done. This might mean T1R may "appear to work" for longer FMs but may not have removed the limit
properly, or it may have, but we can't really know.

FMSel replaces all of the following characters with underscores when it creates installed folder names for FMs:  
`+;:.,<>?*~| "`

T1R would need these characters replaced with underscores (to follow convention, or otherwise replaced with at least something valid):  
`+;`

### Screenshots

Screenshots can be taken through Steam, but Steam puts them in some ridiculous directory
(`C:\Program Files (x86)\Steam\userdata\<User ID>\760\remote\4200960\screenshots`) and they're just named as a
date/time stamp and an appended number. No way to link them to a particular FM. A bind can be added to `user.bnd`
to take screenshots (`bind print_screen screen_dump`), and `screen_dump` can be executed from the in-game console
and it does not give a "command not found" message, but either way it appears to do nothing. No screenshots are
saved to the saved-games directory or anywhere else that I can find.

I don't have the GOG version but presumably the situation would be similar.

### FM loading

You can pass an FM on the command line like `-fm=TDP20AC_theburningbedlam` for example, but then
if there's also an FM specified in `cam_mod.ini`, the game just loads no FM at all. So if you wanted
to be robust, you'd have to do temp modifications to `cam_mod.ini` to specify an FM before starting
the game, and the remove it after game exit, like [AngelLoader does](https://github.com/FenPhoenix/AngelLoader/blob/a888e9f1b9d56c25a9e721229f2188e9b3e9bd05/AngelLoader/GameConfigFiles.cs#L538).

Note that any FM name passed to the game must not have a file extension appended. If you want to load up
_The Tarnished Mirror_ for example, you should pass `thief-ttm`, not `thief-ttm.kpf`.

Note that if an FM is specified in `cam_mod.ini` and a space is at the end, the game will crash on startup, at least
on version 1.1.7314.0 (the launch day version) anyway. If you write
an `fm` line into `cam_mod.ini`, ensure there are no spaces at the end of the FM name. There shouldn't be anyway
because that would be an invalid file name (at least on Windows), but yeah.

### Bugs / quirks

T1R's engine ("KexDark") inherits NewDark <=1.27's bug of greater-than-16-bit audio files being broken. Endless Rain, for example, plays static instead of the rain sound. FM loaders should convert >16-bit audio files to 16-bit when they interface with T1R.

KexDark does NOT appear to inherit the NewDark <=1.27 bug where `character_detail 0` gets written out to the global config file, as manifested in _Ascend The Dim Valley_. However, the gamma of "1." from _ATDM_'s fm.cfg _does_ get written out globally, but that may be because it kind of _is_ a global setting and FMs aren't really expected to be changing it. But the worst bug is dodged, anyway.
