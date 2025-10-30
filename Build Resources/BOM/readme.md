# Bill Of Materials

| Description         | Model No.                            | EA/Unit | Link                                                                                                                                                                                                                                               |
| ------------------- | ------------------------------------ | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kailh ULP Switch    | CPG1316S                             | 43      | https://www.kailhswitch.com/mechanical-keyboard-switches/low-profile-key-switches/kailh-ultra-thin-notebook-switch.html |
| PCB                 | JLCPCB Custom Order                  | 2       |                                                                                                                                              |
| 3D Printed Case     | 3D Printed                           | 2       |                                                                                                                                             |
| Keycaps             | 3D Printed                           | 43      |                                                                                                                                         |
| MCU                 | Nice!Nano V2                         | 2       | https://typeractive.xyz/products/nice-nano                                                                                              |
| Diodes              | 1N4148W SOD123                       | 43      | https://ko.aliexpress.com/item/1005009666010087.html                                                                                     |
| Reset Switch        | TL3342                               | 2       | https://ko.aliexpress.com/item/1005007506687094.html                                  |
| On/Off Switch       | MSK12C02 white handle 2.0mm          | 2       | https://ko.aliexpress.com/item/1005005924888103.html                                                                      |
| Battery Connector   | JST GH Horizontal 2 pin connector    | 2       | https://ko.aliexpress.com/item/1005009696968869.html                                                                                  |
| Battery             | 302035 170mAh                        | 2       | https://ko.aliexpress.com/item/4001141748407.html                                                                         |
| Trackpoint          | Sprintek SK8707-01-004               | 1       | https://www.sprintek.com/en/order/Order.aspx                                     |
| Trackpoint Screw    | m1.6x2mm                             | 4       | https://ko.aliexpress.com/item/1005005469393912.html                                                                                  |
| Trackpoint Nut      | m1.6                                 | 4       | https://ko.aliexpress.com/item/1005007593861199.html             |
| Case Heatset Insert | m2 OD3.2mm Length 2.5mm              | 10      | https://ko.aliexpress.com/item/1005003582355741.html                                                                                 |
| Case Screw          | m2 6mm                               | 10      | https://ko.aliexpress.com/item/1005006674812661.html                                                                   |
| Screen              | Nice!View                            | 2       | https://typeractive.xyz/products/nice-view                                                                         |
| Copper Wire         | 1mm (18gauge, smaller is fine)       | 1       | https://ko.aliexpress.com/item/1005007805620239.html                                                 |
| Kick stand          | Laptop Kick Stand                    | 4       | https://ko.aliexpress.com/item/1005005605228469.html                                                                             |
| USB Cable           | Toocki Type C Cable 2m               | 2       | https://ko.aliexpress.com/item/1005005642179886.html                           |
| Poron Foam Padding  | 13AC800961-C                         | 2       | https://ko.aliexpress.com/item/1005003572424518.html                     |
| Bumpons             | 8x2 Bumpons                          | 2       | https://ko.aliexpress.com/item/1005005868301896.html                                                                              |



## On using knockoff MCU
There are a bunch of NRF52840 based nice!nano knockoff boards. I have used quite a few of those for development purposes, and they work just fine. However, they are worse products overall with worse battery drain and weaker bluetooth signal, so I am using real nice!nanos for my own Benpoint.
Also, the chance of knockoff boards being dead on arrival is quite high in my experience. So please check the MCU thoroughly before committing to soldering it on. While it is possible to use a hot-air gun to desolder it, you're very likely to melt a couple of switches in the process.