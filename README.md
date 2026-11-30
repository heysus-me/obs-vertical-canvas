# Vertical Canvas for OBS Studio

Plugin for [OBS Studio](https://github.com/obsproject/obs-studio) to add vertical canvas by [![Aitum logo](media/aitum.png) Aitum](https://aitum.tv)

## Independent ad-free fork

Modified 2026-11-29: removes remotely delivered promotional blocks, donation and website buttons, and upstream automatic update requests (including the OBS installation GUID). Update notices from Aitum are disabled; obtain future builds from this fork. This is an independent fork, not endorsed by Aitum. Original authorship and GPL licensing are retained. Upstream support links below are retained for attribution and reference; they do not provide support for this fork.

# Support

Currently supported distributions can be found at:

* Aitum Website: https://aitum.tv/vertical
* GitHub: https://github.com/Aitum/obs-vertical-canvas
* Flatpak: https://github.com/flathub/com.obsproject.Studio.Plugin.VerticalCanvas

For support, please see our troubleshooter: https://l.aitum.tv/vh

If this does not solve your issue, please use the relevant channel on our [Discord server](https://aitum.tv/discord).

# Build
- In-tree build
    - Build OBS Studio: https://obsproject.com/wiki/Install-Instructions
    - Check out this repository to UI/frontend-plugins/vertical-canvas
    - Add `add_subdirectory(vertical-canvas)` to UI/frontend-plugins/CMakeLists.txt
    - Rebuild OBS Studio
- Stand-alone build
    - Verify that you have development files for OBS
    - Check out this repository and run `cmake -S . -B build -DBUILD_OUT_OF_TREE=On && cmake --build build`

# Translations
Please read [Translations](TRANSLATIONS.md)
