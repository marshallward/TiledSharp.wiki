_This documentation is out of date, will update it soon..._ 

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