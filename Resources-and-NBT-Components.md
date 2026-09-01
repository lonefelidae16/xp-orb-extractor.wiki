## Resources

All files are available under [resources/assets](https://github.com/lonefelidae16/xp-orb-extractor/tree/main/src/main/resources/assets) directory.

### Namespace `minecraft`

* [items/experience_bottle.json](https://github.com/lonefelidae16/xp-orb-extractor/blob/main/src/main/resources/assets/minecraft/items/experience_bottle.json)
  - Modifies the item model using `condition` predicate based on whether it contains the `has_xp_amount` property in the `minecraft:custom_data` component.

### Namespace `xp-orb-extractor`

* [sounds.json](https://github.com/lonefelidae16/xp-orb-extractor/blob/main/src/main/resources/assets/xp-orb-extractor/sounds.json)
  - Customized sound entry / subtitles.

* [textures/*](https://github.com/lonefelidae16/xp-orb-extractor/blob/main/src/main/resources/assets/xp-orb-extractor/textures)
  - Customized sprites.

* [models/*](https://github.com/lonefelidae16/xp-orb-extractor/blob/main/src/main/resources/assets/xp-orb-extractor/models)
  - Customized models.

* [lang/*](https://github.com/lonefelidae16/xp-orb-extractor/blob/main/src/main/resources/assets/xp-orb-extractor/lang)
  - L10n / i18n files.

## Components

* Bottle o’ enchanting
  - `minecraft:custom_data`
    - `xp_amount`: [Int Value]
      - Specify experience orbs to drop.
    - `has_xp_amount`: true
      - Used to determine whether to display a custom sprite.

Give command:
```
/give @s minecraft:experience_bottle[minecraft:custom_data={xp_amount:20,has_xp_amount:true}]
```