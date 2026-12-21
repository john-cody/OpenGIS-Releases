# OpenGIS for Windows

[Download the latest version](https://github.com/john-cody/OpenGIS-Releases/releases/latest)

OpenGIS is a Windows x64 desktop application for mapping, working with local and online layers, and exploring terrain and watersheds. These are evaluation builds. Use authoritative data and independent checks before relying on analysis results.

## Choose one Windows download

Open **Assets** on the latest release. No GitHub account is required.

- **Setup-Windows-x64.exe** installs OpenGIS for your Windows account and adds OpenGIS and OpenGIS Offline to the Start menu. To uninstall, close the app and use Windows Settings → Apps → Installed apps.
- **Portable-Windows-x64.zip** runs without installation. Extract the complete archive to a new folder. Open the OpenGIS folder and double-click **OpenGIS.exe** or **Start offline.cmd**. Keep the files together.

The automatic **Source code** archives on GitHub contain this download guide only. Choose one of the two Windows files above to get the application.

Both downloads include the .NET runtime. The integrated window uses Microsoft Edge WebView2. No separate GIS installation is required. The packages are unsigned. Follow your organization's security policy and verify your download against **SHA256SUMS.txt** in the same release. In PowerShell, run `Get-FileHash` followed by the path to your downloaded file.

## What changed in 0.2.20

[OpenGIS 0.2.20 for Windows x64](https://github.com/john-cody/OpenGIS-Releases/releases/tag/v0.2.20) adds six cartography tools.

- Open large local GeoTIFFs and downloaded Cloud Optimized GeoTIFFs from **Add data → Browse local files**. Keep the original raster when moving a project.
- Design elevation shading with five colors, breaks in feet, lighting and contrast.
- Pair regional terrain with a finer grid that appears as you zoom in.
- Refine relief and political boundaries with a second light, ambient shading and adjustable glow.
- Check symbols and labels against the visible map under **Style → Map contrast → Check rendered map**.
- Use **Layout view → Print proof & tiled TIFF** for ICC soft proofs and RGB or CMYK TIFF output at a custom resolution, including 600 DPI.

This release is an unsigned evaluation build. Back up projects before saving them in the new version.

## Earlier changes in 0.2.17

New maps use **US Albers (EPSG:5070)**. Use **Settings → Map projection → Current map** for an open project or **Map defaults** for future maps. Existing projects without a saved projection open in Web Mercator. Standard and layered geospatial PDFs now use the current map projection. Field and explicit Web Mercator PDFs still use EPSG:3857.

Use the style designer for stacked strokes and more control over dashes. For large layers, choose display quality and Canvas worker settings. Optional CUDA processing has a CPU fallback. The local DuckDB library supports startup projects, and supported PostgreSQL and PostGIS tables can be edited with confirmation. Test on copies of your data. Production deployment approval and Windows publisher signing remain outstanding.

## Updates

This public update channel starts with **v0.2.10**. If you have an older version, download the new build once using the link above.

On startup and every 24 hours while running, OpenGIS checks the latest stable release anonymously at api.github.com. A notification links to the release when a newer version is available. You decide when to download and install. Save your work and close OpenGIS before upgrading. Install over an existing setup installation or extract the portable package to a fresh folder. Projects, preferences and downloaded areas remain on your computer.

Press **Ctrl + comma**, search for **Updates** and select **Check now** to check immediately. Choose **Manual only** and **Apply settings** to turn off automatic checks. Disconnected mode and administrator restrictions take precedence.

## Getting started

Press **F1** for the built-in field guide. Try a coordinate search, use **Add data** for layers and open **Basemap** to change imagery. USGS Topo is the default on a fresh connected profile. USDA NAIP is available from Basemap. Use **Downloads** to manage saved layers and imagery for offline work.

Online tools contact their respective data providers. Services, availability and coverage can change. Verify download dates and coverage before fieldwork. See the included Notices folder for third-party licenses. This independent project is not affiliated with or endorsed by the Open Geospatial Consortium or the agencies providing the data.
