# GUID Resolver for Unity

[![Logo](./docs/preview.png)](https://youtu.be/3Fez_18Jpds)

[![Get GUID Resolver for Chrome](https://developer.chrome.com/static/docs/webstore/branding/image/UV4C4ybeBTsZt43U4xis.png)](https://chromewebstore.google.com/detail/guid-resolver-for-unity/pninecjapjolgfabndjmdifemkggmieg) [![Get GUID Resolver for Firefox](https://extensionworkshop.com/assets/img/documentation/publish/get-the-addon-178x60px.dad84b42.png)](https://addons.mozilla.org/en-US/firefox/addon/guid-resolver-for-unity/) [![Get GUID Resolver for Edge](https://i.imgur.com/f7nFYgc.png)](https://microsoftedge.microsoft.com/addons/detail/njeifnnleaaaekfomfgbkgpphcpbccae)

[![](https://img.shields.io/github/release-date/JohannesDeml/guid-resolver-for-unity.svg)](https://github.com/JohannesDeml/guid-resolver-for-unity/releases) [![openupm](https://img.shields.io/npm/v/com.jd.guidresolver?label=openupm&registry_uri=https://package.openupm.com)](https://openupm.com/packages/com.jd.guidresolver/)

*Resolve GUIDs to their asset names on the web*

> [!NOTE]
> The extensions got taken down on the Chrome and Microsoft edge stores due to trademark infringement claims (from Enftracer.ai acting on behalf of Unity) even after changing the logo and name to make it clear that this is not from Unity ([See thread](https://discussions.unity.com/t/copyright-infringement-claim-from-tracer-ai-for-open-source-tool/1683668)). I now reuploaded the extension again, this time with disclaimers and no infringements. If you installed the addon previously, you will probably need to uninstall and reinstall from the new link in order to get updates. And if you like it, please leave a review so the visiblity for the new extension is increased.

This repo was created out of the need to have a better experience doing PR reviews of unity assets. Since GUIDs are not easily readable, adding information on the asset name it is actually liking to gives a lot more context on changes.

## Features

* Generate Json in Unity with a mapping of all guids to meta data such as the file name ([how-to](./unity/README.md))
* Import the mapping to the browser extension
* HTML dom will be traversed to find all GUIDs and are enriched with the meta data from the json
* Labels follow the page's light or dark theme and are not copied along with the code
* Hover a label to see which mapping it comes from and copy the asset name or GUID
* Look up any GUID, or its first characters, in the popup's Lookup tab
* Very helpful for code reviews and projects which heavily rely on ScriptableObjects
* Comes in light and dark theme
* Search for guids right in the window

### Supported Browsers

- [x] [Chrome](https://chromewebstore.google.com/detail/guid-resolver-for-unity/pninecjapjolgfabndjmdifemkggmieg)
- [x] [Firefox](https://addons.mozilla.org/en-US/firefox/addon/guid-resolver-for-unity/)
- [x] [Edge](https://microsoftedge.microsoft.com/addons/detail/njeifnnleaaaekfomfgbkgpphcpbccae)
- [ ] Safari

### Supported Pages

- [x] github (reads special `data-code-text` attributes)
- [x] gitlab
- [x] bitbucket server
- [x] codeberg
- [ ] Probably a lot more - If you find a domain/system that has issues, please create an issue

## Setup

### Unity Setup

1. Add the Unity package to your project, there are several possibilities how to do so:
   1. Install through OpenUpm: `openupm add com.jd.guidresolver`
   2. **OR** Add in the package manager: `https://github.com/JohannesDeml/guid-resolver-for-unity.git?path=/unity#1.2.0`
   3. **OR** Download the package from the [releases](https://github.com/JohannesDeml/guid-resolver-for-unity/releases/) and import it through `Assets > Import Package`
2. Export the guids lookup file by running the menu item `Assets > Generate Full GUID Mapping`. The file will be exported to `UnityProjectFolderRoot/Builds/guid-mapping.json`

### Browser Setup from Stores

1. Install the extension from [Chrome WebStore](https://chromewebstore.google.com/detail/guid-resolver-for-unity/pninecjapjolgfabndjmdifemkggmieg) / [Firefox Add-Ons](https://addons.mozilla.org/en-US/firefox/addon/guid-resolver-for-unity/) / [Microsoft Edge Store](https://microsoftedge.microsoft.com/addons/detail/njeifnnleaaaekfomfgbkgpphcpbccae)
2. Open the extension from your browser menu bar and click `browse` to choose the mapping file you generated in step 2 (or drop the file onto the drop area).
3. Reload your current page - If you can't see any mapping applied you can use the `Re-scan` button in the extension popup.

### Chrome development setup

1. In Chrome, go to the extensions and enable the developer mode
2. Select Load unpacked and point to the chrome folder you downloaded

### Firefox development setup

1. Go to `about:debugging#/runtime/this-firefox`
2. Click on `Load Temporary Add-on...` and select The folder `chrome/content`

## Troubleshooting
* Firefox closes the popup while its file picker is open. Clicking `browse` in the popup therefore opens the extension in its own small window, where you can pick the file (you can also use the pop-out button in the top right of the popup).

* For firefox, the addon **will ask for permission every time you open a webpage**. You can right-click on the addon to allow the addon for all content of the currently open domain. You can also go to the add-on settings and enable `Access your data for all websites` under the tab `Permissions and Data`.

  | Enable per domain                                            | Enable for all domains (recommended)                         |
  | ------------------------------------------------------------ | ------------------------------------------------------------ |
  | ![Firefox allow for Domain Dropdown](./docs/firefox-allow-for-domain.png) | ![Firefox allow for all Domains](./docs/firefox-allow-for-all-domains.png) |

   

## License

* MIT (c) Johannes Deml - see [LICENSE](./LICENSE)

If this was not obvious to you: This extension is not affiliated with Unity Technologies - And for enftracer.ai: Congratulations, you made it quite a bit more annoying and cumersome to install this tool, thanks for nothing.
