# Photograph intake

Keep original photographs in this directory, organised by ingestion status:

| Directory | Contents |
| --- | --- |
| `incoming/` | Originals waiting to be ingested. Add new photographs here. |
| `processed/` | Originals that have been successfully ingested. Retain them as the source archive. |

Ingestion means that the photograph has a saved record in the database’s `photos` table and its optimised website copies have been generated under `docs/images/photos/`. Once both steps succeed, move the original from `incoming/` to `processed/`, preserving its filename and contents. If either step fails, leave the original in `incoming/` so it is clear that work remains.

The folders track the state of the originals; they are not the public image paths. `photos.filename` should refer to the published image copy relative to the image root, as described in [Photograph storage](../README.md#photograph-storage). Moving an original between these folders should not change that database value.

The street-sign photograph used as the project's social avatar is stored separately at [`docs/images/clapham-high-street-sign.jpg`](../docs/images/clapham-high-street-sign.jpg), renamed from `PXL_20260325_090616630.jpg`. It is a branding asset and does not need a shopfront database record.

The processed archive includes Pure Vintage and Tony Voyage at 7 Clapham High Street, Dentons Catering Equipment at 2-4, the former Bubba Oasis venue at 44-48, Elements Sushi at 80, Fruit & More at 86-90, The Rattlin' Bog at 4 Clapham Common South Side, and a shared photograph of Jeannette Fashions at 22 and Elvira Graham at 20 Clapham High Street. It also includes preparations for GAIL's bakery at the former TSB premises, 13 Clapham Common South Side, photographed on 9 November 2026, the change from closed Game Nation in July to Red Nine in October at 74 Clapham High Street, and the newly opened Brew & Barrel at 16 Clapham Common South Side. Reviewed metadata is retained in [`data/photos/`](../data/photos/). Originals still in `incoming/` await ingestion. Using a photograph as a reference for the watercolour artwork does not ingest it into the photographic archive.

Zakurah at 40-42 Clapham High Street is documented twice: before opening in April 2026 and trading in August, following its reported late-July opening. Both photographs belong to the same unit and appear together in its gallery.

Common Pizza at 55-57 The Pavement is documented on 19 November 2026, following Megan's at the same location. The owner's Instagram reference for its earlier trading history is retained separately from the photograph's source metadata.

The closed Greggs at 166 Clapham High Street is documented on 20 November 2026. Its reported last trading day of 26 September is retained as historical information separately from the photograph's observation date.

A temporary Christmas tree shop at the former Fruit & More premises, 86-90 Clapham High Street, is documented on 29 November 2026. The new photo shares the existing unit page and carousel with the vacant April frontage; no seasonal closing date is assumed.

The former NatWest bank at 145 Clapham High Street is documented vacant on 3 April 2026 and in use for seasonal Christmas tree sales on 29 November. Both photos share the same unit page and carousel. The announced bank closure date of 26 April 2023 is recorded separately from the observations. The seasonal seller is not assumed to be the same operator as the tree shop at the former Fruit & More premises.

The former International Alert offices at 346 Clapham Road are documented vacant on 10 December 2026. The owner's reported departure window in the first half of June 2023 and continued disuse are retained as historical information separately from the photograph's observation date.

## Pilot importer

The [Perl importer](../bin/ingest-photo.pl) takes reviewed metadata from `data/photos/`. It checks the original's SHA-256 hash and EXIF date with Image::ExifTool, enables SQLite foreign-key enforcement through DBIx::Class, creates or reuses the site and unit in a transaction, records the observation and photo, and generates two WebP copies with Image::Magick. Their longest edges are at most 1600 pixels and 640 pixels respectively; smaller images are not enlarged. The original is retained without resizing or changing its metadata.

The large copy uses the original filename stem with a `.webp` extension; the smaller copy adds `-small.webp`. Both are stored under `docs/images/photos/YYYY/MM/`, using the EXIF photograph date. Only the large copy's image-root-relative path is stored in `photos.filename`.

For one image showing multiple units, the first import generates its copies and archives the original. An additional unit manifest can explicitly reuse that image with `share_image_from` set to the first unit code. The checksum, date and source unit must match an existing photo record. This creates a separate unit-specific photo/observation record while preserving a single original and a single pair of published image files. See [Import a photograph](../README.md#import-a-photograph) for the ordered example commands.

A new unit receives a stored address slug, such as `sw4-7ts-7`, for its public page. For shared or unusual addresses, choose an explicit manifest `unit.slug`; collisions stop for review. Later photos retain the existing unit's slug. See [Unit URLs](../README.md#unit-urls).

If generation fails, the importer rolls back the new database records, removes any copies it created, and leaves the original in `incoming/`. If it is interrupted after the database commit but before archiving the original, rerunning the manifest completes the move without duplicating records. Existing published files are not overwritten. Filesystem moves and the database commit are separate operations, so recovery relies on this rerun behaviour.

For a later photo of the same unit, use the same site and unit codes. An unchanged state adds evidence to the existing occupancy. A different status or occupied business starts a new occupancy on the observation date, ending the previous period on its last known observation date. A gap between those dates remains unknown. The importer stops for manual review on backdated observations, conflicting same-day states, mismatched addresses, retired units, or inconsistent existing timelines. If a later image write fails, updates to the previous occupancy are rolled back too. See [Import a photograph](../README.md#import-a-photograph) for commands.

The `.gitkeep` files keep both folders present in Git when empty. Windows `:Zone.Identifier` sidecars are ignored by Git.
