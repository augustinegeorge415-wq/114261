# Media guide

The site can launch with the configured sources. State and spot photographs are bundled locally. The Kerala film streams from Wikimedia Commons. The cover and category placeholders are bundled locally. The site footer and [assets/CREDITS.md](assets/CREDITS.md) list every image, creator, source and license.

| Asset | Current choice | Recommended replacement |
| --- | --- | --- |
| First-paint cover and video poster | `assets/img/cover.webp`, a locally bundled, AI-generated illustration inspired by the Kerala hills | An owned or licensed landscape photograph, 1600–1920 px wide, 16∶9, WebP quality 75–82, approximately 120–350 KB. Keep the subject right of center and check the vertical crop. |
| Kerala film | A 21-second Alappuzha canal clip, about 5.1 MiB, WebM, played muted | A quiet loop at 1280×720 or 1920×1080, 8–20 seconds, 24–30 fps. Use H.264 MP4, fast-start layout and no audio track. Target 2–5 MB and keep it below 8 MB. |
| Five chapter images | Munnar tea gardens, Pangong Tso, Hawa Mahal, Palolem Beach and Key Monastery in Spiti | Landscape WebP, 1600–1920 px wide. Aim for 150–350 KB each. Keep the scene caption and state aligned with the image. |
| State and UT banners | One distinct location photograph for every state and UT | Wide WebP, 1280–1600 px across, approximately 100–260 KB. A centered subject survives the short dashboard crop. |
| State and featured cards | Smaller bundled WebP renditions of the corresponding banners | Export a separate 640–800 px WebP, approximately 35–100 KB. A 4∶3 crop works well. |
| Individual tourist spots | A valid spot photo takes priority. The photo register pairs state files and spot IDs with a licensed landmark photograph. Unmatched spots use a labelled regional photograph and broken image loads retain the category artwork. | Supply photos of the named spot at 800–1200 px wide, approximately 60–160 KB. Use a relative path under `assets/img/spots/` or an HTTPS URL in the spot's `photo` field. For catalogue updates use the register instructions below. |
| Background accents | Six tiny color previews and a repeating grain texture in `assets/img/` | These are original interface textures and can stay bundled. |

## Edit points in index.html

- **`const ATLAS`** holds all 36 state/UT entries. Edit `image` for the banner or chapter, `card` for tiles, `scene` for the caption. Preserve the original state keys and JSON filenames.
- **`const FILM`** controls chapter order, dwell time in milliseconds, video URL and MIME type. For a local MP4, add `assets/video/kerala.mp4`, set `video.src` to that relative path, and set `video.type` to `video/mp4`. If changing location, update the caption in the `playing` event and the credits.
- **`assets/img/cover.webp`** appears in the initial image and video poster. When replacing the illustration with photography, update the cover caption in the hero markup, the failed-image handler in `initFilm`, and the credits.
- **`Film grade`** marks the dark and parchment CSS variables. Search for `@keyframes ken`, `@keyframes letterbox`, and `prefers-reduced-motion` to adjust movement.
- After replacing media, update both **`creditsModal`** in the HTML and **`assets/CREDITS.md`** with the creator, source and license.

The opening film is requested only on eligible wider screens. Narrow viewports, data-saving connections and reduced-motion preferences use still images. A failed film leaves the still or cover visible. Failed card images retain their category artwork.



## Add a photograph to a spot

Read the spot ID in its state JSON. Open assets/spot-photos.js, find the state file key (for example Andhra_Pradesh) and add an entry under places using that ID. Existing IDs can be replaced independently. The same register works in both GitHub Pages and the extracted offline guide. IDs can repeat between states.

Export two WebPs under assets/location/: a card rendition about 520 px wide (roughly 20–60 KB) and a detail rendition about 1024 px wide (roughly 70–160 KB). Use the spot's actual name as scene, copy its category verbatim from the catalogue, and include the original photographer, file title, source URL and license. A community-supplied photo takes priority. See an existing entry for the field names and update assets/location-credits.html after adding a photo.

Use photo-coverage.csv to find outstanding spots. A regional row means the displayed image represents the state or UT. Confirm the landmark name and district, or obtain its coordinates and a reusable photograph, before upgrading it to a place photo.
