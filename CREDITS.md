# Slope: who made what, and under which licence

Every picture in the game is drawn while you play; there are no voices in it. What comes from others stands here.

## The country and the places

| What | Source | Licence, what we owe |
|---|---|---|
| Relief (1 m laser survey, 4 m in the game) | Numeryczny Model Terenu, Head Office of Geodesy and Cartography (GUGiK), Poland; taken from the open tiles of Mapterhorn (mapterhorn.com, sources pl1 and pl5), 30 December 2026 | Open Government Data, Art. 40a Geodetic and Cartographic Law: free for any use. We name: "Relief: GUGiK / PZGiK" |
| Roads, houses, water, woods, names | OpenStreetMap through the Overpass API, 30 December 2026 | ODbL 1.0. In the game must stand: "© OpenStreetMap contributors". Our map files made from it (roads, houses, water, cover) are given on under ODbL |
| Which field is ploughed, stubble, meadow, maize; spruce or birch | Copernicus Sentinel-2 L2A, 22 July, 20 September, 4 November 2024 (AWS open data, Element 84) | free; "Contains modified Copernicus Sentinel data 2024" |
| Places built while playing: how many woods are needles and how many leaves, `assets/place/woods.gz` (shares in squares of a twentieth of a degree, counted by us; gaps filled from the neighbour) | Copernicus Global Land Service: Land Cover 100 m, collection 3, epoch 2019, Globe, forest type layer, Buchhorn, M. et al., 2020, doi.org/10.5281/zenodo.3939050 | CC BY 4.0: name it and say that it was changed. Stands in the credits of every built place ("Kinds of wood") |
| Surfaces: grass, soil, straw, forest floor, mud, gravel, asphalt, leaves (`assets/ground/skin.webp`, `skinh.webp`) | Poly Haven: leafy_grass, farm_soil, withered_grass, forrest_ground_01, brown_mud_03, grass_path_3, asphalt_04, dry_decay_leaves | CC0 |
| Places built while playing: heights of houses where the plan is silent, and houses missing in the plan | Overture Maps Foundation, buildings, newest monthly release (tested with 2026-12-16.0), overturemaps.org; in it OpenStreetMap, Microsoft Global ML Building Footprints, Google Open Buildings, Esri Community Maps, Qian Shi et al. (doi.org/10.5281/zenodo.8174931), BTN 2024 ign.es, USGS 3D Elevation Program, City of Vancouver | ODbL for the whole theme (docs.overturemaps.org/attribution, read 31 December 2026); the parts of Google, Esri, Qian Shi and ign.es CC BY 4.0, Vancouver under its Open Government Licence. All named in the credits of every built place that uses it |

## Houses

| What | Source | Licence |
|---|---|---|
| Outlines, kinds and heights of 1757 houses; bus stops, masts, 400 kV line, solar fields, fuel station, shops, school, church (slope/assets/village/szypliszki.json) | OpenStreetMap contributors, by Overpass | ODbL 1.0: name "OpenStreetMap contributors" in the game |
| Ten surfaces in skin.webp and relief.webp: plastered_wall, grey_plaster_02, red_brick_03, stone_wall_04, brown_planks_03, distressed_painted_planks, asbestos_sheet_02, clay_roof_tiles_03, rusty_metal_sheet, concrete_wall_008 (reworked in bake.py) | Poly Haven, polyhaven.com | CC0 |
| The other eight surfaces, all windows, doors, curtains, plants and signs (front.webp) | drawn by bake.py and front.py | own |
| Lettering on the signs | Archivo, from slope/src/table/fonts | OFL 1.1 |
Photographs in work/slope/village/ref were only looked at.
- `assets/village/spray.webp` (the sprays of the thuja bushes): own drawing, made by a program of ours (`work/slope/village/py/spray.py`); no photograph in it.
- assets/village/signs.webp (words over the shops): our own plain words, set in Archivo, PT Serif Italic and Courier Prime, all SIL Open Font License 1.1 (sources: src/table/CREDITS.md), made by work/slope/village/signs/bake.mjs, 31 December 2026
- assets/village/rubble.webp (the ground of a fallen house): our own, 20,000 broken pieces dropped by a die, drawn from above and dusted, made by work/slope/village/city/rubble.mjs; no photograph, no foreign source.

