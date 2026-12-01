# Northeast Mapillary map data

https://msmahagamage.github.io/northeast-mapillary-image-map/

Compressed vector tiles for the Northeast Mapillary research map. The image points retain the saved snapshot’s unique image IDs; sequence geometry comes from retained, state-clipped analysis outputs. This repository contains public location metadata, not image files or access tokens.



Source: Mapillary, CC BY-SA; boundaries: US Census Bureau TIGER/Line 2026. This project is not affiliated with Mapillary.



The snapshot contains 139,281,651 unique image IDs across nine Northeastern US states, captured within January 1, 2014–November 20, 2026. Detailed tiles are MVT with extent 65,536 at zoom 14, compressed as complete gzip files. Image fields: image_id (text), p (0 nonpanoramic, 1 panoramic, 2 unknown), d (UTC days since 1970-01-01), s (state abbreviation). Sequence fields: sequence_id, p, d, s, long_step. Overlapping image records remain separate; tiles contain no point clustering or sampling. Coordinates retain the source tile precision and receive only display quantization. Source metadata: Mapillary, CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/).



