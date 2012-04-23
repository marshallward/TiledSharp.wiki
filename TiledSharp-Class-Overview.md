This is an overview of the classes and data types used by TiledSharp.

# Principal classes

## [TmxMap] ##

__TmxMap__ is an abstraction of a TMX file and its associated data. It contains
basic information about the map, such as the map size (in tiles) or the tile
size (in pixels). It also contains the principal TMX data elements
([TmxTileset], [TmxLayer], [TmxObjectGroup], [TmxObject]), which are organized
into [TmxLists][TmxList].

## [TmxTileset] ##

__TmxTileset__ objects contain data associated with tile appearance. Each
tileset contains a reference to an image, which can be decomposed into a
selection of individual tiles. The image reference can be either the name of an
embedded resource or an explicit file path.

## [TmxLayer] ##

__TmxLayer__ objects describe the tile map as a list, where each element
contains a global tile ID for each grid point. The order is sequential, rather
than as a two-dimensional array, although each element also stores its own
coordinates.

## [TmxObjectGroup] ##

__TmxObjectGroup__ objects contain information about the Tiled "object layers".
Object groups allow for organization of objects into separate layers.

## [TmxObject] ##

__TmxObject__ objects contain detailed information about the various Tiled
objects (Locations, Tiles, Polygons, Polylines). __TmxObject__ positions are in
pixels, rather than tile position, since they are not constrained by the tile
grid.

# Supplemental classes and structures

## [TmxList] ##

__TmxList__ is a [KeyedCollection] which stores lists of the principal
TiledSharp classes. TiledLists are accessible by either their names or by
index.

## [PropertyDict] ##

__PropertyDict__ is a [Dictionary] with some nullable value support. It is used
to store properties for various TiledSharp classes.

[TmxMap]: TmxMap
[TmxTileset]: TmxTileset
[TmxLayer]: TmxLayer
[TmxObjectGroup]: TmxObjectGroup
[TmxObject]: TmxObject
[TmxList]: TmxList
[PropertyDict]: PropertyDict
[KeyedCollection]: http://msdn.microsoft.com/en-us/library/ms132438(v=vs.80).aspx
[Dictionary]: http://msdn.microsoft.com/en-us/library/xfhwa508(v=vs.80).aspx
