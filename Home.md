# Globals

## Launch
Add `-shaderapi shaderapidx11` to command line of Garry's mod, [HLMV](https://developer.valvesoftware.com/wiki/Half-Life_Model_Viewer) or [HLMV++](https://developer.valvesoftware.com/wiki/Half-Life_Model_Viewer%2B%2B). Also in next update [Hammer++](https://ficool2.github.io/HammerPlusPlus-Website/download.html) will be get support of `-shaderapi` command. Sad, but adding of `-shaderapi` for Gmod require the Hex patch of the `launcher.dll` [#3253](https://github.com/Facepunch/garrysmod-requests/issues/3253).

## VMT Fallback
You can use [$fallbackmaterial](https://developer.valvesoftware.com/wiki/$fallbackmaterial) to get VertexLitGeneric on DX9 and PBR shader on DX11.
<br>First case of usage:
```cpp
VertexLitGeneric
{
	$basetexture "models/my_phong_tex"

	">=DX110"
	{
		$fallbackmaterial "models/my_pbr_mat" // or your LUX_Custom material
	}
}
```
Second case of usage:
```cpp
VertexLitGeneric
{
	$basetexture "models/my_phong_tex"

	">=DX110"
	{
		$tessellation "1"
	}
}
```
## Shaders
`shaderapidx11` based on [LUX shaders](https://developer.valvesoftware.com/wiki/LUX) and on ported shaders from other games.
| Shader | Description |
|---|---|
| [PBR (Strata shader)](https://developer.valvesoftware.com/wiki/PBR_(Strata_shader)) | More info on [Strata Source wiki](https://wiki.stratasource.org/material/reference/PBR). |
| [SurfaceGGX](https://developer.valvesoftware.com/wiki/SurfaceGGX) | Ported from [Day of Infamy](https://developer.valvesoftware.com/wiki/Day_of_Infamy) . Can be used without the manual fallback. Gmod already have the fallback to [VertexLitGeneric](https://developer.valvesoftware.com/wiki/VertexLitGeneric) on DX9. |
|[WorldGGX](https://developer.valvesoftware.com/wiki/WorldGGX)| Ported from [Day of Infamy](https://developer.valvesoftware.com/wiki/Day_of_Infamy) . Can be used without the manual fallback. Gmod already have the fallback to [WorldVertexTransition](https://developer.valvesoftware.com/wiki/WorldVertexTransition) on DX9. |
|[Charatcter](https://developer.valvesoftware.com/wiki/Character_(shader))||
|[Lightmapped_4WayBlend](https://developer.valvesoftware.com/wiki/Lightmapped_4WayBlend)|With 4 bumpmap support.|
| [Grass](https://developer.valvesoftware.com/wiki/Grass_(shader)) |  |
| [Infected](https://developer.valvesoftware.com/wiki/Infected_(shader)) | Ported from [L4D2](https://developer.valvesoftware.com/wiki/Left_4_Dead_2) |
| [Uber](https://github.com/Akabenko/LUX-Shaders-Custom-DX11-Gmod/wiki/Uber) | Shader from [Titanfall 2](https://developer.valvesoftware.com/wiki/Titanfall_2). Implemented as universal shader both for brushes and models, so use `$model 1` for model usage. As for Strata PBR. The shader Based on [PBR Diffuse Lighting for GGX+Smith Microsurfaces Earl Hammon, Jr. Lead Software Engineer Respawn Entertainment, LLC](https://media.gdcvault.com/gdc2017/Presentations/Hammon_Earl_PBR_Diffuse_Lighting.pdf). |

### CSM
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

[CompilePal](https://github.com/ruarai/CompilePal/releases/tag/v029) might come in handy for convenience.

List of the games with Alpha lightmap support. You can mount this games:
- [Counter-Strike:Global Offensive](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive)
- [Insurgency](https://developer.valvesoftware.com/wiki/Insurgency)
- [Day of Infamy](https://developer.valvesoftware.com/wiki/Day_of_Infamy)
- [Black Mesa](https://developer.valvesoftware.com/wiki/Black_Mesa_(Source))
- [Military Conflict: Vietnam](https://developer.valvesoftware.com/wiki/Military_Conflict:_Vietnam)
- [Tactical Intervention](https://developer.valvesoftware.com/wiki/Tactical_Intervention) (Download [Tactical Intervention Revived](https://github.com/vingard/Tactical-Intervention-Revived?tab=readme-ov-file#how-to-install))
- ~~[Counter-Strike Online 2](https://github.com/lateleite/cso2-launcher)~~ (100 [bsp format](https://developer.valvesoftware.com/wiki/BSP_(Source)) is not supported)

You can force CSM `cl_csm_enabled 2` even without alpha of lightmap, using the CSM [blending with .RGB of lightmaps from G-String by Biohazard90](https://github.com/Biohazard90/g-string_2013/blob/master/sp/src/materialsystem/stdshaders/lightmappedgeneric_ps2_3_x.h#L524). It’s not perfect and doesn’t work for all maps. It looks bad indoors.

## Image formats

| Image format | Value | Description |
|---|:---:|---|
| IMAGE_FORMAT_I8 | 5 | Used as `IMAGE_FORMAT_R8`. |
| IMAGE_FORMAT_IA88 | 6 | Fallback to `IMAGE_FORMAT_RGBA8888`. |
| IMAGE_FORMAT_P8 | 7 | Invalid. |
| IMAGE_FORMAT_A8 | 8 | `DXGI_FORMAT_A8_UNORM`. |
| IMAGE_FORMAT_BGR888_BLUESCREEEN | 9 |  |
| IMAGE_FORMAT_BGR888_BLUESCREEEN | 10 |  |
| IMAGE_FORMAT_BC1 | 13 | Same as `IMAGE_FORMAT_DXT1` on D3D9. |
| IMAGE_FORMAT_BC2 | 14 | Same as `IMAGE_FORMAT_DXT3` on D3D9. |
| IMAGE_FORMAT_BC3 | 15 | Same as `IMAGE_FORMAT_DXT5` on D3D9. |
| IMAGE_FORMAT_BGRX8888 | 16 |  |
| IMAGE_FORMAT_BGR565 | 17 |  |
| IMAGE_FORMAT_BGRX5551 | 18 |  |
| IMAGE_FORMAT_BGRA4444 | 19 |  |
| IMAGE_FORMAT_DXT1_ONEBITALPHA | 20 |  |
| IMAGE_FORMAT_BGRA5551 | 21 |  |
| IMAGE_FORMAT_UV88 | 22 |  |
| IMAGE_FORMAT_UVWQ8888 | 23 |  |
| IMAGE_FORMAT_UVLX8888 | 26 |  |
| IMAGE_FORMAT_R32F | 27 |  |
| IMAGE_FORMAT_RGB323232F | 28 | `DXGI_FORMAT_R32G32B32A32_FLOAT` |
| IMAGE_FORMAT_RGBA32323232F | 29 |  |
| IMAGE_FORMAT_RG1616F | 30 | Useful for vertex textures. Used for Velocity buffer. `IMAGE_FORMAT_RG1616F` and `IMAGE_FORMAT_RG3232F` would be a great format for Variance Shadow Maps (VSM shadow filtering), as well as for Dual paraboloid point lights. Not avable for `POSIX`. <br>VSM layers:<br>`.R` - Depth<br>`.G` - Depth^2 |
| IMAGE_FORMAT_RG3232F | 31 |  |
| IMAGE_FORMAT_RGBX8888 | 32 | |
| IMAGE_FORMAT_NV_NULL | 33 | Used as `IMAGE_FORMAT_R1`. |
| IMAGE_FORMAT_ATI1N | 34 | BC4. Two-surface ATI1N **.vtf** format. |
| IMAGE_FORMAT_ATI2N | 35 | BC5. One-surface ATI2N / DXN format. **.vtf** texture format for bump texture. Third layer should be calculated from `.xy`, but `.z` layer is always white. So you can use it in custom shaders and calculate `.z` manual, using `HLSL`. This format used 3Dc block-based compression technique: [ATI Radeon X800 3Dc™ White Paper](https://web.archive.org/web/20051030091037/http://www.ati.com/products/radeonx800/3DcWhitePaper.pdf). |
| IMAGE_FORMAT_RGBA1010102 | 36 | 10 bit-per component render targets. |
| IMAGE_FORMAT_BGRA1010102 | 37 | |
| IMAGE_FORMAT_R16F | 38 | |
| IMAGE_FORMAT_D16 | 39 | Default format for shadowmapping. |
| IMAGE_FORMAT_D15S1 | 40 | Legacy D3D9 format. Invalid. |
| IMAGE_FORMAT_D32F | 41 | Replaced invalid `IMAGE_FORMAT_D32`. |
| IMAGE_FORMAT_D24S8 | 42 | Default format for Hardware depth. |
| IMAGE_FORMAT_R24G8 | 43 | Removed `IMAGE_FORMAT_LINEAR_D24S8 `. |
| IMAGE_FORMAT_D24X8 | 44 |  |
| IMAGE_FORMAT_D32FS8X24 | 45 | Removed `IMAGE_FORMAT_D24X4S4`. |
| IMAGE_FORMAT_D24FS8 | 46 |  Invalid. |
| IMAGE_FORMAT_D16_SHADOW | 47 | Same as D16. |
| IMAGE_FORMAT_D24X8_SHADOW | 48 | Same as D24X8. |
| IMAGE_FORMAT_RGB111110F | 49 | HDR 32 bit format. Removed `IMAGE_FORMAT_LINEAR_BGRX888`.  |
| IMAGE_FORMAT_R1 | 50 | With fallback to `IMAGE_FORMAT_R8`. Removed `IMAGE_FORMAT_LINEAR_RGBA8888`. |
| IMAGE_FORMAT_RG88 | 51 | Removed `IMAGE_FORMAT_LINEAR_ABGR8888`.  |
| IMAGE_FORMAT_R9G9B9E5_SHAREDEXP | 52 | Removed `IMAGE_FORMAT_LINEAR_ARGB8888`.  |
| IMAGE_FORMAT_R16 | 53 | Removed `IMAGE_FORMAT_LINEAR_BGRA8888`. |
| IMAGE_FORMAT_R32 | 54 | Used for compute shader tonemapping from Titanfall. Removed `IMAGE_FORMAT_LINEAR_RGB888`.  |
| IMAGE_FORMAT_LINEAR_BGR888 | 55 | Invalid Xbox360 format. |
| IMAGE_FORMAT_LINEAR_BGRX5551 | 56 | Invalid Xbox360 format. |
| IMAGE_FORMAT_LINEAR_I8 | 57 | Invalid Xbox360 format. |
| IMAGE_FORMAT_LINEAR_RGBA16161616 | 58 | Invalid Xbox360 format. |
| IMAGE_FORMAT_LINEAR_A8 | 59 | Invalid Xbox360 format. |
| IMAGE_FORMAT_LINEAR_DXT1 | 60 | Invalid Xbox360 format. |
| IMAGE_FORMAT_LINEAR_DXT3 | 61 | Invalid Xbox360 format. |
| IMAGE_FORMAT_LINEAR_DXT5 | 62 | Invalid Xbox360 format. |
| IMAGE_FORMAT_LE_BGRX8888 | 63 | Invalid. |
| IMAGE_FORMAT_LE_BGRA8888 | 64 | Invalid. |
| IMAGE_FORMAT_DXT1_RUNTIME | 65 | Invalid. |
| IMAGE_FORMAT_TITANFALL_BC6H| 66 | 7.5 vtf Titanfall DX11 format. Use [MareTF](https://github.com/craftablescience/MareTF). |
| IMAGE_FORMAT_TITANFALL_BC7 | 67 | 7.5 vtf Titanfall DX11 format. |
| IMAGE_FORMAT_INTZ | 68 | Legacy format from D3D9. Non functional on D3D11. |
| IMAGE_FORMAT_R8 | 69 | 7.6 vtf Strata Source DX11 format. Use [vtfedit++](https://github.com/ficool2/VTFLib/releases). |
| IMAGE_FORMAT_BC7 | 70 | 7.6 vtf Strata Source DX11 format. |
| IMAGE_FORMAT_BC6H | 71 | 7.6 vtf Strata Source DX11 format. |
| IMAGE_FORMAT_BC6H_UNSIGNED | 72 | 7.6 vtfedit++ ficool2 format. |
| IMAGE_FORMAT_BC5 | 73 | 7.6 vtfedit++ ficool2 format. Same as ATI1N. |
| IMAGE_FORMAT_BC4 | 74 | 7.6 vtfedit++ ficool2 format. Same as ATI2N. |


## Used resources:
- https://sears2424.github.io/posts/
- https://www.dmitrex.com/publications/Enhancing%20the%20looks%20of%20Source%20Engine%20in%20Military%20Conflict%20Vietnam.pdf
- [Practical Clustered Shading](https://www.humus.name/Articles/PracticalClusteredShading.pdf)
- https://bartwronski.com/2019/09/22/local-linear-models-guided-filter/
- https://www.alexandre-pestana.com/volumetric-lights/
- https://bartwronski.com/wp-content/uploads/2014/08/bwronski_volumetric_fog_siggraph2014.pdf
- https://d29g4g2dyqv443.cloudfront.net/sites/default/files/akamai/gameworks%2Fdownloads%2Fpapers%2FNVVL%2FFast_Flexible_Physically-Based_Volumetric_Light_Scattering.pdf
- [XeGTAO](https://github.com/GameTechDev/XeGTAO)
- [Next Generation Post Processing in Call of Duty: Advanced Warfare](https://www.iryoku.com/next-generation-post-processing-in-call-of-duty-advanced-warfare/)
- [HBAO+](https://github.com/NVIDIAGameWorks/HBAOPlus)
- [Screen Space Planar Reflections in Ghost Recon Wildlands Rémi Génin](https://remi-genin.github.io/posts/screen-space-planar-reflections-in-ghost-recon-wildlands/)
- [Optimized pixel-projected reflections for planar reflectors Adam Cichocki](https://advances.realtimerendering.com/s2017/PixelProjectedReflectionsAC_v_1.92_withNotes.pdf)
- [2016 Screen Space Emissive Material](https://kosmonautblog.wordpress.com/2016/10/02/screen-space-emissive-materials/)
- [2018 Mayaux - Horizon-Based Indirect Lighting (HBIL)](https://github.com/Patapom/GodComplex/blob/master/Tests/TestHBIL/2018%20Mayaux%20-%20Horizon-Based%20Indirect%20Lighting%20(HBIL).pdf)
- https://sites.google.com/site/richgel99/?pli=1&authuser=0
- https://developer.download.nvidia.com/SDK/10.5/opengl/src/cascaded_shadow_maps/doc/cascaded_shadow_maps.pdf
- https://cdn2.unrealengine.com/Resources/files/Final_GDC2011EpicGamesDemo-1726411193.pdf
- https://momentsingraphics.de/I3D2015.html
- https://bartwronski.com/2019/09/22/local-linear-models-guided-filter/
- https://graphicsrunner.blogspot.com/2008/07/dual-paraboloid-shadow-maps.html
- https://media.gdcvault.com/gdc2017/Presentations/Hammon_Earl_PBR_Diffuse_Lighting.pdf
- https://research.activision.com/publications/2020-03/dynamic-temporal-antialiasing-and-upsampling-in-call-of-duty
- https://github.com/Facepunch/sbox-public
- https://astralcode.blogspot.com/2020/01/reverse-engineering-rendering-of.html?m=1 
- https://bartwronski.com/2017/04/02/small-float-formats-r11g11b10f-precision/
