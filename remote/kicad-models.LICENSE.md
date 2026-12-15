# KiCad's 3D models

The files under `remote/kicad-models/` in this tarball are 3D models from KiCad's library,
[kicad/libraries/kicad-packages3D](https://gitlab.com/kicad/libraries/kicad-packages3D), by the KiCad
library team. The STEP models come from tag `10.0.6`, commit `e62ed1fc`, and each `.wrl` mesh from
tag `9.0.0`, commit `d5db5cea`. `remote/kicad-models.pin` names each file's URL and sha256.

They are licensed under the Creative Commons Attribution-ShareAlike 4.0 International licence
(CC-BY-SA 4.0), with KiCad's exception for designs that use the library:
https://www.kicad.org/libraries/license/. They are copied unchanged, and the `.fetched-*` files beside
them are stamps hack/fetch_remote.sh writes, so a fetch over this folder downloads nothing.
