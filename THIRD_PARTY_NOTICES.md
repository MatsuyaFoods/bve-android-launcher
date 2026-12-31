# Third-party notices

This project is an overlay on Winlator. The base is fetched at build time
from `brunodev85/winlator-app` at commit
`6179f856dc9b16f6c632e4d9ca2691180af0d181` (Winlator 11.3 era).

| Component | Licence | Upstream |
|---|---|---|
| Winlator | LGPL-2.1 | https://github.com/brunodev85/winlator-app |
| Wine | LGPL-2.1 | https://www.winehq.org/ |
| Box64 / Box86 | MIT | https://github.com/ptitSeb/box64 |
| Mesa (Turnip) | MIT (largely) | https://www.mesa3d.org/ |
| DXVK | zlib | https://github.com/doitsujin/dxvk |
| VKD3D-Proton | LGPL-2.1 | https://github.com/HansKristian-Work/vkd3d-proton |

## Not included

The following are NOT bundled in this repository or in the APK:

- BVE Trainsim (BVE5 / BVE6) — user supplies the official ZIP / extracted folder
- Route, train, and sound data — user supplies them
- Microsoft DirectX End-User Runtime, SlimDX Runtime, .NET Framework — user installs them inside the Wine prefix
- BveEX — third-party loader by automatic9045, PolyForm Noncommercial License 1.0.0, user-supplied only
