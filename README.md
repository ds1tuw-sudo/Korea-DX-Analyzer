# Korea DX Site Analyzer (한국 DX 사이트 분석)

A free, open-source tool for amateur radio operators in Korea. Tap anywhere in Korea to see how the local terrain helps or hurts each DX direction, and to add that terrain effect to a VOACAP-style propagation wheel.

- Targets: EU, EU long path, NA, NA long path, JA, VK/ZL, SA, AF
- Heatmaps: terrain gain versus flat ground, and vertical versus dipole (blue means the vertical is better, red means the dipole is better)
- At the selected point: skyline, takeoff profile with angle labels, elevation pattern, absolute and relative gain table (dBi and Δ), and direction wedges scaled by gain on the map
- Propagation wheels for every target, 24 hours × 160 m to 6 m, using SFI, K and A (live from NOAA SWPC when reachable)
- Jump by coordinates or Maidenhead grid (e.g. `PM37mm`), or pick a peak, island or landmark from the list
- Settings: which directions to show, Yagi or extra TX gain, far-end antenna gain, ground type, manual takeoff angles, sea-level threshold for tidal flats, coastline overlay, analysis area size (10/18/30 km), bands shown
- Optional official base maps from VWorld (Korean Ministry of Land) with your own free API key
- The page address keeps the selected point, band, target and polarisation, so a link opens the same view
- Korean (default), English and Japanese interface; works on phones

**The code is completely free.** It is released under the MIT License: use, copy, modify, share and sell it for any purpose. **No map or terrain data is built into the file.** Map tiles and elevation tiles are loaded live from their servers each time, and their providers' credits are shown on the map.

## How to use

Host the HTML file on any static website and open it in a current browser. With GitHub Pages: create a public repository, add the file renamed to `index.html` plus this README and LICENSE, then turn on Pages under Settings → Pages (branch `main`, folder `/`).

Opening the file straight from your disk may leave the map blank, because the OpenStreetMap tile server asks that requests carry a page address (Referer). Terrain analysis still works in that case.

The analysis area is 18 × 18 km (dashed square) inside a 50 × 50 km terrain box. Tap outside the square, choose a place from the list or enter a coordinate, and the area moves there.

## Licence and data

| Part | Owner | Terms |
|---|---|---|
| Program code | DS1TUW and contributors | MIT License |
| Map tiles (loaded live, not included) | © OpenStreetMap contributors | ODbL; OSM Tile Usage Policy |
| Elevation tiles (loaded live, not included) | AWS Terrain Tiles (Mapzen/Tilezen): SRTM courtesy of NASA/USGS, GMTED2010 (USGS), ETOPO1 (NOAA) and other sources | Attribution required: https://github.com/tilezen/joerd/blob/master/docs/attribution.md |
| Optional VWorld base maps (loaded live with your own key) | Ministry of Land, Infrastructure and Transport (VWorld) | VWorld Open API terms; register your hosting address with the key |
| Space-weather values (fetched live) | NOAA SWPC | US Government data |

Please keep the map credits visible. The OpenStreetMap tile server is a free, donation-funded service. This app loads only the tiles in view and has no offline download; please keep it that way, and switch to another tile provider if your use grows heavy.

Point coordinates in the list are approximate and are snapped to the nearby terrain maximum (peaks) or nearest land (islands). "VOACAP" describes the style of the chart only; this project contains no VOACAP code.

## Model limits

- Terrain: a two-ray model (direct plus ground reflection) with seawater or average-ground Fresnel coefficients, and a simple knife-edge loss for blocked directions. Profiles reach 16 km. SRTM includes some building and forest height. Use it to screen sites, not as a replacement for HFTA or NEC.
- Propagation: a simplified model inspired by VOACAP. Sporadic-E and atmospheric noise are not modelled. Confirm operating plans with VOACAP itself.
- AWS Terrain Tiles often record tidal flats and shallow water just above 0 m, so they look like land. Raise the sea-level threshold (1–3 m on the west and south coasts) and check with the coastline overlay. The heatmap is computed every 60–150 m and interpolated for display.
- Takeoff-angle bands use the lowest-order F2 mode (fewest hops, each at most 4,000 km) across F2 heights of 250–350 km, with 1° below and 2° above. You can override them per target in Settings.
- SA is close to the antipode of Korea, so its bearing sector is very wide.

## 한국어 요약

한국 어디서든 지형이 DX 방향별로 얼마나 유리한지 보여 주는 무료 오픈소스 도구입니다. **코드는 MIT 라이선스로 누구나 자유롭게 쓰고, 고치고, 배포할 수 있습니다.** 지도(OpenStreetMap)와 지형(AWS Terrain Tiles) 데이터는 파일에 들어 있지 않고 열 때마다 각 서버에서 불러옵니다. 지도에 표시되는 출처 표기는 지우지 말아 주세요. GitHub Pages 같은 웹사이트에 올려서 쓰는 것을 권장합니다.
