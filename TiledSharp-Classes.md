TiledSharp provides the following classes and associated fields:

## Map ##
* __version__: Version of TMX format
  * type: `string`
* __orientation__: Tiled grid orientation
  * type: `Orientation`
* __width__: Map width tile count
  * type: `int`
* __height__: Map height tile count
  * type: `int`
* __tileWidth__: Tile width in pixels
  * type: `int`
* __tileHeight__: Tile height in pixels
  * type: `int`
* __tileset__: List of map tilesets
  * type: `TiledList` of `Tileset`
* __layer__: List of map layers
  * type: `TiledList` of `Layer`
* __objGroup__: List of map object groups (i.e. object layers)
  * type: `TiledList` of `MapObjectGroup`
* __property__: Dictionary of map properties
  * type: `PropertyDict`

## Tileset ##
* __Name__: Name of tileset
  * type: `string`
* __source__: Tilemap source; reference to either an image or a TSX file
  * type: `string`
* __firstGid__: Global ID of the first tile in the tileset
  * type: `uint`
* __tileWidth__: Pixel tile width for tileset
  * type: `int`
* __tileHeight__: Pixel tile height for tileset
  * type: `int`
* __spacing__: Spacing (or padding) between tiles in pixels
  * type: `int`
* __margin__: Margin (or border) around tiles in pixels
  * type: `int`
* __image__: Path to reference image
  * type: `Image`
* __property__: Dictionary of tileset properties
  * type: `PropertyDict`
* __tile__: A list of properties for selected tiles
  * type: `Dictionary<int, PropertyDict>`

## Layer

* __Name__: Name of layer
  * type: `string`
* __opacity__: Layer transparency, between 0 and 1.
  * type: `double`
* __visible__: Determines whether layer is visible on the map
  * type: `bool`
* __tile__: The layer tile ID map, stored as a list
  * type: `LayerTile`
* __property__: List of properties for the layer
  * type: `PropertyDict`

## ObjectGroup

## Object