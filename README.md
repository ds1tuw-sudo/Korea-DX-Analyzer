**DXplus** adds EU/NA/VK-ZL, regional weights, weakest-region site ranking, setup sensitivity, optional ridge diffraction and reflection area models, and NEC export and comparison. The NEC folder is optional for web deployment. See [the guide](DXplus.ko.md).

# Korea DX Site Analyzer (한국 DX 사이트 분석)

## DX and local terrain

The profile buttons cover 500 m, 2 km, 10 km and 20 km. Fine source data are sampled at 5 or 10 m within the first 500 m where available. The site grid stays unchanged. DX uses EU, NA, VK/ZL, SA and AF equally. JA remains selectable separately. Re-export offline maps to include the new model and local elevations.

The dipole model normalizes the free-space radiated power across apex angles. It evaluates complex incident and direct fields separately before summing each polarization. Predictions have not been calibrated against measured site gain. See the [model review in Korean](DX-model-review.ko.md).

## Field edition

- On phones, choose Filters above the map. Swipe up or tap the summary to open all tabs. Swipe down to collapse. On desktops the map stays beside the analysis tabs. The overview uses two columns from 1200 px.
- Add up to five sites. Scores are recomputed with the same antenna, targets, elevation window and weights. Delta is relative to the best valid site. The horizon column uses the highest horizon among the representative bearings. All compared sites must be in the current calculation area.
- Setup scans symmetric inverted Vs on level ground. Mast heights advance from the minimum in 0.5 m steps. Apex angles run from the minimum to 179° and axes from 0° to 179°, both in 1° steps. For a flat dipole use the axis-only tool.
- With height H, arm L and apex A, each straight extension needs H / cos(A/2) − L and the full span is 2H tan(A/2). Reserve rope for knots. Applying the result fixes the physical arm and rope lengths. Clear the arm to resume automatic sizing. The gain model assumes resonance on each band.
- 3D view uses the main band. Set a fixed wire bearing for an installed dipole. A blank bearing assumes broadside in each direction. The upper surface shows model gain in dBi. Its size does not indicate reach. Vertical exaggeration only affects the terrain display.
- Load terrain online before saving an offline HTML file. It includes merged elevations, site coordinates, analysis settings and a space weather snapshot. Open the file in a browser and test in airplane mode before travel. Only the saved area is available. Backgrounds use hillshade. No street or aerial tiles are downloaded for offline use.

A free, open-source tool for amateur radio operators in Korea. Tap anywhere in Korea to see how the local terrain helps or hurts each DX direction, and to add that terrain effect to a VOACAP-style propagation wheel.

- Targets: EU, EU long path, NA, NA long path, Caribbean, JA, VK/ZL, SA, AF, plus averages of five DX regions (EU, NA, VK/ZL, SA, AF), of EU·NA·Caribbean, and of all directions
- Nine heatmaps
  - **Multi-band low-angle gain** combines the selected bands using a weighted mean in dBi.
  - **Low-angle absolute gain (dBi)** by default averages the 3°, 4° and 5° dBi values at each target’s center bearing. Combined targets average their regions equally. The 360° option samples every 10°. Blue is negative, white is zero and red is positive. Automatic limits use each sign’s 99th percentile magnitude rounded up (minimum 2). Disable auto for fixed ±12 dBi. The table still averages each sector and its configured angle range.
  - terrain gain versus flat ground
  - vertical versus horizontal (blue = vertical better, red = horizontal better). Uses the same fixed ±8 dB range as direction A/B
  - horizon angle: how high the terrain blocks the target sector
  - direction coverage: how many of the shown directions beat flat ground
  - two directions A vs B: which of two targets the terrain favours
  - best dipole height: lowest of 5/10/15/20 m that comes within 1 dB of the best height
  - seawater effect on a vertical: gain over the same site with the sea replaced by land
