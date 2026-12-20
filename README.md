# Frames for MediaPortal 1.39

Unofficial port of the **Frames** skin (1.4.2.0 by lbr_lion) to MediaPortal 1.39,
x86 and x64. Frames is a 1280x720 skin with the Yellow and Green themes,
animated frame overlays, HTPCInfo/weather media and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `Frames-1.4.2.999-MP139.mpe1`, 28,424,327 bytes, 2,066 files |
| Extension GUID | `a49a6155-3deb-448a-b519-e701ba02b8e3` |
| SHA-256 | `6d536fd4263c3bbd6650b57086105bcc5c110f06b27d45d1a6225107949ee1dd` |
| Static audit | 402 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts; 8 unresolved texture names are plugin/fallback assets |
| Client test | x64: `Main: Skin is Frames using theme Skin default`; Basic Home renders weather (Berlin 6 C overcast), MediaPortal header, 8-icon menu and clock/date, no missing textures; x86 loads the same skin with baseline-only log |

## Port changes

- Added safe include stubs for obsolete plugin references `NetFlix.facade.xml`
  (MyNetFlix) and `common.window.xml` (RadioTimePresets).
- Updated window IDs to MediaPortal 1.39: `mediatipoverlay` 7979 -> 79800,
  `tvseries.fanart` 9813 -> 9812, Trakt related movies 87277 -> 87263,
  Trakt related shows 87278 -> 87262, `myemulators` 2497 -> 50910.
- Mapped the undefined `mediastream13` font (Anime3_Dummy) to `font13`; copied
  the missing `default.png` fallback.
- The outdated bundled `SkinTranslations.dll` is omitted; all original skin
  files, media and Yellow/Green themes are kept.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`Frames-1.4.2.999-MP139.mpe1`, then select **Frames** in the skin settings.

Origin and licence: see `NOTICE.md`.
