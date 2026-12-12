# Korea DX Site Analyzer (한국 DX 사이트 분석)

A free, open-source tool for amateur radio operators in Korea. Tap anywhere in Korea to see how the local terrain helps or hurts each DX direction, and to add that terrain effect to a VOACAP-style propagation wheel.

- Targets: EU, EU long path, NA, NA long path, Caribbean, JA, VK/ZL, SA, AF, plus averages of six regions, of EU·NA·Caribbean, and of all directions
- Seven heatmaps:
  - terrain gain versus flat ground
  - vertical versus dipole (blue = vertical better, red = dipole better)
  - horizon angle: how high the terrain blocks the target sector
  - direction coverage: how many of the shown directions beat flat ground
  - two directions A vs B: which of two targets the terrain favours
  - best dipole height: lowest of 5/10/15/20 m that comes within 1 dB of the best height
  - seawater effect on a vertical: gain over the same site with the sea replaced by land
- Top 5 spots of the current heatmap are numbered on the map and listed under the selected point
- Antennas: ground-mounted 1/4λ vertical, elevated 1/4λ ground plane, inverted-L (vertical and horizontal lengths set by you), dipole, 2–5 element Yagi or a custom gain
- At the selected point: skyline, takeoff profile (10 km or near 2 km) with angle labels, elevation pattern, absolute and relative gain table (dBi and Δ), and direction wedges on the map scaled by absolute gain (dBi) or by the change versus flat ground (dB). Tap a row of the gain table to switch the target direction.
- Pin a point as A and compare every direction with the point you select next
- Save the map, the selected point and the gain table as one PNG image
- Propagation wheels for every target, with sunrise and sunset ticks for your site and the far end (grey line), 24 hours × 160 m to 6 m, using SFI, K and A (live from NOAA SWPC when reachable), with power and mode set in the wheel section
- Jump by coordinates or Maidenhead grid (e.g. `PM37mm`), or pick a peak, island or landmark from the list
- Settings: which directions to show, Yagi or extra TX gain, far-end antenna gain, ground type, manual takeoff angles or a looser angle range that includes one more hop, sea-level threshold for tidal flats, coastline overlay, analysis area size (10/18/30 km), bands shown
- Viewed tiles can be kept in the browser for use where the connection is poor (terrain from the stored copy first; map tiles from the server first)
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

- Terrain: a two-ray model (direct plus ground reflection). The reflection point is found by the image method on sloped terrain facets, with full seawater or ground Fresnel coefficients (fix suggested by Dominique, F6EPY, in December 2026). Blocked directions get a simple penalty below the horizon. Checked against a JavaScript port of the openHFTA engine on 16 synthetic profiles: on 20 m the median RMS difference in terrain gain fell from 5.4 dB to 3.2 dB, and on uniform slopes and hilltops to 0.6–2 dB. Hills and ridges in front of the antenna, and cliffs some way off, still differ by 5–10 dB, because HFTA also follows diffracted and multiply reflected rays. Profiles reach 16 km. SRTM includes some building and forest height. Use it to screen sites, not as a replacement for HFTA or NEC.
- Propagation: a simplified model inspired by VOACAP. Sporadic-E and atmospheric noise are not modelled. Confirm operating plans with VOACAP itself.
- AWS Terrain Tiles often record tidal flats and shallow water just above 0 m, so they look like land. Raise the sea-level threshold (1–3 m on the west and south coasts) and check with the coastline overlay. The heatmap is computed every 60–150 m and interpolated for display.
- Inverted-L: radiation is split between a vertical and a horizontal part in proportion to the squared standing-wave current on each part. This is a rough estimate, not a NEC model. The elevated ground plane is modelled with a fixed 0.5 dB radial loss.
- Takeoff-angle bands use the lowest-order F2 mode (fewest hops, each at most 4,000 km) across F2 heights of 250–350 km, with 1° below and 2° above. The loose option extends the top of the band to the angle of a mode with one more hop. You can also override them per target in Settings.
- SA is close to the antipode of Korea, so its bearing sector is very wide.

## 한국어 요약

한국어 전체 설명은 [README.ko.md](README.ko.md)를 보세요.


한국 어디서든 지형이 DX 방향별로 얼마나 유리한지 보여 주는 무료 오픈소스 도구입니다. **코드는 MIT 라이선스로 누구나 자유롭게 쓰고, 고치고, 배포할 수 있습니다.** 지도(OpenStreetMap)와 지형(AWS Terrain Tiles) 데이터는 파일에 들어 있지 않고 열 때마다 각 서버에서 불러옵니다. 지도에 표시되는 출처 표기는 지우지 말아 주세요. GitHub Pages 같은 웹사이트에 올려서 쓰는 것을 권장합니다.
