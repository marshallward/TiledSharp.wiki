This is a list of all the variables saved in the Map class of TiledSharp.

_Currently just a rough draft_

* `map.version`: TMX version (usually 1.0)
* `map.orientation`: Map orientation type (either orthogonal or isometric)
* `map.width`: Map width in tiles
* `map.height`: Map height in tiles
* `map tilewidth`: Pixel width of (smallest) tiles
* `map.tileheight`: Pixel height of (smallest) tiles
* `map.tilest`: List of map tilesets
  * `map.tileset.source`: Tile source, either a reference or path to an image, or to a TSX file
  * `map.tileset.firstgid`: (optional) Global tile ID of the first tile (Not required for TSX files)
  * `map.tileset.name`: Tileset name
  * `map.tileset.tilewidth`: (optional)
  * `map.tileset.tileheight`: (optional)
  * `map.tileset.spacing`
  * `map.tileset.margin`
  * `map.tileset.image`
    * `map.tileset.image.source`
    * `map.tileset.image.trans`
  * `map.tileset.property`
  * `map.tileset.tile`
* `map.layer`: List of map layers
  * `map.layer.name`
  * `map.layer.opacity`
  * `map.layer.visible`
  * `map.layer.tiles`
    * `map.layer.tiles.gid`
    * `map.layer.tiles.x`
    * `map.layer.tiles.y`
    * `map.layer.hflip`
    * `map.layer.vflip`
    * `map.layer.dflip`
  * `map.layer.property`
* `map.objectgroup`: List of object layers
  * `map.objectgroup.name`
  * `map.objectgroup.color`
  * `map.objectgroup.opacity`
  * `map.objectgroup.visible`
  * `map.objectgroup.obj`
    * `map.objectgroup.obj.name`
    * `map.objectgroup.obj.objType`
    * `map.objectgroup.obj.type`
    * `map.objectgroup.obj.x`
    * `map.objectgroup.obj.y`
    * `map.objectgroup.obj.width`
    * `map.objectgroup.obj.height`
    * `map.objectgroup.obj.points`
    * `map.objectgroup.obj.property`
  * `map.objectgroup.property`
* `map.property`: Dictionary of properties