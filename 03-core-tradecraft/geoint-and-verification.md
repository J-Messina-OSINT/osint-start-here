# GEOINT & Media Verification

Before trying to pinpoint *where* a photo or video was captured, verify *whether* it is authentic and whether it actually depicts the event claimed. Recycled old media ("cheapfakes") still outnumber sophisticated AI deepfakes in live crises.

---

## 1. Step One: Provenance & Reverse Image Search

1. **Extract Keyframes:** For videos, pull 3–5 clear, unblurred frames showing distinct landmarks, vehicles, or signage.
2. **Search Across Multiple Engines:** Run the full frame (and tight crops of unique objects) through **Google Lens**, **Yandex Images**, **Bing Visual Search**, and **TinEye**.
3. **Find the Earliest Appearance:** Sort or filter by date to locate the original upload. If the footage appeared online two years ago in a different country, the claim is debunked before geolocation even starts.
4. **Check Metadata & Provenance:** Inspect raw files for EXIF data (camera model, timestamps, GPS) and **C2PA Content Credentials**. Note that most social media platforms strip EXIF on upload, while raw file transfers (e.g., Telegram "Send as File" or email attachments) often preserve it.

---

## 2. Visual Geolocation (Macro to Micro)

Work systematically from broad regional clues down to exact coordinates:

| Scale | Clues to Extract |
| :--- | :--- |
| **Macro (Country / Region)** | Written scripts and languages, driving side (left vs. right), license plate proportions/colors, electrical utility poles, climate, terrain, and vegetation. |
| **Meso (City / District)** | Road markings, street signs, transit liveries (buses/taxis), phone area codes on storefronts, regional retail chains, architectural styles. |
| **Micro (Exact Spot)** | Unique building shapes, roofline angles, intersections, crosswalk patterns, water towers, bridge trusses, and horizon/mountain silhouettes. |

### Map Corroboration
* **Geometry First:** Do not hunt blindly across a map. Sketch the spatial relationship visible in the media (e.g., *"two-lane road curving northeast, white warehouse on left, rail line running parallel 100 meters east"*).
* **Cross-Reference Layers:** Combine satellite imagery (Google Earth historical slider, Sentinel Hub) with vector data (**OpenStreetMap / Overpass Turbo** queries for specific feature combinations, like a roundabout next to a river and a school) and street-level imagery (Google Street View, Yandex Panoramas, Mapillary).
* **Confirmation Rule:** Match at least **3–5 independent physical features** (poles, windows, roof vents, road angles) before declaring a confirmed geolocation.

---

## 3. Chronolocation (Verifying Time & Date)

Confirming *where* something happened does not prove *when* it happened:

* **Shadow Analysis:** Measure shadow direction relative to known north and compare shadow length against object height using tools like **SunCalc** to narrow down the time of day (and season).
* **Historical Weather:** Cross-check visible sky conditions, rain, snow cover, or wind direction against archived METAR aviation weather logs for the nearest airport.
* **Environmental & Infrastructure Changes:** Compare visible foliage, crop growth, scaffolding, painted road markings, or damaged structures against dated historical satellite passes.

---

## 4. Synthetic Media & Manipulation Triage

When evaluating suspected AI-generated or edited media, inspect closely for physical inconsistencies rather than relying on automated "AI detector" percentages (which have high false-positive rates):

* **Lighting & Reflections:** Do shadows fall in consistent directions? Do puddles, glass, and eyewear reflect the actual scene?
* **Micro-Text & Patterns:** Background signage, license plates, brick courses, and chain-link fences often warp or turn into gibberish in synthetic imagery.
* **Temporal Continuity (Video):** Watch edges, hands, hair, and background objects across consecutive frames for morphing or vanishing details.
* **Audio-Visual Sync:** Check for unnatural ambient noise cuts, mismatched room acoustics, or spliced audio laid over unrelated footage.