- Up to five recommended sites are numbered on the map after refining promising areas on the 30 m grid
- Antennas: ground-mounted 1/4λ vertical, elevated 1/4λ ground plane, inverted-L (vertical and horizontal lengths set by you), dipole, 2–5 element Yagi or a custom gain
- Horizontal and inverted-V dipoles accept a true-north wire axis. 0° is north–south and 90° is east–west. Leave the axis blank to evaluate either dipole broadside toward each target. Set apex height and the included angle (90–180°) for an inverted-V. At 180° it is equivalent to a horizontal dipole on the same axis.
- At the selected point: skyline, takeoff profile (500 m / 2 / 10 / 20 km) with elevation labels and the distance to the horizon obstacle, elevation pattern, absolute and relative gain table (dBi and Δ), center-bearing and maximum horizon angles at the selected antenna height, and direction wedges on the map scaled by absolute gain (dBi) or by the change versus flat ground (dB). Tap a row of the gain table to switch the target direction. Hover over a map direction wedge (tap on touchscreens) to preview its elevation pattern.
- Pin a point as A and compare every direction with the point you select next
- Save the map, the selected point and the gain table as one PNG image
- Propagation wheels for every target, with sunrise and sunset ticks for your site and the far end (grey line), 24 hours × 160 m to 6 m, using SFI, K and A (live from NOAA SWPC when reachable), with power and mode set in the wheel section
- Jump by coordinates or Maidenhead grid (e.g. `PM37mm`), or pick a peak, island or landmark from the list
- Settings: which directions to show, Yagi or extra TX gain, far-end antenna gain, ground type, manual takeoff angles or a looser angle range that includes one more hop, sea-level threshold for tidal flats, coastline overlay, analysis area size (10/18/30 km), bands shown
- Viewed tiles can be kept in the browser for use where the connection is poor (terrain from the stored copy first; map tiles from the server first)
- Optional official base maps from VWorld (Korean Ministry of Land) with your own free API key
- The page address keeps the selected point, band, target, antenna type, dimensions, and wire geometry
- Korean (default), English and Japanese interface; works on phones

**The code is completely free.** It is released under the MIT License: use, copy, modify, share and sell it for any purpose. **No map or terrain data is built into the file.** Map tiles and elevation tiles are loaded live from their servers each time, and their providers' credits are shown on the map.

## How to use

Host the HTML file on any static website and open it in a current browser. With GitHub Pages: create a public repository, add the file renamed to `index.html` plus this README and LICENSE, then turn on Pages under Settings → Pages (branch `main`, folder `/`).

Opening the file straight from your disk may leave the map blank, because the OpenStreetMap tile server asks that requests carry a page address (Referer). Terrain analysis still works in that case.

The analysis area is 18 × 18 km (dashed square) inside a 58 × 58 km terrain box. Tap outside the square, choose a place from the list or enter a coordinate, and the area moves there.

## Licence and data

| Part | Owner | Terms |
|---|---|---|
| Program code | DS1TUW and contributors | MIT License |
| Map tiles (loaded live, not included) | © OpenStreetMap contributors | ODbL; OSM Tile Usage Policy |
| Elevation tiles (loaded live, not included) | AWS Terrain Tiles (Mapzen/Tilezen): SRTM courtesy of NASA/USGS, GMTED2010 (USGS), ETOPO1 (NOAA) and other sources | Attribution required: https://github.com/tilezen/joerd/blob/master/docs/attribution.md |
| Optional VWorld base maps (loaded live with your own key) | Ministry of Land, Infrastructure and Transport (VWorld) | VWorld Open API terms; register your hosting address with the key |
| Space-weather values (fetched live) | NOAA SWPC | US Government data |

Please keep the map credits visible. The OpenStreetMap tile server is a free, donation-funded service. This app loads only the tiles in view and has no offline download of OpenStreetMap tiles; please keep it that way, and switch to another tile provider if your use grows heavy.

Point coordinates in the list are approximate and are snapped to the nearby terrain maximum (peaks) or nearest land (islands). "VOACAP" describes the style of the chart only; this project contains no VOACAP code.

