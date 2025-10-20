This document is a rough draft and is meant to provide a starting point for those wanting to create assets for the Community Resource Pack. More detailed information (and example assets for simple additions) will be added at a later date.

# Assets supported by Item Customization

## Item Model

An [`items` model definition](https://minecraft.wiki/w/Items_model_definition) (`assets/<namespace>/items/<path>.json`) is required (and is what is indexed by Item Customization).

`items` models may point to one or more [plain models](https://minecraft.wiki/w/Model) (usually under `/assets/<namespace>/models/item/<path>.json`).

Plain models may point to one or more textures (usually under `assets/<namespace>/textures/item/<path>.png`).

## Equipment Model

An [equipment definition](https://minecraft.wiki/w/Equipment) (`assets/<namespace>/equipment/<path>.json`) is required (and is what is indexed by Item Customization).

Equipment definitions may point to one or more equipment textures (usually under `assets/<namespace>/textures/entity/equipment/<layer_type>/<path>.png`).

## Camera Overlay

A camera overlay texture is required, located at `assets/<namespace>/textures/misc/<path>.png`.

## Tooltip Style

Two textures are required, one at `assets/<namespace>/textures/gui/sprites/tooltip/<id>_background.png`, and the other at `assets/<namespace>/textures/gui/sprites/tooltip/<id>_frame.png`. See the vanilla textures for an example on how to format these.

## Note Block Sound

TODO: write docs

## Jukebox Song

TODO: write docs

## Instrument

TODO: write docs