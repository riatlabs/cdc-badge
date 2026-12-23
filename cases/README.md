# CDC Badge Cases

## ari
Two-part case secured by screws. Exposes screen, USB-C port, Rasp Pi header and
Grove connector. Covers SAO port.

[![front piece of ari's case](ari/front-thumb.jpg)](ari/front.jpg)
[![back piece of ari's case](ari/back-thumb.jpg)](ari/back.jpg)

Requires:
- 2x M4 nuts
- 2x M4x15 countersunk screws
- 4x M2x15 countersunk screws (not tested, but M3 is definitely too large)
- 4x M2 nuts

Designed for printing with 2 walls with 0.6mm nozzle; 3 walls with 0.4mm nozzle
should work fine as well.

Links: [https://www.printables.com/model/1543553-cdc-badge-2-part-case](https://www.printables.com/model/1543553-cdc-badge-2-part-casel)\
Original (for CDC Badge v1.0) by [ari](https://is-a.cat/@ar).\
Adapted to v1.1 by [bobotronic](https://github.com/bobotronic).\
Licensed under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/).

## bobotec
Fork of gametec's two-part case that is secured by plastic inserts and keeps
all ports accessible. Includes an optional cover for the Rasp Pi header.

[![front view of bobotec's case](bobotec/front-thumb.jpg)](bobotec/front.jpg)
[![back view of bobotec's case](bobotec/back-thumb.jpg)](bobotec/back.jpg)

Modifications from gamatec case:
- front and back covers now hold together by plastic inserts instead of screws;
- button heights compatible with CDC Badge v1.1;
- sturdier front cover with the help of bars.

By [bobotronic](https://github.com/bobotronic).\
Licensed under [GPL v3](https://www.gnu.org/licenses/gpl-3.0.en.html).

## ct
Back-only case secured by clips. Exposes USB-C and SAO ports. Covers battery,
Rasp Pi header and Grove connector.

[![front view of ct's case](ct/front-thumb.jpg)](ct/front.jpg)
[![back view of ct's case](ct/back-thumb.jpg)](ct/back.jpg)

Fit is close, make sure your printer can meet tolerances or add an outer wall
offset. Printing in PETG is recommended for semi flexible retention clips. PLA
works, but clips can break if you are not careful.

By [ceetee](https://github.com/its-me-ct).\
Licensed under [CERN Open Hardware Licence Version 2 - Permissive](../LICENSE).

## gametec
Two-part case secured by screws that keeps all ports accessible. Includes an
optional cover for the Rasp Pi header. Only available for v1.0 of the CDC Badge.

[![front view of gametec's case](gametec/front-thumb.jpg)](gametec/front.jpg)
[![back view of gametec's case](gametec/back-thumb.jpg)](gametec/back.jpg)

The M3 screws tap directly into the plastic. Make sure to not choose too long
screws as not to burst through the front. Screw them in tightly or else you may
risk the buttons falling out.

Links: [https://www.printables.com/model/1550245-cdc-badge-nametag-case](https://www.printables.com/model/1550245-cdc-badge-nametag-case)\
By [Gametec_live](https://gametec-live.com/).\
Licensed under [GPL v3](https://www.gnu.org/licenses/gpl-3.0.en.html).

## gregor
Two-part case secured by clips with keyboard and optional cover for the Rasp Pi
header. Covers SAO port.

[![front view of gregor's case](gregor/front-thumb.jpg)](gregor/front.jpg)
[![back view of gregor's case](gregor/back-thumb.jpg)](gregor/back.jpg)

By Gregor R.\
Licensed under [CERN Open Hardware Licence Version 2 - Permissive](../LICENSE).

## header-cap
A simple protective cover that fits into the Rasp Pi header and keeps the pins
from rubbing on your clothes when wearing the badge.

Two versions are available: a simple one and a beveled one. Which one fits best
depends on the particular filament that you print with. Try both versions.

By [bobotronic](https://github.com/bobotronic).\
Licensed under [CERN Open Hardware Licence Version 2 - Permissive](../LICENSE).

## Button height difference
The CDC Badge v1.0, the first production version, used [TS-1088-AR02016](https://snapeda.s3.amazonaws.com/datasheets/2304140030_XUNPU-TS-1088-AR02016_C720477.pdf)
tactile push buttons, which were found to be a bit hard to press. v1.1 and later
replaced them for [ALPS TS114516025 clones](https://www.lcsc.com/datasheet/C22375312.pdf).
These are 0.5 mm taller and thus required adjustments to the cases.

To cater for this height difference you will find the cases available in two
versions: `v1.0` and `v1.1`.
