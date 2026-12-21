# Open work – fs-maps

Open items for this repo. Done = tick the line in the same commit that does the work.

- [ ] 21.12. Browser-capable programs decided early · Programs should also be viewable in the browser (WASM); decide early so that nothing must be restructured later (decision needed)
- [ ] 21.12. Calendar cut M5 comes first, before the map module · program 0.1.0 with places, list, map and detail is done first and does not wait for the module packages
- [ ] 21.12. Decide on the decoy code for the emergency button · A decoy code was called a very good idea, but no reference program proves it (decision needed)
- [ ] 21.12. Emergency button as a facet of fs-maps, also for adults · Press the button; after a countdown choose 112; trusted people without an account get an e-mail or phone call at once; the circle decides who sets up access, not the child
- [ ] 21.12. Find a place in maps and in the picker · Local places first, then enabled sources, results marked with their source
- [ ] 21.12. Floors and rooms from maps and places are one thing · Floors and flats are the same kind of data as maps and places and belong together in places
- [ ] 21.12. fs-maps README and DESIGN contradict; licence mismatch · README version 0.0.1 says no window, DESIGN 0.0.4 has a window; licence Apache-2.0 on GitHub, MIT OR Apache-2.0 in Cargo
- [ ] 21.12. Legacy map styles only as stock · The legacy map program's describe code is stock to read, not copied
- [ ] 21.12. Location as an area, not a pin · People and groups share where they are; depending on trust the location is an area (district, city, country), not a pin; no AI decides it; coarsening happens on the device; the person sets who sees what and when; proposal in PLAN-standort-teilen.md
- [ ] 21.12. Map check: border data and licences (no verdict) · Germany uses BKG VG250 (dl-de/by-2-0); worldwide OpenStreetMap under ODbL, which requires naming and keeps derived databases under ODbL; whether extracted polygons trigger share-alike is not verified and needs a legal check
- [ ] 21.12. Map components: map layer, map tour, routes and tracks, Shortbread style · Planned map content types.
- [ ] 21.12. Map program paused until people and groups · MP-0b and MP-1a only after people and groups
- [ ] 21.12. Map tag gates · the map tag needs a place-type gate (MP-1d) and the MP-6b and MP-6c cards before the tag
- [ ] 21.12. MapTour as own module · Open question whether the map tour becomes its own module (decision needed)
- [ ] 21.12. Move tile source code and tests from the maps repo into the new tile crates · byte-equal import first, then reshaping; tests rewritten onto the new interface
- [ ] 21.12. Name missing for "the other map that can do much more" · Candidates QGIS, Kepler.gl, Felt, Google Earth Pro
- [ ] 21.12. Old map layer type name clash · The old and new types are both named map layer; suggested the old name disappears with the program, so no migration is needed
- [ ] 21.12. Places and location as AS2 in a module · Places are AS2 data in the place module; location is its own module
- [ ] 21.12. Places, store and tile box stay in the program · Places, store, adapter and the tile box remain in fs-maps; the tile box should move to the tiles library
- [ ] 21.12. Point-in-area check: within checks only bounding boxes · Candidate crate geo 0.33.1; an architecture decision record is needed
- [ ] 21.12. Radius query for maps instead of rectangle only · Maps query is a rectangle only; add a radius query (GeoJSON standard, great-circle distance after rectangle pre-filter), part of the planned maps steps
- [ ] 21.12. Remaining maps rescue and size measurements · Classify the rest of the maps rescue work; measure sizes and server range reads
- [ ] 21.12. Replace the old maps program with a clean zero-code program · new fs-maps 0.1.0 has only manifest, forms, texts, icon name and sample data; old code moves to an archive branch and the legacy file gets replaced_by entries
- [ ] 21.12. Rescue branch with hardening fixes must be carried into the tile crates · branch origin/rescue/fs-maps-server (commit ca89ac3) fixes a guard first-read issue and adds hostile-zero tests; carried in T4 and T5, then the maps line is ticked
- [ ] 21.12. Route by hand: points snap to the streets of the loaded tiles; check feasibility · Automatic routing from A to B needs a street network (own resource and crate) and a later cut.
- [ ] 21.12. S-6: fs-maps does not build on Windows · Security-related finding of the program cuts (07.12).
- [ ] 21.12. Search index derived on the device from the loaded sheet (rebuildable, never the truth); check which names and addresses the tiles carry, and the effort per sheet; a richer index only if quality is not enough · Read-only check first.
- [ ] 21.12. Shareable tracks and routes · Tracks and nearly everything else can be shared, including rides (ride sharing)
- [ ] 21.12. Storage of positions in the database · Clarify how positions are stored (Turso was named) (decision needed)
- [ ] 21.12. Tiling split: a search index per sheet and a place index per country as own resources; region tree as AS2 places with ISO 3166-2 keys; no NUTS geometries (licence conflicting); overview by extract to zoom 7, sheet by extract to zoom 0 to 14; crates to use listed · Research result from 02.12.; design before any build.
- [ ] 21.12. Twelve map items unverified · map items SC-1 stay unverified and cannot be enabled
- [ ] 21.12. Watch the mln-rs map library (maplibre on wgpu) as a possible replacement for our own drawing · Watch only, no build.
- [ ] 22.12. Android and iOS: the desktop window of fs-maps-app must be a cargo feature `desktop-shell` (default on) that follows the feature of the same name in fs-kernel-components (fs-components-app, local branch c8/android-shell, rides in the daily components release); mobile builds use `--no-default-features` and the entry shell of the platform (`blinc_platform_android`, `blinc_platform_ios`); or a `not-for` row in the platform data if the crate is a desktop-only program. Root cause: Blinc `windowed` pulls winit/android-activity without a backend (REPORT-platform-check-2026-12-22.md, card A-1)
