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