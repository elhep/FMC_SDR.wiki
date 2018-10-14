FMC SDR module was built as universal communication transceiver compatible with SpaceVPX FMC carriers, both [3U](https://github.com/gkasprow/SpaceVPX_FMC_Carrier_3U/wiki) and [6U version](https://github.com/gkasprow/SpaceVPX_FMC_Carrier_6U/wiki)
It is not fully compatible with FMC specification - the module was extended to fit the RF front end. However it fits nicely to most FMC carriers like Xilinx and Microsemi devkits.

Features:
- FMC LPC
- VADJ 2.5V
- AD9364 transceiver chip with shielded RF front-end (up/down converter)
- support for S and X-band
- optional external 28V supply for satellite operation
- all components with space herigate.

![](https://github.com/gkasprow/FMC_SDR/blob/master/IMG/render.png)
