This document is a rough draft and is meant to provide a starting point for those wanting to create assets for the Community Resource Pack. More detailed information (and example assets for simple additions) will be added at a later date.

# Asset types accessible through vanilla means

## Painting Variant

A [painting variant definition](https://minecraft.wiki/w/Painting_variant_definition) must be added to the `smp-handler` datapack. Contact igalaxy for more info.

# Asset types accessible using Item Customization

## Item Model

An [`items` model definition](https://minecraft.wiki/w/Items_model_definition) (`assets/<namespace>/items/<id>.json`) is required (and is what is indexed by Item Customization).

`items` models may point to one or more [plain models](https://minecraft.wiki/w/Model) (usually under `/assets/<namespace>/models/item/<id>.json`).

Plain models may point to one or more textures (usually under `assets/<namespace>/textures/item/<id>.png`).

## Equipment Model

An [equipment definition](https://minecraft.wiki/w/Equipment) (`assets/<namespace>/equipment/<id>.json`) is required (and is what is indexed by Item Customization).

Equipment definitions may point to one or more equipment textures (usually under `assets/<namespace>/textures/entity/equipment/<layer_type>/<id>.png`).

## Camera Overlay

A camera overlay texture is required, located at `assets/<namespace>/textures/misc/<id>.png`. See the vanilla textures for an example on how to format these.

## Tooltip Style

Two textures are required, one at `assets/<namespace>/textures/gui/sprites/tooltip/<id>_background.png`, and the other at `assets/<namespace>/textures/gui/sprites/tooltip/<id>_frame.png`. See the vanilla textures for an example on how to format these.

## Note Block Sound

TODO: write docs

## Jukebox Song

A [jukebox song definition](https://minecraft.wiki/w/Jukebox_song_definition) must be added to the `smp-handler` datapack. Contact igalaxy for more info.

## Instrument

An [instrument definition](https://minecraft.wiki/w/Instrument_definition) must be added to the `smp-handler` datapack. Contact igalaxy for more info.