## Soldiers


| What | From | Licence | Used for |
|---|---|---|---|
| Base body, skeleton, skin weights and shape targets of MakeHuman (makehumancommunity/makehuman, folder data) | The MakeHuman team | CC0 1.0 (LICENSE.ASSETS.md) | The body under the clothes, the face and the hands. Closed to a grip, gathered onto 28 bones, eyes narrowed. In `assets/soldiers/pl.sol`, `ru.sol` |
| Recordings of human movement, takes 16_35, 90_18, 127_06, 136_01, 136_09, 139_02, 139_28 | Carnegie Mellon University Graphics Lab, mocap.cs.cmu.edu, made with funding from NSF EIA-0196217; BVH conversion by Bruce Hahne, copy from github.com/una-dinosauria/cmu-mocap | Free for any use, also in products that are sold; the recordings themselves may not be sold on as data | Walking, walking bent, running and running bent, the jog with kit (16_35, its steps made shorter and lower) (legs, hips, back), the fall on the back (90_18). Arms, rifle and head by hand, all other movements too. In `assets/soldiers/moves.mov` |
| meshoptimizer (simplifier) | Arseny Kapoulkine | MIT | Tool in the workshop only, not part of the game |

Everything else is our own work, drawn by rule in `work/slope/soldiers/build`: clothes, gear, weapons, both camouflage prints, all movements on the ground.
Photographs of uniforms and weapons were only looked at. None of them, and nothing cut out of them, is in the game.

Mortars (LMP-2017, 2B14) and their crews: models and movements made by hand for this game. Photographs were only looked at for shape, proportions and how the men stand; nothing of them is in the game: polska-zbrojna.pl, dziennikzbrojny.pl, zbiam.pl, defence24.pl, milmag.pl (LMP-2017); vimpel-v.com, militarnyi.com, weaponsystems.net, www1.ru (2B14).
- assets/soldiers/mtp.png and ocp.png (British multi terrain, American print): drawn by rule by the team (work/slope/soldiers/build/camo4.mjs), no photograph and no foreign file in them. plc.sol, ruc.sol (commanders) and the movements peer, peer2, rope, ropeoff, hop, drive, mgsit, ring, sit, ride, dgun: made by hand by the team.

## Flying helmets and rifles, 31 December 2026 (looked at, nothing copied)
- Shapes built by hand in `build/flyers.mjs`, `build/guns.mjs`; no part of any photograph is in the game.
- HGU-56/P: five product photographs; ZSh-7V: five photographs of one helmet. Files and pages in `work/slope/arsenal/truth/helmets/`, authors in its source.json.
- M4A1, M249, L85A3: side views in `work/slope/arsenal/truth/guns_side/`, authors in its source.json.
- Assumptions: that Polish AW149 crews wear the HGU-56/P (no source found); the whole Apache helmet except the place of the monocle before the right eye (no photograph we may use).
- Crews leaving burning vehicles (climbc, hopc, landc, sternc, slidec, catchc and the bare-handed copies runbc, jogbc, divec, pronec): made by hand for this game in work/slope/soldiers/build/bail.mjs; the legs of the run are those of the run above (Carnegie Mellon University). Soot is drawn by rule, no picture.

