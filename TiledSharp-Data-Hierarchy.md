_This documentation is out of date, will update soon..._

Listing of all TiledSharp fields inside a [TmxMap] object, along with a brief
description.

* __map.Version__ : TMX version
* __map.Orientation__ : Map grid orientation
* __map.Width__ : Tile count of map width
* __map.Height__ : Tile count of map height
* __map TileWidth__ : Pixel width of (smallest) tiles
* __map.TileHeight__ : Pixel height of (smallest) tiles
* __map.Tilesets__ : List of tilesets
    * __map.Tilesets[ ].FirstGid__ : Global tile ID of first tile in set
    * __map.Tilesets[ ].Name__ : Tileset name
    * __map.Tilesets[ ].TileWidth__ : Pixel tile width
    * __map.Tilesets[ ].TileHeight__ : Pixel tile height
    * __map.Tilesets[ ].Spacing__ : Pixel spacing between image tiles
    * __map.Tilesets[ ].Margin__ : Pixel border thickness of image
    * __map.Tilesets[ ].Image__ : Image object
        * __map.Tilesets[ ].Image.Source__ : Image reference path
        * __map.Tilesets[ ].Image.Trans__ : Image transparency color
        * __map.Tilesets[ ].Image.Width__ : Pixel image width
        * __map.Tilesets[ ].Image.Height__ : Pixel image height
    * __map.Tilesets[ ].Tiles__ : Individual tile properties
        * __map.Tilesets[ ].Tiles[ ].ObjectGroups__ : Object layer for that tile (see below)
    * __map.Tilesets[ ].Properties__ : Tileset properties
* __map.Layers__ : List of map layers
    * __map.Layers[ ].Name__ : Layer name
    * __map.Layers[ ].Opacity__ : Layer alpha
    * __map.Layers[ ].Visible__ : Layer display
    * __map.Layers[ ].Tiles__ : List of layer map tiles
        * __map.Layers[ ].Tiles[ ].Gid__ : global tile ID
        * __map.Layers[ ].Tiles[ ].X__ : horizontal map index
        * __map.Layers[ ].Tiles[ ].Y__ : vertical map index
        * __map.Layers[ ].Tiles[ ].HorizontalFlip__ : Horizontal tile flip
        * __map.Layers[ ].Tiles[ ].VerticalFlip__ : Vertical tile flip
        * __map.Layers[ ].Tiles[ ].DiagonalFlip__ : Diagonal flip
    * __map.Layers[ ].Properties__ : Layer properties
* __map.ObjectGroups__ : List of object layers
    * __map.ObjectGroups[ ].Name__ : ObjectGroup layer name
    * __map.ObjectGroups[ ].Color__ : ObjectGroup colors
    * __map.ObjectGroups[ ].Opacity__ : ObjectGroup alpha
    * __map.ObjectGroups[ ].Visible__ : ObjectGroup layer display
    * __map.ObjectGroups[ ].Objects__ : List of ObjectGroup objects
        * __map.ObjectGroups[ ].Objects[ ].Name__ : Object name
        * __map.ObjectGroups[ ].Objects[ ].ObjectType__ : Tiled object type
        * __map.ObjectGroups[ ].Objects[ ].Type__ : User-defined object type
        * __map.ObjectGroups[ ].Objects[ ].X__ : 
        * __map.ObjectGroups[ ].Objects[ ].Y__ : 
        * __map.ObjectGroups[ ].Objects[ ].Width__ : Pixel object width
        * __map.ObjectGroups[ ].Objects[ ].Height__ : Pixel object height
        * __map.ObjectGroups[ ].Objects[ ].Points__ : List of poly(gon|line) points
        * __map.ObjectGroups[ ].Objects[ ].Properties__ : Object properties
    * __map.ObjectGroups[ ].Properties__ : ObjectGroup properties
* __map.Properties__ : Map properties

[TmxMap]: TmxMap
