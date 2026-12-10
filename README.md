# Skies of Arcadia Discoveries Map

An interactive, strictly top-down companion map for hunting all **81 overworld Discoveries** in *Skies of Arcadia* (Dreamcast) and *Skies of Arcadia Legends* (GameCube) — built directly from the original game's 3D overworld models, waypoint scripts, journal artwork, and payout tables.

**Live Map:** https://shoopkid.github.io/skies-of-arcadia-discoveries-map/

---

## What It Is

The **Skies of Arcadia Discoveries Map** pairs a clean 30/70 guide sidebar and interactive map viewport (similar to *rdr2map* / *MapGenie*) with a strictly top-down orthographic render of the actual *Skies of Arcadia* overworld geometry — aligned 1:1 with the original in-game cartographic map's 14×12 tile grid.

Designed to work just as smoothly on a **phone or tablet** beside your TV as on a desktop monitor, it gives you instant pan, pinch-to-zoom, and tap-to-inspect access to every static and wandering discovery across Arcadia.

---

## How It Helps Players

- **Pinpoint Exact Locations Without Obscuring the World**: Every discovery uses a bottom-anchored teardrop pin whose tip sits directly on the exact in-game coordinate, keeping the underlying 3D island or discovery model clearly visible underneath.
- **Know What's Hidden Before You Hunt**: Discoveries that are invisible in-game until revealed with your compass are clearly labeled **`Hidden Until Discovered`** so you don't waste time scanning the horizon for something you can't see yet.
- **Track Exact Wandering Discovery Routes**: Click any of the 16 roaming discoveries (or toggle **Wandering Paths**) to see its exact in-game patrol loop and travel direction, complete with a zoom-scaled directional arrow and a **Fit Path** button.
- **Filter What You Need Right Now**: Filter by **Type** (`Static` / `Wandering`), **Sky Altitude** (`Upper` / `Mid` / `Lower`), **Visibility** (`Visible` / `Hidden`), **Game Version** (`DC/GC` / `Legends`), and **Findable By** (`Domingo` / `Others`), or search by name, Journal `#number`, or description — with a collapsible **Filters & Map Options** drawer on mobile and a one-tap **Reset Filters** button.
- **Rival Finder & Spoiler-Safe Deadlines**: Clearly separates the **33** discoveries **`Findable by Domingo`** from the **26** **`Findable by Others`**, while hiding the Late Report fee on the **22** exclusive discoveries that always pay out in full. Time-sensitive cards show a **spoiler-free First-Find Deadline** (*Very Early Game* → *Endgame*) with an optional collapsed **Show exact story deadline (Spoiler)** toggle.
- **Authentic Journal Cards & Exact Payouts**: Click any pin to view its original torn-parchment Discovery Journal artwork, complete in-game lore description (all **81 / 81**, including *Gold Hamachou* and *Ice Lens*), and exact **First Finder** (2×) and **Late Report** (1×) gold payouts.
- **Checklist Progress Tracker, Domingo 30-Milestone & Cross-Device Backup**: Mark discoveries as **Found** (switching pins from WCAG AA red to green with a live `Found: X / 81` progress bar and a **30-discovery milestone tick** tracking when you can recruit Domingo at Gordo's Bistro), toggle **Hide Found** to clear completed pins off the map, step sequentially with **`← Prev` / `Next →`**, swipe down to close cards on mobile, and use **Backup** to copy/paste a short `SOA1-...` code to sync your checklist between PC and mobile.
- **Endgame World State & Orientation**: Toggle **Raise Soltis** to clear the Sky Rifts, raise Soltis, show ruined Valua & Grand Fortress, and build Crescent Isle (Yafutoma style), or toggle **Show Towns & Dungeons** for authentic in-game parchment location banners to orient yourself quickly.
- **Shareable Deep Links**: Use **Copy Link** on any discovery to share a direct `?pin=...` URL.

---

## How It Was Made

Rather than tracing screenshots or estimating pin placements by hand, every piece of data in this tool was extracted directly from the *Skies of Arcadia Legends* (GameCube) ISO:

1. **Overworld Model Extraction (`.mld` → `.glb`)**:
   - The overworld is divided into a 6×7 grid of `.mld` terrain tiles (`fiel00a`–`fiel56a`) plus story-state variant tiles (`fiel32f`, `fiel43e`, `fiel44d`, `fiel53b`, `fiel54c`, `fiel55c`).
   - Custom Python tooling decoded the Big-Endian Sega Ninja Chunk (`NJCM`) meshes, texture lists (`NJTL`), and GameCube `GVRT` textures (`CMPR`/DXT1 and paletted formats) into glTF Binary (`.glb`) files with WebP textures (`EXT_texture_webp`), keeping the entire 3D world around ~22 MB.
2. **Revealing Hidden Discoveries (`NJD_EVAL_HIDE`)**:
   - Static discoveries (`fldHakken`) are stored with the `NJD_EVAL_HIDE` flag so they remain invisible until discovered in-game. Exporting them into a dedicated `discoveries_static.glb` layer reveals their exact 3D models and coordinates on the map.
3. **Reading Wandering Discovery Patrol Scripts (`a099aa.mld`)**:
   - The 16 moving discoveries (`fldManshipD`) and their exact 3D waypoint tables live in `a099aa.mld`. Parsing each object's parameter block reconstructed the exact closed loops, ping-pong paths, and travel directions.
4. **Extracting Exact Gold Payouts, Rival Flags & Story Deadlines (`main.dol`)**:
   - Both the **First Finder** (2×) and **Late Report** (1×) gold values for all 80 sellable discoveries (including all 23 *Legends* exclusives), along with the per-discovery **Domingo** vs **Other Sailors** claim thresholds and 20-phase story progression table, were extracted and verified directly from the 40-byte discovery table and Sailors' Guild logic inside `main.dol`.
5. **Original Discovery Journal Artwork**:
   - All 81 overworld discovery illustrations (`hakken00`–`hakken88`) were converted from the original 1× textures into RGBA WebP images, preserving their torn-parchment alpha edges.
6. **Cartographic Top-Down Rendering**:
   - Rendered in Three.js using a strictly top-down `OrthographicCamera` (North = `+Z` Up) over an infinitely scalable procedural GLSL cloudy grey-blue sky shader (`#5a718b` / `#505964`) with an exact 1,200-unit 14×12 grid matching the original in-game world map artwork.
   - Sky Rifts (`fldStorm1`) were extracted into their own layer and rebuilt as uniform, subtly translucent rounded tubes with curved semicircle end caps (including projecting the dead-vertical South Ocean Sky Rift so it reads cleanly from top-down), while hiding overhead cloud blankets (`tf999921`, `tv800700`, `tv800800`) that would otherwise obscure Valua and Soltis.

---

## Controls

- **Pan**: Click-drag (desktop) or one-finger drag (touch)
- **Zoom**: Scroll wheel, double-click, `+` / `−` buttons, or two-finger pinch-to-zoom (touch)
- **Shortcuts**: `/` Search · `←` / `→` Previous / Next discovery · `R` Reset full world view · `Esc` Close card

---

## Running Locally

```bash
python server.py
```

Then open **http://localhost:8770** in your browser.
