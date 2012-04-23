_This documentation is out of date, will update soon..._

Listing of all TiledSharp fields inside a [TmxMap] object, along with a brief
description.

* __map.version__ : TMX version
* __map.orientation__ : Map grid orientation
* __map.width__ : Tile count of map width
* __map.height__ : Tile count of map height
* __map tileWidth__ : Pixel width of (smallest) tiles
* __map.tileHeight__ : Pixel height of (smallest) tiles
* __map.tileset__ : List of tilesets
    * __map.tileset[ ].firstGid__ : Global tile ID of first tile in set
    * __map.tileset[ ].name__ : Tileset name
    * __map.tileset[ ].tileWidth__ : Pixel tile width
    * __map.tileset[ ].tileHeight__ : Pixel tile height
    * __map.tileset[ ].spacing__ : Pixel spacing between image tiles
    * __map.tileset[ ].margin__ : Pixel border thickness of image
    * __map.tileset[ ].image__ : Image object
        * __map.tileset[ ].image.source__ : Image reference path
        * __map.tileset[ ].image.trans__ : Image transparency color
    * __map.tileset[ ].property__ : Tileset properties
    * __map.tileset[ ].tile__ : Individual tile properties
* __map.layer__ : List of map layers
    * __map.layer[ ].name__ : Layer name
    * __map.layer[ ].opacity__ : Layer alpha
    * __map.layer[ ].visible__ : Layer display
    * __map.layer[ ].tiles__ : List of layer map tiles
        * __map.layer[ ].tiles.gid__ : global tile ID
        * __map.layer[ ].tiles.x__ : horizontal map index
        * __map.layer[ ].tiles.y__ : vertical map index
        * __map.layer[ ].hflip__ : Horizontal tile flip
        * __map.layer[ ].vflip__ : Vertical tile flip
        * __map.layer[ ].dflip__ : Diagonal flip
    * __map.layer[ ].property__ : Layer properties
* __map.objectgroup__ : List of object layers
    * __map.objectgroup[ ].name__ : ObjectGroup layer name
    * __map.objectgroup[ ].color__ : ObjectGroup colors
    * __map.objectgroup[ ].opacity__ : ObjectGroup alpha
    * __map.objectgroup[ ].visible__ : ObjectGroup layer display
    * __map.objectgroup[ ].obj__ : List of ObjectGroup objects
        * __map.objectgroup[ ].obj[ ].name__ : Object name
        * __map.objectgroup[ ].obj[ ].objType__ : Tiled object type
        * __map.objectgroup[ ].obj[ ].type__ : User-defined object type
        * __map.objectgroup[ ].obj[ ].x__ : 
        * __map.objectgroup[ ].obj[ ].y__ : 
        * __map.objectgroup[ ].obj[ ].width__ : Pixel object width
        * __map.objectgroup[ ].obj[ ].height__ : Pixel object height
        * __map.objectgroup[ ].obj[ ].points__ : List of poly(gon|line) points
        * __map.objectgroup[ ].obj[ ].property__ : Object properties
    * __map.objectgroup[ ].property__ : ObjectGroup properties
* __map.property__ : Map properties

[TmxMap]: TmxMap