## Shoulder launchers, spade and the Sokol-3 team, 1 January 2027 (looked at, nothing copied)
- K-Crusher and Yolka (hand-held interceptor launchers): shapes by hand in `build/ram.mjs`, sizes estimated. Looked at: reports with pictures at defence24.pl (K-Crusher) and aif.ru (Yolka).
- The spade in the trench (`shovel.sol`): own make, no model.
- The radio and the transport case of the Sokol-3 team (`rad.sol`, `dcase.sol`): own make in `build/radio.mjs`, no type meant, the case's size estimated. How the man kneels at the rail: after one photograph that Arsenal looked at (`work/slope/arsenal/truth/ru_sokol3/`, its source there); no part of it, no lettering and no sign of it is in the game.
- All movements with them: made by hand for this game (`build/ram.mjs`, `build/rail.mjs`, the trench set).

## Smoke and fire

- Smoke, flame and burst sheets (assets/fire): made by our own simulation, work/slope/fire/bake/bake.mjs. No outside material.
- Public domain stills of exercises (DVIDS, U.S. Department of Defense) were only looked at for truth; none is in the game.

## Lettering

- Archivo (variable), Omnibus-Type, SIL Open Font License 1.1, from Google Fonts, 30 December 2026
- Courier Prime, Alan Dague-Greene for Quote-Unquote Apps, SIL Open Font License 1.1, from Google Fonts, 30 December 2026
- PT Serif Italic, ParaType, SIL Open Font License 1.1, from Google Fonts, 30 December 2026
- The grease pencil hand (pencil.js), the symbols (symbols.js) and the outlines (outline.js) are drawn by ourselves in code. The symbols follow the public standard APP-6.

## Units and their numbers

Only facts were taken (sizes, masses, ranges, organisation), no text and no picture. The pages stand in `src` of every unit, weapon and battlegroup file; mostly Wikipedia (text CC BY-SA 4.0), Defence24, Janes, Glavcom, Izvestia, Interfax, manufacturers' pages. Consulted 30 December 2026; not every page was opened in full, `read` at each source says how it was read.
Photographs named in LOOK.md (mostly Wikimedia Commons, various free licences) were looked at only and are not part of the game.

## Sounds


Real recordings only, no voices. The gas turbine of the Abrams is a stand-in, a real turbine engine room and a slowed jet: no free recording of that tank without music or voices was found yet. No free recording of an AW149 or a Mi-8 is in here yet: for the AW149 stands a British police helicopter that hovers close overhead, played seven per cent slower so that its blades beat as fast as those of the AW149; for the Mi-8 stand American and Mexican military helicopters, brought to its slower beat in the same way; far off both are a police helicopter over Barcelona. The turbines close by are the same engine room. What the rotor blows about is real wind in reed, bushes and leaves; the wheels on the ground are bullets that strike the earth and knocks on metal, both dulled and played slower. No free recording of a glide bomb coming in was found: for it stand real heavy shells that pass overhead and the torn air of a passing jet, both played slower, with their loudness and pitch led by the way of the bomb. No free recording of a salvo of 122 mm rockets was found yet: each one leaves with the motor of a V2 or a Titan on its stand, played faster, and the blow of a bazooka or a small rocket. The dying engine of a falling helicopter is the same engine room; its strike is heavy crashes of cars, played slower. The crack of a tank round is heavy machine gun bullets passing a microphone, played slower, with a sharp explosion on top; the rush of a howitzer shell is real shells coming in, played slower; the whirr of a glancing arrow is rifle ricochets, played slower. No free recording of the Russian 125 mm gun was found: other real cannons of the USC library stand for it (gun_125). The 30 mm guns are an American 25 mm M242 played seven per cent slower. The 60 mm mortar is a real M224, the 120 mm a real 120 mm mortar of the US Marines; the 82 mm is the USC library's mortar, whose calibre is not stated. The falling whistle belongs to heavier shells. No free recording of a base plate, a bipod or a round sliding down a tube was found: struck steel, a tool case, a spade, sliding metal and the loading strokes of the 120 mm stand for them. The FPV drone is a small shrill hobby quadcopter, not a combat drone. The 155 mm gun is recorded from a film with a K9 and an Archer; the 152 mm is the USC library's eight inch gun. The engine of the K2 and K9 is that of a Leopard 2A4 (same maker); the Russian tank engine is an unnamed tank from US government film. All were cut, freed of rumble, laid over one another, levelled, filtered as air filters over distance, and encoded as AAC.

