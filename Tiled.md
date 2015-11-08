This page summarizes information relevant to the use of [the Tiled editor](http://www.mapeditor.org/) by this project.

The map format used by Tiled is [TMX](http://doc.mapeditor.org/reference/tmx-map-format/) (Tile Map XML).

The <map> element is the root element.  The following are attributes of the map element that are relevant to this project.

* <s>tilewidth - tile width</s> 
* <s>tileheight - tile height</s>
* width - width of map in tiles 
* height - height of map in tiles

The map element contains tileset and layer elements.

The <tileset> element has the following attributes.

* firstgid - the global id of the first tile in the tileset.  Layers will refer to tiles in the tileset through a global id.  The global id of the nth tile in a tileset is _firstgid + n - 1_.  Multiple tilesets are in ascending order by their firstgid.  The first tilset has firstgid equal to 1.  There are no gaps between global ids.
* name - name of the tileset
* tilewidth - maximum width of tiles in the tileset
* tileheight - maximum height of tiles in the tileset
* spacing - the space in pixels between the tiles in the tileset image
* __tilecount__ the number of tiles in the tileset

The tileset element contains image and tile elements.

The <image> element has the following attributes.

* __source__ the tileset image file.
