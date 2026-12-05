shaderapidx11 support [Env_cascade_light](https://developer.valvesoftware.com/wiki/Env_cascade_light) as CS:GO/INS2 style `cl_csm_enabled 1`. And require the alpha of lightmaps.
You can compile the map with alpha of lightmap, using [VRAD++ by ficool2](https://ficool2.github.io/HammerPlusPlus-Website/tools.html), using `-lightmapformat rgbeastyle3 -propalpha`. The final command line for VRAD++:
```
-final -both -StaticPropPolys -StaticPropLighting -lightmapformat rgbeastyle3 -propalpha -textureshadows -noskyboxrecurse
```
| -lightmapformat | Description |
|---|---|
| rgbea | plus alpha |
| rgbea3 | plus alpha per bump |
| rgbeastyle3 | plus alpha per bump per style |

[CompilePal](https://github.com/ruarai/CompilePal/releases) might come in handy for convenience.

List of the games with Alpha lightmap support. You can mount this games:
- [Counter-Strike:Global Offensive](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive)
- [Insurgency](https://developer.valvesoftware.com/wiki/Insurgency)
- [Day of Infamy](https://developer.valvesoftware.com/wiki/Day_of_Infamy)
- [Black Mesa](https://developer.valvesoftware.com/wiki/Black_Mesa_(Source))
- [Military Conflict: Vietnam](https://developer.valvesoftware.com/wiki/Military_Conflict:_Vietnam)
- [Military Conflict: Vietnam](https://developer.valvesoftware.com/wiki/Military_Conflict:_Vietnam)
- [Blade Symphony](https://store.steampowered.com/app/225600/Blade_Symphony/)
- [Tactical Intervention](https://developer.valvesoftware.com/wiki/Tactical_Intervention) (Download [Tactical Intervention Revived](https://github.com/vingard/Tactical-Intervention-Revived?tab=readme-ov-file#how-to-install))
- ~~[Counter-Strike Online 2](https://developer.valvesoftware.com/wiki/Counter-Strike_Online_2)~~ ([Unofficial CSO2](https://github.com/lateleite/cso2-launcher)) - 100 [bsp format](https://developer.valvesoftware.com/wiki/BSP_(Source)) is not supported by Gmod.

You can force CSM `cl_csm_enabled 2` even without alpha of lightmap, using the CSM [blending with .RGB of lightmaps from G-String by Biohazard90](https://github.com/Biohazard90/g-string_2013/blob/master/sp/src/materialsystem/stdshaders/lightmappedgeneric_ps2_3_x.h#L524). It’s not perfect and doesn’t work for all maps. It looks bad indoors.