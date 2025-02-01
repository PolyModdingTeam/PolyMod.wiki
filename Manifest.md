A manifest is a json file in a mod that describes the mod's metadata, or properties. Mod manifest is declared in `manifest.json` file.

### Format
* `id` unique mod identifier validated with regex `^(?!polytopia$)[a-z_]+$`
* `version` semantic version in format from `x` to `x.y.z.w`
* `authors` list of authors
* `dependencies` (optional)
  * `id` unique mod identifier of the dependency
  * `min` _(optional)_ minimal dependency version
  * `max` _(optional)_ maximal dependency version
  * `required` _(optional, default `true`)_ will mod not load if this dependecy will be not found?
> [!TIP]
> There is a special pseudo-mod with id `polytopia` and its version is equal to the current version of the game

### Example
```json
{
    "id": "docs_mod",
    "version": "1.2.3.4",
    "authors": [
        "DocMan",
        "bro0x7"
    ],
    "dependencies": {
        {
            "id": "polytopia",
            "min": "",
            "max": ""
        },
        {
            "id": "another_cool_mod",
            "required": false
        }
    }
}
```