- "12th CAB's AH-64D Apache Longbow at the Żagań Training Area (21-06-2018).webm" by Charles Rosemond, Public domain. https://commons.wikimedia.org/wiki/File:12th_CAB%27s_AH-64D_Apache_Longbow_at_the_%C5%BBaga%C5%84_Training_Area_%2821-06-2018%29.webm. Used for: heli_a.
- "BROLL STINGER - ARCHER (UK) and K9 Moukari (Finnish) firing rounds.webm" by Senior Airman Joshua Fontenot, Public domain. https://commons.wikimedia.org/wiki/File:BROLL_STINGER_-_ARCHER_%28UK%29_and_K9_Moukari_%28Finnish%29_firing_rounds.webm. Used for: how_155_far, how_155_mid, how_155_near.
- "Samsung Galaxy Smartphone, CU, Drone, Flying" by Nicholas A. Judy, The Designer's Choice UCS Collection, CC0 1.0. https://archive.org/details/Designers-Choice-Collection-Aircraft. Used for: drone_fpv.
- "Dump Truck" by jberkuta14 (Freesound), CC0 1.0. https://freesound.org/s/134897/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: truck_idle.
- "Opening a small metal box with keys" by lawnjelly (Freesound), CC BY 3.0. https://freesound.org/s/156892/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: mortar_set.
- "Construction site with a tractor" by antique98 (Freesound), CC0 1.0. https://freesound.org/s/160679/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: truck.
- "Howitzer Artillery Gun Shot Sound Effect 02" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/161342/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: how_152_near.
- "WAR-TANK, LEOPARD-ACCELERATION, TURBO-Leopard 2A4 engine acceleration, close by-0002.wav" by JoniHeinonen (Freesound), CC BY 3.0. https://freesound.org/s/161886/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: tank_a.
- "Mk 46 30mm gun - single shot" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/162258/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: gun_120_near.
- "Explosion of mine-clearing line charge (MCLC)" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/162261/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: boom_big_near, boom_near.
- "Firing 25mm from LAVS during training" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/162262/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: auto_30_far, auto_30_mid.
- "Heavy Mortar Artillery System and "FIRE!" voice commands" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/162263/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: tube_120_far, tube_120_mid, tube_120_near, tube_load.
- "Explosive" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/162265/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: boom_small_near.
- "Various Helicopter Loops" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/162367/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: heli_d.
- "M16 Single Shot 2.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/162397/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: rifle_near.
- "F-35C Liftoff and Fly-by" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/162408/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: jet_a.
- "helicopter1.wav" by dwareing (Freesound), CC0 1.0. https://freesound.org/s/181071/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: heli_c.
- "Sniper Rifle Shot [FpR3Ni1LSBg].flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/182051/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: rifle_near.
- "Wood Crack 1" by corkscr3w (Freesound), CC0 1.0. https://freesound.org/s/183453/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: after_wood.
- "Distant Tank Shots.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/184275/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: auto_30_far, auto_30_mid, auto_30_near, gun_120_far, gun_120_mid, gun_120_near, hmg_127_end, hmg_127_mid.
- "Driving Tank Engine.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/187676/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: tank_b.
- "Helicopter Loop.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/187678/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: heli_b.
- "Jet Plane Flyby.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/189446/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: glide, jet_b, jet_rear.
- "Flat Button Clicks" by Phil25 (Freesound), CC0 1.0. https://freesound.org/s/202909/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: radio.
- "Grasshopper05.WAV" by ThePriest909 (Freesound), CC0 1.0. https://freesound.org/s/209331/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: air_low.
- "50 Cal MG" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/239138/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: hmg_127_end, hmg_127_far, hmg_127_mid, hmg_127_near.
- "low winds.wav" by sherandu (Freesound), CC0 1.0. https://freesound.org/s/244296/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: air_high, air_low.
- "Räjähdys, käsikranaatti / Explosion, hand grenade, an echoing explosion, exterior" by YleArkisto (Freesound), CC BY 3.0. https://freesound.org/s/256300/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: boom_big_near.
- "Tree stump breaks and falls.wav" by speedygonzo (Freesound), CC BY 3.0. https://freesound.org/s/257650/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: after_wood.
- "Tree Branch breaking_1.wav" by speedygonzo (Freesound), CC BY 3.0. https://freesound.org/s/257652/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: after_wood.
- "wind gust garden 150402_0572.wav" by klankbeeld (Freesound), CC BY 3.0. https://freesound.org/s/268928/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: wash.
- "F16 takeoff 2.WAV" by Sandermotions (Freesound), CC0 1.0. https://freesound.org/s/276291/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: jet_b, jet_rear.
- "reed-grass in wind 02.wav" by klankbeeld (Freesound), CC BY 3.0. https://freesound.org/s/323629/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: wash.
- "Wind blowing through leaves" by chrillz3r (Freesound), CC0 1.0. https://freesound.org/s/336652/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: wash.
- "tit_warning_call_2007_04_25.wav" by reinsamba (Freesound), CC BY 3.0. https://freesound.org/s/34196/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: bird_tit.
- "Helicopter 1.WAV" by ElementRS2 (Freesound), CC BY 3.0. https://freesound.org/s/343685/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: heli_b, heli_d.
- "helicopter.L.wav" by nhaudio (Freesound), CC BY 3.0. https://freesound.org/s/346372/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: heli_far.
- "Howth Wind" by elliotrambach (Freesound), CC0 1.0. https://freesound.org/s/351503/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: air_low.
- "jet overhead.WAV" by rachaelbuchanan (Freesound), CC0 1.0. https://freesound.org/s/352134/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: jet_rear.
- "pile of boughs and branches breaks, close up, H6.wav" by Bini_trns (Freesound), CC0 1.0. https://freesound.org/s/354099/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: after_wood.
- "destruction of tree branch.wav" by 13GPanska_Langerova_Lucie (Freesound), CC0 1.0. https://freesound.org/s/378292/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: after_wood.
- "wind in bushes edited.wav" by mricken1 (Freesound), CC0 1.0. https://freesound.org/s/380941/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: air_high, air_low, wash.
- "yellow grass.wav" by hmoosher (Freesound), CC0 1.0. https://freesound.org/s/381194/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: air_high, air_low.
- "Leg vise - Clang" by ldezem (Freesound), CC0 1.0. https://freesound.org/s/386196/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: mortar_set.
- "Tool-case - Close" by ldezem (Freesound), CC0 1.0. https://freesound.org/s/386402/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: mortar_set.
- "Tool-case - Big Tool-case close" by ldezem (Freesound), CC0 1.0. https://freesound.org/s/386404/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: mortar_set.
- "Distent gunshot" by CosmicEmbers (Freesound), CC BY 3.0. https://freesound.org/s/387477/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: rifle_mid.
- "Fire -massive no cracking.wav" by Aegersum (Freesound), CC0 1.0. https://freesound.org/s/387924/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: blaze, fire, strip_near.
- "Bump against metal plate 02 170704_1197.wav" by klankbeeld (Freesound), CC BY 3.0. https://freesound.org/s/400832/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: mortar_set.
- "dump truck engine work loud close pull away.wav" by kyles (Freesound), CC0 1.0. https://freesound.org/s/406194/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: truck.
- "Firing Singleshot Rifle 1.wav" by DrinkingWindGames (Freesound), CC BY 3.0. https://freesound.org/s/410262/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: rifle_near.
- "Landing_Forest_1.wav" by KieranKeegan (Freesound), CC0 1.0. https://freesound.org/s/422751/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: boots, touch.
- "Cranes 2.wav" by straget (Freesound), CC0 1.0. https://freesound.org/s/424137/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: bird_crane.
- "Airplane/Tank Engine Sound" by 77Pacer (Freesound), CC0 1.0. https://freesound.org/s/425268/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: tank_b.
- "M224 Mortar Firing Close 03" by Nanashi (Freesound), CC BY 3.0. https://freesound.org/s/426161/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: tube_60_far, tube_60_mid, tube_60_near, tube_82_near.
- "M224 Mortar Firing Close 02" by Nanashi (Freesound), CC BY 3.0. https://freesound.org/s/426162/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: tube_60_far, tube_60_mid, tube_60_near, tube_82_near.
- "M224 Mortar Impact Medium Distance 02" by Nanashi (Freesound), CC BY 3.0. https://freesound.org/s/426163/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: boom_near, burst_60_mid.
- "M224 Mortar Impact Medium Distance 01" by Nanashi (Freesound), CC BY 3.0. https://freesound.org/s/426164/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: burst_60_mid.
- "M224 Mortar Impact  Distant 02" by Nanashi (Freesound), CC BY 3.0. https://freesound.org/s/426165/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: burst_60_far.
- "M224 Mortar Impact  Distant 03" by Nanashi (Freesound), CC BY 3.0. https://freesound.org/s/426167/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: burst_60_far.
- "AR15 pistol shot" by michorvath (Freesound), CC0 1.0. https://freesound.org/s/427598/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: rifle_near.
- "great_tit.wav" by isbeorn (Freesound), CC0 1.0. https://freesound.org/s/429156/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: bird_tit.
- "F35 Jet Low-Flyby.mp3" by johnnythesalesman (Freesound), CC BY 3.0. https://freesound.org/s/431473/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: jet_rear.
- "Boots gravel wind" by Vortichez (Freesound), CC0 1.0. https://freesound.org/s/432686/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: boots.
- "explosion_7.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67464/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: armour_heat, armour_near, blades, boom_near, boom_small_near, burst_30, crack_mid, crack_near, strike_hard, strike_near.
- "explosion_7_no_echo.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67465/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: armour_heat, blades, boom_small_near, burst_30.
- "howitzer_gun_shot_2_no_echo.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67507/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: how_152_near, how_155_near.
- "m1a1_abrams_canon_shot_1.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67519/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: gun_120_near.
- "m240h_machine_gun_burst_recorded_behind_glass_1.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67573/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: mg_762_end, mg_762_near.
- "m240h_machine_gun_burst_recorded_behind_glass_3.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67575/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: mg_762_near.
- "m240h_machine_gun_burst_recorded_behind_glass_5.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67577/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: mg_762_end, mg_762_near.
- "m242_chain_gun_quick_burst_1.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67578/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: gun_125_near.
- "m242_chain_gun_slow_burst_2.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67580/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: auto_30_mid, auto_30_near, gun_120_near, hmg_127_near.
- "m242_chain_gun_slow_burst_3.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67581/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: auto_30_mid, auto_30_near, gun_125_near.
- "machine_gun_burst_1_no_echo.flac" by qubodup (Freesound), CC0 1.0. https://freesound.org/s/67583/ by way of FSD50K, https://zenodo.org/records/4060432. Used for: mg_762_end, mg_762_near.
- "DRONE_001.wav, a small quadcopter outdoors" by Fredrik Svanstrom, Drone detection dataset, CC0 1.0. https://zenodo.org/records/5500576. Used for: drone_quad.
- "DRONE_017.wav, a small quadcopter outdoors" by Fredrik Svanstrom, Drone detection dataset, CC0 1.0. https://zenodo.org/records/5500576. Used for: drone_quad.
- "DRONE_018.wav, a small quadcopter outdoors" by Fredrik Svanstrom, Drone detection dataset, CC0 1.0. https://zenodo.org/records/5500576. Used for: drone_quad.
- "AERORadio_Gas powered model airplane flies until motor_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_AIRCRAFT. Used for: drone_petrol.
- "AERORckt_Small rocket launch_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_AIRCRAFT. Used for: launch_near, rocket_mid, rocket_near.
- "AERORckt_Titan missile launch; long_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_AIRCRAFT. Used for: rocket_far, rocket_mid, rocket_near.
- "AERORckt_V2 rocket fires_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_AIRCRAFT. Used for: rocket_far, rocket_mid, rocket_near.
- "BLLTImpt_Artillery bullets hitting nearby & overhead_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_BULLETS. Used for: blades, clods, strike_near, touch.
- "BLLTImpt_Bullets hitting water_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_BULLETS. Used for: plop.
- "BLLTImpt_Heavy ammunition bullets flying overhead_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_BULLETS. Used for: crack_mid, crack_near, whip_near.
- "BLLTRico_Rifle ricochets_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_BULLETS. Used for: bounce_near, whirr.
- "COMStatic_Shortwave radio with electrical noises &_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_COMMUNICATIONS. Used for: radio.
- "DESTRCrsh_Big heavy car crash_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_DESTRUCTION. Used for: car_flat, crash_near.
- "DIRTMisc_Digging with shovel; poking ground_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_DIRT_SAND. Used for: mortar_set.
- "DIRTMvmt_Falling rock & dirt debris_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_DIRT_SAND. Used for: after_earth, boom_big_near, boom_near, burst_30, clods, strike_near.
- "EXPLReal_Depth charge with water sounds_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: splash.
- "EXPLReal_Dull explosion_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: boom_mid, crash_near.
- "EXPLReal_Explosion with falling debris_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: boom_near.
- "EXPLReal_Grenade explodes_CHS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: armour_heat, boom_small_near.
- "EXPLReal_Hand grenade; 3 explosions_CHS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: boom_small_near, burst_30.
- "EXPLReal_Heavy explosions; 2 takes_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: boom_far.
- "EXPLReal_Heavy sharp explosion with reverb_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: crack_mid, crack_near.
- "EXPLReal_Incoming shells; explosions_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: fall, rush.
- "EXPLReal_Land explosion_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: boom_big_near, boom_near.
- "EXPLReal_Large explosion with debris_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: after_street, armour_near, boom_big_near, boom_near, house_in, strike_hard.
- "EXPLReal_Medium distant explosions; cluster_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: boom_mid.
- "EXPLReal_Napalm bomb burning after hitting tank; flames_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: fire.
- "EXPLReal_Napalm bomb explosion_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: flare, strip_near.
- "EXPLReal_Single heavy explosions 1_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: boom_far, boom_mid.
- "EXPLReal_Single heavy explosions 2_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: boom_far, boom_mid.
- "EXPLReal_Violent explosion and debris; 2 takes_CHS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_EXPLOSIONS. Used for: boom_big_near.
- "FIREBurn_Fire burning in cornfield_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_FIRE. Used for: blaze, fire.
- "FIREBurn_Fire burning with rumble; without crackle_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_FIRE. Used for: blaze.
- "FIREBurn_Heavy fire crackle_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_FIRE. Used for: blaze, strip_near.
- "GLASBrk_Small & medium glass breaking; many takes_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GLASS. Used for: pane.
- "GLASCrsh_Small glass breaks_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GLASS. Used for: car_flat, pane.
- "GUNArtl_Bazooka shooting_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: launch_far, launch_mid, launch_near, rocket_mid, rocket_near.
- "GUNArtl_Large shells flies overhead_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: glide.
- "GUNArtl_Mortar Fire; long reverb_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: tube_120_far, tube_120_mid, tube_120_near, tube_60_mid, tube_60_near, tube_82_mid.
- "GUNArtl_Mortar fire_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: tube_120_near, tube_82_far, tube_82_mid, tube_82_near.
- "GUNArtl_Shells overhead with explosions_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: fall, rush.
- "GUNAuto_Bren machine gun with canyon echo_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: mg_762_end.
- "GUNAuto_Machine gun fire; not close; dull_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: mg_762_far, mg_762_mid.
- "GUNAuto_distant sound of a Bren machine gun_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: mg_762_far.
- "GUNCano_8? gun; cannon_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: gun_125_far, gun_125_mid, gun_125_near, how_152_far, how_152_mid, how_152_near, how_155_mid, how_155_near.
- "GUNCano_Big cannon with reverb_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: gun_125_far, gun_125_mid, gun_125_near, how_152_near.
- "GUNCano_Cannon fire; shells fall nearby_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: gun_120_near, gun_125_near.
- "GUNCano_Cannon shot_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: gun_120_near, gun_125_mid, gun_125_near.
- "GUNCano_Distant cannon fire_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: auto_30_far, boom_far, boom_mid, burst_60_far, burst_60_mid, crash_mid, gun_120_far, gun_120_mid, gun_120_near, gun_125_far, gun_125_mid, gun_125_near, hmg_127_far, how_152_far, how_152_mid, how_152_near, how_155_far, how_155_mid, how_155_near, launch_far, launch_mid, rocket_far, rocket_mid, tube_120_far, tube_120_mid, tube_60_far, tube_60_mid, tube_60_near, tube_82_far, tube_82_mid, tube_82_near.
- "GUNRif_Distant rifle shot with long reverb_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: rifle_mid.
- "GUNRif_Mountain rifle with reverb_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: rifle_near.
- "GUNRif_Rifle shot at some distance_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_GUNS. Used for: rifle_mid.
- "METLCrsh_Heavy metal objets crashing on stone floor;_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_METAL. Used for: mortar_set.
- "METLCrsh_Large hard metal crash; optical_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_METAL. Used for: armour_heat, armour_near.
- "METLFric_Sliding metal scrapes_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_METAL. Used for: tube_load.
- "METLImpt_Car Crashes; four versions_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_METAL. Used for: crash_mid, crash_near.
- "METLImpt_Metal barrel being hit with wooden hammer;_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_METAL. Used for: armour_heat, armour_near.
- "METLImpt_Metal foley for car crash; much crunching_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_METAL. Used for: blades, crash_near, tear.
- "METLImpt_Metal hits against metal; foley_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_METAL. Used for: bounce_near, tear, tick_near, touch.
- "METLMisc-CAR CRUSHER_Car body crushed by machine; leaks and moans_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_METAL. Used for: car_flat.
- "MOTRTurb_Engine room; high whine from turbines_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_MOTORS. Used for: turb.
- "ROCKCrsh_Heavy stone falling onto stone_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_ROCKS. Used for: strike_hard.
- "VEHCar-CRASH_Heavy automobile crash_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_VEHICLES. Used for: crash_mid, crash_near.
- "VEHCar-CRASH_Heavy short car crash_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_VEHICLES. Used for: crash_mid, crash_near.
- "VEHCar-CRASH_Jeep pushed over incline; rolling crash_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_VEHICLES. Used for: crash_near.
- "VEHCnst_Bulldozer_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_VEHICLES. Used for: ifv.
- "VEHMil_Army tank starts drives_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_VEHICLES. Used for: tracks.
- "WOODCrsh_Falling wooden beam; big interior crash;_CS_USC" by USC School of Cinematic Arts / Sunset Editorial, SSE Library, CC0 1.0. https://archive.org/details/SSE_Library_WOOD. Used for: house_in.

## Program

Drawn with three.js, © three.js authors, MIT License. The code of the game is its makers' own.
