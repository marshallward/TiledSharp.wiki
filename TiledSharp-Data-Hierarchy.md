This is a list of all the variables saved in the Map class of TiledSharp.

_Currently just a rough draft_

* __map.version__ : TMX version
* __map.orientation__ : Map grid orientation (either orthogonal or isometric)
* __map.width__ : Width of map in tiles
* __map.height__ : Height of map in tiles
* __map tileWidth__ : Width of (smallest) tiles in pixels
* __map.tileHeight__ : Height of (smallest) tiles in pixels
* __map.tileset__ : List of tilesets
    * __map.tileset[ ].firstGid__ : Global tile ID of first tile in set
    * __map.tileset[ ].name__ : Tileset name
    * __map.tileset[ ].tileWidth__ : 
    * __map.tileset[ ].tileHeight__ : 
    * __map.tileset[ ].spacing__ : 
    * __map.tileset[ ].margin__ :
    * __map.tileset[ ].image__ :
        * __map.tileset[ ].image.source__
        * __map.tileset[ ].image.trans__
    * __map.tileset[ ].property__ :
    * __map.tileset[ ].tile__ :
* __map.layer__ : List of map layers
    * __map.layer[ ].name__ :
    * __map.layer[ ].opacity__ :
    * __map.layer[ ].visible__ :
    * __map.layer[ ].tiles__ :
        * __map.layer[ ].tiles.gid__ :
        * __map.layer[ ].tiles.x__ :
        * __map.layer[ ].tiles.y__ :
        * __map.layer[ ].hflip__ :
        * __map.layer[ ].vflip__ :
        * __map.layer[ ].dflip__ :
    * __map.layer[ ].property__ :
* __map.objectgroup__ : List of object layers
    * __map.objectgroup[ ].name__ :
    * __map.objectgroup[ ].color__ :
    * __map.objectgroup[ ].opacity__ :
    * __map.objectgroup[ ].visible__ :
    * __map.objectgroup[ ].obj__ :
        * __map.objectgroup[ ].obj[ ].name__ :
        * __map.objectgroup[ ].obj[ ].objType__ :
        * __map.objectgroup[ ].obj[ ].type__ :
        * __map.objectgroup[ ].obj[ ].x__ :
        * __map.objectgroup[ ].obj[ ].y__ :
        * __map.objectgroup[ ].obj[ ].width__ :
        * __map.objectgroup[ ].obj[ ].height__ :
        * __map.objectgroup[ ].obj[ ].points__ :
        * __map.objectgroup[ ].obj[ ].property__ :
    * __map.objectgroup[ ].property__ :
* __map.property__ : Dictionary of properties