## Model limits

- Terrain: the direct field and one valid specular reflection are summed with ground or seawater Fresnel coefficients. A far-field single-edge loss approximation based on ITU-R P.526 attenuates the direct field around obstructions. The model omits diffraction phase, additional reflections and lateral terrain. Profiles reach 20 km; the DEM can include buildings and trees. Use it to screen sites, and compare with a more complete terrain model for critical paths.
- Missing terrain is shown in gray. Affected profiles are excluded from scoring.
- Dipoles are modelled as resonant half-wave, center-fed thin wires with sinusoidal current. Terrain is evaluated at the feed-point height using separate horizontal and vertical reflected fields. Near-ground coupling and matching losses are outside this approximation.
- Propagation: a simplified model inspired by VOACAP. Sporadic-E and atmospheric noise are not modelled. For dates other than today, the wheel shows its best bands for the selected date. NOAA inputs remain as set in the space-weather panel.
- AWS Terrain Tiles often record tidal flats and shallow water just above 0 m, so they look like land. Raise the sea-level threshold (1–3 m on the west and south coasts) and check with the coastline overlay. The heatmap is computed every 60–150 m and interpolated for display.
- Inverted-L: radiation is split between a vertical and a horizontal part in proportion to the squared standing-wave current on each part. This is a rough estimate, not a NEC model. The elevated ground plane is modelled with a fixed 0.5 dB radial loss.
- Takeoff-angle bands use the lowest-order F2 mode (fewest hops, each at most 4,000 km) across F2 heights of 250–350 km, with 1° below and 2° above. The loose option extends the top of the band to the angle of a mode with one more hop. The Settings override applies to the selected band and target. Geometry is used for terrain scoring. The charts mark hop angles chosen by the propagation model for hourly slots at REL ≥ 50%, using the selected band and date.
- SA is close to the antipode of Korea, so its bearing sector is very wide.

## 한국어 요약

한국어 전체 설명은 [README.ko.md](README.ko.md)를 보세요.


한국 어디서든 지형이 DX 방향별로 얼마나 유리한지 보여 주는 무료 오픈소스 도구입니다. **코드는 MIT 라이선스로 누구나 자유롭게 쓰고, 고치고, 배포할 수 있습니다.** 지도(OpenStreetMap)와 지형(AWS Terrain Tiles) 데이터는 파일에 들어 있지 않고 열 때마다 각 서버에서 불러옵니다. 지도에 표시되는 출처 표기는 지우지 말아 주세요. GitHub Pages 같은 웹사이트에 올려서 쓰는 것을 권장합니다.

## Field planning

- Select either low-angle heatmap. Use presets or enter a range within 0–85°. Both endpoints are included, with up to 11 equally spaced samples. Multi-band defaults to equal weights on 20/17/15/12/10 m. Zero skips a band. This is a planning score averaged in dBi. The table and layout use the main band.
- Choose a dipole or inverted V and select land. Search wire bearings 0–179° in 1° steps for the highest mean gain. Apply the result to recalculate the map. The bearing runs along the wire. For directional comparisons enter a fixed axis.
- Blank arm length uses 75 / MHz metres. Length overrides only affect geometry. The footprint assumes level terrain and both ropes fully extended. Provide supports where the wire changes direction. For a straight continuation of an inverted V use the inline rope length per side, allowing extra for knots. Positions refer to the centre of the selected terrain cell. Verify all distances on site. Use ⤢ to exit.
- Once terrain has loaded, open map display settings to import an Esri ASCII Grid (.asc) with WGS84 longitude/latitude in degrees, square cells and heights in metres. Reproject other inputs first. Maximum 50 MB and 6 million values. Cell centres sample the source on a 30 m grid. NoData and uncovered cells retain the base elevation. The heatmap may use wider spacing. An import replaces the previous overlay, stays in this tab and can be cleared.
