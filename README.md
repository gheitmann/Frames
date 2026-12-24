# Frames for MediaPortal 1.39

Unofficial port of the **Frames** skin (1.4.2.0 by lbr_lion) to MediaPortal 1.39,
x86 and x64. Frames is a 1280x720 skin with the Yellow and Green themes,
animated frame overlays, HTPCInfo/weather media and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `Frames-1.4.3.0-MP139.mpe1`, 39,644,278 bytes, 2,482 files |
| Extension GUID | `a49a6155-3deb-448a-b519-e701ba02b8e3` |
| SHA-256 | `d616033bb3a435a35fb825d1018a8416b80d462b026b3328750cab2559de4c99` |
| Static audit | 402 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts; 8 unresolved texture names are plugin/fallback assets |
| Client test | x64: `Main: Skin is Frames using theme Skin default`; Basic Home renders weather (Berlin 6 C overcast), MediaPortal header, 8-icon menu and clock/date, no missing textures; x86 loads the same skin with baseline-only log |

## Plugin layout ownership (1.4.3.0)

- Ingested 416 missing plugin layout and media files from 38 plugin MPE1
  packages into `tree/skin/Frames` (VeraControl, MyPipes, Frustration,
  ClickfinderProgramGuide, MySports, MyFilms, Trakt, MyHexxagon,
  MyVideoImporter, MP-TVSeries, MovingPictures, DownloadCentral, Connect4,
  Yahtzee and smaller sets).
- Adopted the plugins' invisible compatibility stub controls into the skin's
  own `movingpictures.xml` and `TVSeries.xml` (skin content unchanged).
- Rebuilt `Frames-1.4.3.0-MP139.mpe1` from the previous package manifest plus
  the 416 new entries; `SkinSettings.xml` remains the only `NeverOverwrite`
  entry.
- Portable client check (x64 and x86, all plugin packages installed):
  56/56 plugin windows open, 0 skin errors. Plugin packages that still log
  missing control ids against Frames' own older layouts: WebBrowser via the
  Avalon/Mustayaluca packages (`webbrowser.xml`), FritzBox
  (`FritzManager.xml:4711`), MPEIPlugin (`myextensions2.xml:10,11`),
  MyEmulators (`myEmulators.xml:9,101-110`), MyFilms (`MyFilms.xml:22,2002,
  2003,2012`), MyPrograms (`myprograms.xml:3`), RadioTime
  (`radiotime.xml:11`), ShowTimes (`ShowTimesGUI.xml:51-53,55,56`). Those
  plugin packages keep their own layouts until the Frames layouts define the
  controls.
- Standalone install removes 19 baseline files no skin package provides:
  8 MyTorrents universal media files (plugin-local), `SkinInfo.xml` /
  `MySkinInfo.xml` (Xtreme) and the 9 `MyTorrents-Frames-original-screens/`
  files replaced by the 7 top-level `MP-MyTorrents_*.xml` layouts.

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
`Frames-1.4.3.0-MP139.mpe1`, then select **Frames** in the skin settings.

Origin and licence: see `NOTICE.md`.
