# Download
Download link for Samsung Music, please do not mirror or reupload the file

- [Samsung Music Build 1.9.2 (latest)](https://devuploads.com/hz7tjgy0etfy)
- Spotify and Melon no longer separated, you can switch from Customizations

### Please read [FAQ](https://github.com/AyraHikari/SamsungMusicPort?tab=readme-ov-file#faq) before asking some questions

#### Also consider my own creation that highly referenced from Samsung Music: https://github.com/AyraHikari/AyraMusic

# Changelog

## [Version 1.9.2](https://devuploads.com/hz7tjgy0etfy)
- Fixed lockscreen control for Android 15 or lower. Please note it was deprecated for Android 16 above from samsung code

## [Version 1.9.1](https://devuploads.com/r68evkb3px4f)
- Fixed widget cannot be added
- Fixed set as ringtone and alarm
- Fixed changing cover or album art causing app crashes
- All previous patches remain

## [Version 1.9.0](https://devuploads.com/k4zi5gmlkj2t)
- New port, based on version 16.2.46.0 (One UI 8.5)
- Fixed crash when editing track details and re-numbering tracks ([#45](https://github.com/AyraHikari/SamsungMusicPort/issues/45), [#63](https://github.com/AyraHikari/SamsungMusicPort/issues/63))
- Fixed crash in the cover/preview picker ([#49](https://github.com/AyraHikari/SamsungMusicPort/issues/49))
- Fixed crash after applying a new album cover ([#70](https://github.com/AyraHikari/SamsungMusicPort/issues/70))
- FLAC albums now show the embedded date instead of "Unknown" ([#68](https://github.com/AyraHikari/SamsungMusicPort/issues/68))
- Disabled OEM force dark, so the app theme is not inverted on HyperOS/ColorOS/Flyme ([#44](https://github.com/AyraHikari/SamsungMusicPort/issues/44))
- Fixed DLNA/AllShare startup and SD-card detection on AOSP
- Settings detail screens no longer slide under the status bar
- New Customize settings: Melon (Korean) version, true dark mode, launcher name (`Samsung Music` / `Music`), Check update
- Android Auto support verified working ([#24](https://github.com/AyraHikari/SamsungMusicPort/issues/24))
- All previous patches remain

## [Version 1.8.1](https://devuploads.com/users/ayrahikari/34623/1.8.1)
- Fixed widget for Android 16
- Added and ported new two music widget directly from One UI 8.5
- Added crash logger and app debug logger, so you can easily report bugs or app was unexpectedly crash
- Make sure create the issue in here https://github.com/AyraHikari/SamsungMusicPort/issues, instead of my PM or email. So i can easily track the issues and fix it when i have free time

## [Version 1.8.0](https://devuploads.com/users/ayrahikari/34603/1.8.0)
- New port, based on latest version 16.2.45.1 (One UI 8.5)
- Samsung did patch some kakao security, so I had to patch it again
- App title, bottom bar, and tab now has accent color
- Lock screen music control now has been added again (please note you have to grant settings manual, and some firmware did not work at all. Samsung disable it on Android 16 Baklava, but i've force enabled it so it may not work on Android 16+)
- All patched features is remaining same like old version

## [Version 1.7.2](https://devuploads.com/users/ayrahikari/34602/Music)
- Added icon and app name basic customization
- Fixed album cover change, please use [SamsungGallery-lite.apk](https://devuploads.com/tj1duijvaz76) or [Samsung Gallery Port](https://devuploads.com/r2c03ot0zwy2)
- Minor fix on lyric sync (use .lrc with same music name to sync lyric)
- [Let me know if there's any new issues](https://github.com/AyraHikari/SamsungMusicPort/issues)

## [Version 1.7.1](https://devuploads.com/users/ayrahikari/34602/Music)
- Bump version! Based on version 16.2.41.9 (latest)
- [Fixed "Control music from lock screen" is missing](https://github.com/AyraHikari/SamsungMusicPort/issues/30#issuecomment-3209690941)
- [New "Music with screen off" feature (please test?)](https://github.com/AyraHikari/SamsungMusicPort/issues/30#issuecomment-3209690941)
- Fixed audio glitches during seeking
- [Let me know if there's any new issues](https://github.com/AyraHikari/SamsungMusicPort/issues)

## [Version 1.7.0](https://devuploads.com/users/ayrahikari/34602/Music)
- New port! Based on version 16.2.41.4 (latest)
- Some new frameworks implementation, may have some issues.
- New nice animations
- Trying to implement for Android 16 (please test)
- Re-implemented material you colour

## [Version 1.6.2](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed app name on both light/dark mode
- Fixed crashed when trying to editing a music
- [Let me know if there's any new issues](https://github.com/AyraHikari/SamsungMusicPort/issues)

## [Version 1.6.1](https://devuploads.com/users/ayrahikari/34602/Music)
- Now added `Material You` color tint (Android 12+ only)
- [Fixed seek music when playing with bluetooth (if you're not fresh install, apply this workaround)](https://github.com/AyraHikari/SamsungMusicPort/issues/16#issuecomment-2644035998)
- New app title from One UI 7.0
- Keep old icon because it's cool
- [Let me know if there's any new issues](https://github.com/AyraHikari/SamsungMusicPort/issues)

## [Version 1.6.0](https://devuploads.com/users/ayrahikari/34602/Music)
- New port based on 16.2.38.2 (may have new issue)
- Revert changes, name is `Samsung Music` now
- Some changes from Samsung Official
- Let me know if there's any new issues

## [Version 1.5.1](https://devuploads.com/users/ayrahikari/34602/Music)
- Name changed from `Samsung Music` to `Music`
- Fixed crashes on several devices (esp. HyperOS)
- Little changes on server updates
- Galaxy Buds Touch and Hold Support
- Let me know if there's any new issues

> If you're updated to 1.5.1 early and crashed, please re-download again because i've updated the fixed one in same version

## [Version 1.5.0](https://devuploads.com/users/ayrahikari/34602/Music)
- New port based on 16.2.36.2 (may have new issue)
- Added Galaxy Wearable new integration
- Added EarBuds button receiver serrvice
- All previous patches has been implemented
- Let me know if there's any new issues

## [Version 1.4.3](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed A2DP
- Fixed listen with Bluetooth
- Fixed Galaxy Watch series integration

## [Version 1.4.2](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed external storage for some ROMs
- Fixed Melon account login (Kakao)
- Note: It's safe to use my port, you can verify traffic if unsure
- Note again: Don't install from outside of my download link, else it may not my legit port. If it was modified by others, someone may steal your kakao account

## [Version 1.4.1](https://devuploads.com/users/ayrahikari/34602/Music)
- New port version 16.2.34.0
- Fixed editing music making app crash
- Fixed startup app crash on some devices
- Fixed fine volume crash
- Fixed volume player button

## [Version 1.4.0](https://devuploads.com/users/ayrahikari/34602/Music)
- New port version 16.2.33.6
- New UI based on One UI 6.0
- New player notification UI
- SD Card and OTG detection is fixed 🎉

## [Version 1.3.5](https://devuploads.com/users/ayrahikari/34602/Music)
- Added lockscreen controller (if doesn't work, re-enable settings)
- Added music screen off (probably not work)
- Fixed bluetooth connection settings

## [Version 1.3.4](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed search bar for spotify and melon version

## [Version 1.3.3](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed app crash in several rom
- Fixed playlist crash

## [Version 1.3.2](https://devuploads.com/users/ayrahikari/34602/Music)
- Updated, new port based on 16.2.32.1
- Fixes all bugs from previous patch

## [Version 1.3.1](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed player speed
- Fixed crossfade
- Fixed Smart volume

## [Version 1.3.0](https://devuploads.com/users/ayrahikari/34602/Music)
- New port based on 16.2.31.1
- Updated domain API
- Fixed changing track information
- Fixed equalizer button
- Fixed crashing when app trying to call hover popup
- Fixed search text music result goes blank
- Fixed spotify search music thumbnails
- Fixed spotify search crashes when click

## [Version 1.2.7](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed changing track information

## [Version 1.2.6](https://devuploads.com/users/ayrahikari/34602/Music)
- Bump latest version: 16.2.30.0
- Fixed crashing when volume pressed on media player
- Fixed random crashing when app trying to call incompatible framework

## [Version 1.2.5](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed equalizer button
- Fixed crashing when app trying to call hover popup
- Fixed search text music result goes blank
- Fixed spotify search music thumbnails
- Fixed spotify search crashes when click
- Added more samsung frameworks for prevents future crashes

## [Version 1.2.4](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed verify error detection in some country region
- Fixed Melon services in some country region
- Bring back two version: Spotify and Melon
- Known issues: text search blank (i messed up with regex, will fix it later)

## [Version 1.2.3](https://devuploads.com/users/ayrahikari/34602/Music)
- New port, based on build 16.2.29.8
- Spotify should be working now
- Enhance widget layout (samsung changelog)
- Support TOS / One UI5 (samsung changelog)

## [Version 1.2.2](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed edit track detail not working
- Fixed crashing after changed track detail
- Fixed crashing after deleting some music
- Fixed updater logic failure
- Now app has two version: Spotify and Melon
- Bump version build to 1622809201

## [Version 1.2.1](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed an issues where Android 11 cannot play any music
- Fixed mismatch API detection
- Fixed crashing on queue
- Fixed knox detection on several country region

## [Version 1.2.0](https://devuploads.com/users/ayrahikari/34602/Music)
- This is new port of Samsung Music, this changelog fix from previous port build. Others are from Samsung itself.
- Bump version to 16.2.28.9 (1622809100)
- SD Card detection fixed (Tested on OTG)
- Equalizer fixed
- Crossfade fixed
- Skip fade track fixed
- Changed updater API inside, so you'll noticed in-app when there's an update

## [Version 1.1.4](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed storage issues for some devices (tested on OOS 11, Android 11)
- Signed as non-debuggable for prevent app detected as unsecure (Uninstall old version to install latest one)

## [Version 1.1.3](https://devuploads.com/users/ayrahikari/34602/Music)
- Based on latest build (16.2.26.15)
- Enabled UHQ audio support
- Disabled Samsung Equalizer function (Didn't ported yet)
- Fixed Android built in notification!
- Fixed devices storage issues!
- Fixed app animations
- Spoofed as ID and XID firmware (Indonesia region)
- Hiding music are working
- Some changes based on Samsung build

## [Version 1.1.2](https://devuploads.com/users/ayrahikari/34602/Music)
- Notification FIXED
- Fixed title and album don't sync
- Fixed lyric
- Fixed search engine, and spotify
- Built with full languages

## [Version 1.1.1](https://devuploads.com/users/ayrahikari/34602/Music)
- Fixed storage issues in modern devices
- Removed notification, so you don't need to disable by manual
- Lyric has been fixed
- I've added original languages to apk, so there's no need to reupload two version

## [Version 1.1.0](https://devuploads.com/users/ayrahikari/34602/Music)
- Bump app version to the latest one (OneUI 3.0) (unstable)

## [Version 1.0.0](https://devuploads.com/users/ayrahikari/34602/Music)
- Initial release port (stable)
