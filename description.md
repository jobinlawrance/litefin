## Description

(In your own words: what it does and why you want it.)

- Shows who is in the current scene, with photos and roles, while the controls are visible or the video is paused.
- Needs the X-Ray server plugin: https://github.com/jobinlawrance/jellyfin-xray. Without it nothing changes.
- Up on the remote goes through the list. A button next to subtitles turns it on and off.
- Plugins can now add a button and a browsable list to the player controls (`addOSDButton()`, and `list: true` for `addOSDWidget()`). This part is in separate commits.
- New texts are in en-us only.
- Written largely with AI assistance (Claude), tested by me.

## Type of change

- [ ] Bug fix (non-breaking change that fixes an issue)
- [x] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [x] Documentation update
- [ ] Refactoring

## How Has This Been Tested?

- **Platform**: Tizen, and a desktop browser with Jellyfin 12.4
- **Device Model / Environment**: Samsung S90C 65" (QA65S90CAKLXL, 2023)
- **Build Variant Tested**: Modern
- New tests: `tests/XRayPlugin.test.js` and `tests/OsdPluginList.test.js`

To try it: install the server plugin, let it analyse a film, then play the film and pause.

## Checklist

- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review of my code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have updated the documentation accordingly
- [ ] My changes generate no new warnings
- [ ] I have added appropriate JSDoc comments

## Screenshots (if applicable)

Taken in a desktop browser.

![The list](https://raw.githubusercontent.com/jobinlawrance/litefin/xray-pictures/list.jpg)
![In the list with the remote](https://raw.githubusercontent.com/jobinlawrance/litefin/xray-pictures/remote.jpg)
![Turned off](https://raw.githubusercontent.com/jobinlawrance/litefin/xray-pictures/off.jpg)
