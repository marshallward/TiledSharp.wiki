__TiledList__ is a [KeyedCollection] which stores lists of the principal
TiledSharp classes ([Tileset], [Layer], [MapObjectGroup], [MapObject]).
TiledLists are accessible by either their names or by index. For example, if
the tileset with name `"trees"` is the third TMX tileset, then it can be
accessed by either of the following instructions:

```csharp
trees = map.tileset["trees"];
trees = map.tileset[2];
```

### Duplicate entries ###

The Tiled map editor does not enforce unique names for layers, tilesets or
objects. If two TiledList items have the same name, then TiledSharp appends a
space-separated counter to the names of the duplicates. For example, if the
name `"myLayer"` appears three times in a TMX file, then the corresponding
TiledSharp names (or keys) are `"myLayer"`, `"myLayer 1"`, and `"myLayer 2"`. 

For a more specific example, consider a TMX file containing the following
layers:

```html
<layer name="water">
<layer name="bushes">
<layer name="trees">
<layer name="bushes">
<layer name="bushes">
```

then the layer data can be accessed by name or by index:

```csharp
  water = map.layer["water"];
 bushes = map.layer["bushes"];
  trees = map.layer["trees"];
bushes1 = map.layer["bushes 1"];
bushes2 = map.layer["bushes 2"];
```

or by index

```csharp
  water = map.layer[0];
 bushes = map.layer[1];
  trees = map.layer[2];
bushes1 = map.layer[3];
bushes2 = map.layer[4];
```

[KeyedCollection]: http://msdn.microsoft.com/en-us/library/ms132438(v=vs.80).aspx
[Map]: Map
[Tileset]: Tileset
[Layer]: Layer
[MapObjectGroup]: MapObjectGroup
[MapObject]: MapObject
