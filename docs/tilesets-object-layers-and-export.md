# Tilesets, object layers, and web export

A Tiled map is two documents wearing one file extension: a visual document of
tile layers that players see, and a data document of objects and properties
that gameplay code reads. Projects get into trouble when those two are
confused — when quest logic is encoded in tile indices, when a tileset swap
silently renumbers every tile on the map, or when an export that Tiled wrote
happily fails in the browser for reasons nobody checked. This guide covers
tileset discipline, object-layer design, and export validation, grounded in
the first pattern in this cookbook, `examples/01-first-map/first-map.tmj`: an
orthogonal map whose ground layer intentionally contains only empty GIDs,
with a quest-marker object layer carrying stable checkpoint identifiers. The
automated tests parse that file and check its structural contract; they do not
launch Tiled or import the map into an engine, so editor and runtime checks
remain manual gates.

## Tilesets and the meaning of a GID

Every non-empty cell in a tile layer stores a global tile identifier, or GID:
an index into the map's combined tilesets, offset by each tileset's first GID.
That indirection is the central fragility of tile maps. Reordering tilesets,
replacing a tileset image with a different tile count, or inserting a tile in
the middle of a sheet renumbers GIDs, and every layer that referenced the old
numbers now draws different art — or, worse, different collision meaning —
without any file becoming invalid. The defenses are procedural. Treat a
tileset that shipped maps depend on as append-only: add new tiles at the end,
never insert or reorder. Keep tileset definitions in version control alongside
the maps that use them, and prefer external tileset files shared by reference
over copies embedded per map, so a correction lands everywhere at once. When a
tileset must change incompatibly, migrate maps with a script that remaps GIDs
deliberately and verify the result visually, rather than repainting by hand.

Tileset geometry needs the same care. Tile width and height, spacing, and
margin must match the source image exactly; a one-pixel error compounds across
the sheet and shows up as bleeding slivers of neighboring tiles, especially
when the GPU filters the texture at non-integer scales. Padding tiles with a
border of duplicated edge pixels — extrusion — is the standard fix for
bleeding in web and engine renderers, and whether your pipeline extrudes
should be a documented decision, not an accident of one export. Decide also
how collision is represented before painting begins: a dedicated collision
layer, per-tile collision shapes in the tileset, or object rectangles each
have different authoring and runtime costs, and retrofitting collision onto a
finished map is slow, error-prone work.

## Object layers carry the gameplay data

The first pattern puts quest markers — Start, Lantern A, and Finish — in an
object layer rather than encoding them as special tiles, and that separation
is the design rule worth generalizing. Objects have identity, position,
size, type, and custom properties; tiles have only an index. Anything
gameplay code needs to find, name, or reason about — checkpoints, triggers,
spawn points, doors, interactive props — belongs in an object layer with a
stable identifier property, such as the pattern's `checkpoint_id`, plus
explicit metadata such as `manual_fallback_allowed` where design intent needs
recording. Stable identifiers are API: saves, quest definitions, and
analytics refer to them, so renaming one after content ships is a breaking
change, while moving the object on the map is usually safe.

Custom properties deserve a written schema per object type: property name,
type, allowed values, and default, agreed between level design and code.
Tiled will happily store a string where code expects a number, or a property
spelled two ways across maps, and the failure surfaces at runtime in one
specific level. A structural contract test — parsing the exported JSON and
asserting unique object and checkpoint identifiers, marker bounds inside the
map, non-negative integer GIDs, and explicit fallback metadata, as this
repository's test does — catches that class of error in continuous integration
instead of in playtesting. Extend the same approach to your own property
schema as object types multiply.

Trust boundaries apply to map data too. Checkpoint properties are authored
content, not proof of arrival and not authorization for paid content, prizes,
or durable scores; a modified client can claim any marker, so protected
decisions belong on a server. For location-based games, choose public,
permitted, accessible real-world locations for actual routes, and never
publish private addresses or hazardous destinations in map properties.

## Coordinates: tiles, pixels, and places

Tiled coordinates are local: tile indices in layers, pixel positions for
objects, with the map's tile size connecting the two. They are not geographic
coordinates, and nothing in the file defines a projection, axis order, or
metre-based distance. If a game maps tile positions onto real places, that
transform — origin, scale, orientation, and precision — must be documented
and tested separately, and tile indices must never be read as latitude and
longitude by implication. Within the map, agree the runtime's coordinate
conventions early: origin corner, Y-axis direction, and whether object
positions mean top-left or center. Phaser, Godot, and browser canvas code each
make their own choices, and a half-tile or flipped-Y error is much cheaper to
catch in the first imported map than after a level set is authored.

## Export and web delivery

Export format is a pipeline decision. Tiled's JSON map format (`.tmj`) suits
web delivery and structural testing, as in this pattern; TMX XML remains
common where engine importers expect it. Whichever you choose, export from the
editor project as a build step and treat the export as regenerable — hand
edits to exported files are overwritten or, worse, half-preserved. External
tileset references become paths the runtime must resolve, so constrain asset
paths to approved project roots, validate references before loading maps in a
browser or build pipeline, and treat imported map files, custom properties,
and asset URLs as untrusted input. For large maps, consider chunking and
asset-delivery strategy based on measured load time and memory on target
devices; this cookbook establishes no performance benchmark, and the right
answer depends on map size and hardware you actually ship to.

## Validation sequence and provenance

Run the structural contract first (`npm test` in the example directory,
Node.js 20 or newer), then open the map in Tiled 1.10 or newer to inspect it
visually — layer order, object placement, property values — then import it
into the target runtime and verify rendering, collision, marker behavior, and
responsive scaling in a real scene. Each gate catches failures the others
cannot: the contract catches duplicate identifiers and out-of-bounds markers,
the editor catches visual and authoring errors, and the runtime catches
coordinate, path, and performance problems. Record the Tiled version, export
settings, and runtime used for each pass.

Finally, provenance. The starter map is a structural fixture with empty ground
GIDs, not a real venue map or a redistributable tileset. Real tilesets and map
data need recorded source, license, attribution, acquisition date, coordinate
transform, and any location or privacy restrictions before publication.
Repository code and the fixture are MIT-licensed; Tiled, tilesets, and
external map data retain their own terms.
