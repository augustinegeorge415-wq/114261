# Oru Trip Pokam — cinematic redesign

## Location photographs

377 spot records have a photograph of the named location. The remaining 8,623 show a clearly labelled photograph from the same state or union territory. State and All India cards share the same photographs and open a larger WebP with attribution. All 9,000 spot records work without image-service calls. See assets/spot-photos.js for matches, assets/location-credits.html for attribution and photo-coverage.csv for outstanding places.

## Spot-opening fix

Tap a tourist spot card in a state guide or in All India Tourist Spots to open its details. The title is keyboard-accessible. Map links, saving, comments and travel disclosures keep their own actions. Trending spot buttons open the individual spot.

After extracting the complete ZIP, desktop browsers can also open the catalogue directly from `index.html`. The local-file preview uses `assets/local-guides.js`, a snapshot of the 36 supplied JSON files. GitHub Pages still loads the individual state JSON files on demand.


| Where | What changed |
| --- | --- |
| Home, in `index.html` | Full-screen Kerala opening, five selectable destination chapters, matched photos and captions, pause control, film grain, scroll cue and a horizontally snapping destination strip. |
| Navigation and theme | Transparent navigation becomes frosted on scroll. The sun/moon control remembers dark or parchment mode. Touch navigation, keyboard focus, dialogs and reduced-motion behavior have dedicated styles. |
| State directory | All 36 cards use geographically matched photographs. Each opens a banner with the region, catalogue and community spot count, and a season recommendation attributed to a named spot in the supplied data. |
| State dashboard | All five original modules remain accessible. Tourist spots now include the state's bundled records. Search, category filters, newest/liked and date sorts work on the applicable modules. Guide cards paginate in groups of 24. |
| All India Tourist Spots | Fetches and caches individual state files on demand. The combined JSON serves as a recovery source if a state file fails. The initial home view avoids the 7.6 MB combined download. |
| Community and accounts | Existing Firebase Auth, Firestore collections, Cloudinary upload preset and legacy localStorage keys are retained. The static catalogue can open when cloud services are unavailable. |
| Partner and trip contact | The original contact buttons displayed confirmation toasts. They now prepare an introduction with an email or SMS draft when contact details allow it. Visitors send from their own messaging app. |
| Images and credits | Added a local WebP cover, tiny color previews, grain and category illustrations. Each state has remote card and banner sources. The footer lists all photo and film credits. |

## Verification

Desktop and mobile Chromium checks exercised every state, all five modules, search, filtering, sorting, pagination, theme persistence, local likes/saves/comments, reduced motion and cloud-unavailable browsing. Account, post creation/deletion, contact and upload controls were exercised against test adapters. Production accounts, production uploads and a deployed Lighthouse score were outside this verification.

## Use on GitHub Pages

Place the contents of this package at the root of your existing Pages publishing folder. The updated runtime files are `index.html` and `assets/`. The original catalogue, `.nojekyll`, and `CNAME` are included. For a local preview, serve this directory over HTTP (for example, `py -m http.server 8000` on Windows) and open `http://localhost:8000`.

