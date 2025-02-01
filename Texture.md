A texture is an image file in png format, which is being loaded by PolyMod in order to be used ingame.

PolyMod decides how to load the texture based on filename. Texture's file name consists of `name`, `style` and `level`.
* `name` id of the texture
* `style` tribe or skin name, for which this texture should be set
* `level` level of the texture

### Format
Here is all possible combinations of how you can name the texture file:
* `name__.png` will replace the texture of chosen target for all tribes, skins and possible levels
* `name_style_.png` will replace the texture of chosen target for chosen tribe or skin and for all possible levels
* `name__level.png` will replace the texture of chosen target for all tribes and skins, but for chosen level
* `name_style_level.png` will replace the texture of chosen target for chosen tribe or skin and for chosen level

### Example
You want to replace all lumberhut textures for all tribes.
* We want to replace it for **all** tribes and skins, so we dont specify the style.
* Lumber hut has only one level, which means we dont want to specify it.
In such case, you should name it as `lumberhut__.png`