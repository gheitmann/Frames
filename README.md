# Frames for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/frames
- Original author(s): Lbr_Lion
- Licence: No licence information was published in the original extension listing; all rights remain with the author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **Frames** skin (1.4.2.0 by lbr_lion) to MediaPortal 1.39,
x86 and x64. Frames is a 1280x720 skin with the Yellow and Green themes,
animated frame overlays, HTPCInfo/weather media and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `Frames-1.4.3.5-MP139.mpe1`, 39,644,707 bytes, 2,482 files |
| Extension GUID | `a49a6155-3deb-448a-b519-e701ba02b8e3` |
| SHA-256 | `d400bfcdc910394c4fbe5e7783d3c2b70c91b65b32cfb974a78f14b629f9b2df` |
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
  MyFilms (`MyFilms.xml:22,2002,2003,2012`), MyPrograms (`myprograms.xml:3`),
  ShowTimes
  (`ShowTimesGUI.xml:51-53,55,56`). Those plugin packages keep their own
  layouts until the Frames layouts define the controls.
- 1.4.3.1: `RadioTime.xml` gains the Fast Presets button (control 11,
  `#RadioTime.Translation.FastPresets.Label`) between Random (10) and the
  MPEI update button, taken from the RadioTime plugin's own Frames layout;
  RadioTime no longer logs missing controls. P4 sweep x64 53/56 (same three
  pre-existing sweep failures), x86 56/56, 0 skin errors.
- 1.4.3.2: `FritzManager.xml` carries the FritzBox Feed label control (id 4711,
  property `headerLabel`) from the FritzBox plugin's Frames layout; FritzBox no
  longer logs a missing control id for Frames. P4 sweep after standalone
  install into both portable clients: FritzBox window 464554871 opens on x64
  and x86, 0 missing controls, 0 skin errors.
- 1.4.3.5: MPEIPlugin compatibility stub controls added to the Extensions layouts where the skin's older layout lacked the bound control ids (myextensions2.xml 9/10/11, myextensions2settings.xml 3, myextensions2info.xml 9); P4 sweep after standalone install into both portable clients: MPEIPlugin window 801 opens on all 21 complete skins x64 and x86 with 0 missing controls, 0 skin errors.
- 1.4.3.4: `myprograms.xml` adapted to the 1.39 MyPrograms layout contract: the Layout and Switch View buttons are menubutton controls (controls 2 and 5), Refresh stays control 4, and the window carries the invisible sort button stub (control 3). MyPrograms no longer logs missing control ids or button type conversion errors for Frames. P4 sweep after standalone install into both portable clients: MyPrograms window 3 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors.
- 1.4.3.3: `myEmulators.xml` carries the invisible MyEmulators compatibility stub
  controls (9 `headerText`, 101-110 `starimage1-10`) from the plugin layout;
  MyEmulators no longer logs missing control ids for Frames. P4 sweep after
  standalone install into both portable clients: MyEmulators window 50910 opens
  on x64 and x86, 0 missing controls, 0 skin errors.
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
`Frames-1.4.3.5-MP139.mpe1`, then select **Frames** in the skin settings.

Origin and licence: see `NOTICE.md`.

## ShowTimes layout (1.4.3.6)

The skin now owns the ShowTimes layout: `tree/skin/Frames/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package. The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 1.4.3.6 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (1.4.3.7)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/Frames/MyFilms.xml` now has invisible compatibility stubs for the bound ids the layout lacked (loadingImage 22, logos 2002, 2003, 2012). The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.4.3.7 rebuilt with the replaced layout member(s) (tree/skin/Frames/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.4.3.8)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/Frames/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/Frames: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.4.3.8 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## WebBrowser layout compatibility (1.4.3.9)

WebBrowser.xml now carries the invisible compatibility stub buttons the WebBrowser plugin (window 16002, shipped by the Avalon and Mustayaluca packages) binds via [SkinControl]: 2 btnBack, 3 btnForward, 4 btnRefresh, 5 btnStop, 6 btnHome, 8 btnUrl (type button, 1x1 at -10,-10, visible no); the placeholder layout only had a background image. no design changes; the complete WebBrowser layout other maintained skins carry uses the same six button controls.

Package 1.4.3.9 rebuilt with the replaced layout member (`WebBrowser.xml`); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: WebBrowser window 16002 opens on all 3 skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-webbrowser-x64.log, logs/sweep-webbrowser-x86.log).

## MyFilms detail layout compatibility (1.4.4.0)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 1.4.4.0 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (1.4.4.1)

Round-2 plugin layout fixes for MediaPortal 1.39: `hiddenmenu_tab_up.png`, `SleepControl.xml`, `mpNZB.xml`, `myEmulators.xml`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 1.4.4.1 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MailTip footer buttons (1.4.5.0)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 1.4.5.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (1.4.5.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.4.5.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.

## MediaPortal 1.39 REVIEW baseline fixes (1.4.5.2)

MediaPortal 1.39 skin fixes.

* axiscameras.xml: replace the undefined TitanLight12 font with font12.
* Package 1.4.5.2 rebuilt with the replaced/added payload members; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86).
