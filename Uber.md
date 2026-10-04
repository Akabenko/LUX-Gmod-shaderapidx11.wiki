`Uber` is a [Pixel shader](https://developer.valvesoftware.com/wiki/Shader#Pixel_shaders) avable in [Titanfall 2](https://developer.valvesoftware.com/wiki/Titanfall_2). Ported as universal shader both for models and brushes. Use `$model 1` for model usage as on Strata PBR. The shader Based on white paper [PBR Diffuse Lighting for GGX+Smith Microsurfaces Earl Hammon, Jr. Lead Software Engineer Respawn Entertainment, LLC](https://media.gdcvault.com/gdc2017/Presentations/Hammon_Earl_PBR_Diffuse_Lighting.pdf).

> **`Added on shaderapidx11`** marks a parameter that stock Titanfall does not have.

> [Titanfall 1](https://developer.valvesoftware.com/wiki/Titanfall) ships no separate gloss map. Its materials name the `_spc` file for both reflection tint.

## Examples

```cpp
"Uber"
{
	"$albedoTexture" "models/robots/agp/agp_hemlok_col"
	"$normalTexture" "models/robots/agp/agp_hemlok_nml"
	"$specTexture" "models/robots/agp/agp_hemlok_spc"
	"$glossTexture" "models/robots/agp/agp_hemlok_spc"
	"$glossScale" 1.0
	"$model" 1
	"$envmap" "env_cubemap"
}
```


## Supported Parameters

### Textures

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$albedoTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Albedo, RGB. Aliased with [`$basetexture`](https://developer.valvesoftware.com/wiki/$basetexture) both ways: set either and the other follows. Unset binds white. |
| `$normalTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Normal map. Unset binds a flat normal. See [Configuring the textures](#configuring-the-textures). |
| `$glossTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Gloss in red. Roughness is `1 - gloss`, floored at 0.04. Unset binds grey. |
| `$specTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Specular reflectance at normal incidence, F0, RGB. Unset binds black, which means no direct specular and no reflection. |
| `$emissiveTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Emitted radiance, RGB. Enables the emissive path. |
| `$emissiveMultiplyTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Multiplies `$emissiveTexture`. Unset binds white. |
| `$aoTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Ambient occlusion in red. |
| `$cavityTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Cavity occlusion in red. |
| `$opacityMultiplyTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Multiplies the surface opacity. |
| [`$bumpmap`](https://developer.valvesoftware.com/wiki/$bumpmap) | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Alias of `$normalTexture`, for materials written for Source. `Added on shaderapidx11` |
| `$bumpframe` | [int](https://developer.valvesoftware.com/wiki/Integer) | `0` | Frame number for the normal map. |

### Surface response

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$glossScale` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | Scales the sampled gloss before it becomes roughness. Titanfall samples gloss raw; this exists because Source-authored gloss maps are not in its range. `Added on shaderapidx11` |
| `$glossBias` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | Added to the sampled gloss before it becomes roughness. `Added on shaderapidx11` |
| `$specTint` | vector3 | `[1 1 1]` | Tints F0. `Added on shaderapidx11` |
| `$aoStrength` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | How much `$aoTexture` occludes. `0` disables its effect. `Added on shaderapidx11` |
| `$cavityStrength` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | How much `$cavityTexture` occludes. `Added on shaderapidx11` |
| `$maxLightingValue` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | Soft ceiling on the shaded result. `0` disables the clamp. In Titanfall this is a per-camera engine constant, not a material parameter. `Added on shaderapidx11` |
| `$foliage` | [bool](https://developer.valvesoftware.com/wiki/Boolean) | `0` | Two-sided lighting for vegetation: the shading normal follows the visible face. Models only. `Added on shaderapidx11` |

### Emissive

There is no [`$selfillum`](https://developer.valvesoftware.com/wiki/$selfillum) on this shader and
`MATERIAL_VAR_SELFILLUM` is not read. Emission is
`$emissiveTexture * $emissiveMultiplyTexture * $emissiveTint * $emissiveScale`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$emissiveTint` | vector3 | `[0 0 0]` | Emissive tint. **The default is black, so a material that sets `$emissiveTexture` and not this one does not glow.** |
| `$emissiveScale` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | Scales the emitted radiance. `Added on shaderapidx11` |
| `$emissiveTextureTransform` | matrix | from [`$basetexturetransform`](https://developer.valvesoftware.com/wiki/$basetexturetransform) | Transforms the emissive texture. `Added on shaderapidx11` |
| `$useAlphaModulateEmissive` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | Blends in the emissive edge fade. `0` ignores the three below. |
| `$emissiveEdgeFadeExponent` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | Exponent of the emissive edge fade. |
| `$emissiveEdgeFadeInner` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | N·V where the emissive edge fade begins. |
| `$emissiveEdgeFadeOuter` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | N·V where the emissive edge fade ends. |

### Opacity and alpha

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$opacity` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | Surface opacity, multiplied onto the albedo alpha. |
| [`$alphatestreference`](https://developer.valvesoftware.com/wiki/$alphatestreference) | [float](https://developer.valvesoftware.com/wiki/Float) | `0.7` | Alpha below this is discarded when [`$alphatest`](https://developer.valvesoftware.com/wiki/$alphatest) is set. 0.7 is stock Source's own default too; Titanfall cuts thinner, so an alpha-cut wire or grate usually wants `0.5`. |
| `$useAlphaModulateSpecular` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | Blends in the alpha edge fade. `0` ignores the three below. |
| `$alphaEdgeFadeExponent` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | Exponent of the alpha edge fade. |
| `$alphaEdgeFadeInner` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | N·V where the alpha edge fade begins. |
| `$alphaEdgeFadeOuter` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | N·V where the alpha edge fade ends. |

### Second layer

Brushes only, and only when `$albedo2Texture` is set.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$layerBlendTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Blend ramp between layer 1 and layer 2, red. Unset binds black, which is layer 1 everywhere. |
| `$layerBlendRamp` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | Hardness of the blend. Higher narrows the transition. |
| `$albedo2Texture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Layer 2 albedo. Enables the layer. |
| `$normal2Texture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Layer 2 normal map. Unset binds a flat normal. |
| `$gloss2Texture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Layer 2 gloss. Unset binds grey. |
| `$spec2Texture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Layer 2 F0. Unset binds black. |
| `$albedo2TextureTransform` | matrix | from [`$basetexturetransform`](https://developer.valvesoftware.com/wiki/$basetexturetransform) | Transforms the layer 2 textures. `Added on shaderapidx11` |

### Environment map

| Parameter | Type | Default | Description |
|---|---|---|---|
| [`$envmap`](https://developer.valvesoftware.com/wiki/$envmap) | [texture](https://developer.valvesoftware.com/wiki/Texture) | `env_cubemap` | Reflection cubemap. Seeded to `env_cubemap` when undefined, so reflections are on unless the material says otherwise. The sentinel resolves per model instance at bind time. |
| `$envmapframe` | [int](https://developer.valvesoftware.com/wiki/Integer) | `0` | Cubemap frame number. |
| [`$envmaptint`](https://developer.valvesoftware.com/wiki/$envmaptint) | RGB matrix | `[1 1 1]` | Reflection tint. |
| `$envmaplightscale` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | How much the lightmap drives the reflection. `0` leaves the reflection unscaled. In Titanfall the same idea is a per-camera engine constant. `Added on shaderapidx11` |
| `$envmaplightscaleminmax` | vector2 | `[0 1]` | Low and high threshold of that lightmap window. `Added on shaderapidx11` |

### Detail

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$detailTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Detail texture, multiplied into the albedo at 2×. Enables the detail path. |
| `$detailNormalTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Detail normal map, added as a slope offset. Unset binds a flat normal. |
| `$detailMaskTexture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | Mask for the detail layer, red. Unset binds white, which is full detail. |
| `$detailTextureTransform` | matrix | from [`$basetexturetransform`](https://developer.valvesoftware.com/wiki/$basetexturetransform) | Transforms the detail texture. This is what scales detail here — see [`$detailscale`](https://developer.valvesoftware.com/wiki/$detailscale) under [Registered but not consumed](#registered-but-not-consumed). `Added on shaderapidx11` |

### Tree sway

Models only, and only when [`$treeSway`](https://developer.valvesoftware.com/wiki/$treeSway) is
non-zero. These are stock Source parameters and behave as they do there; Titanfall has no such
feature, so every one of them is `Added on shaderapidx11`.

| Parameter | Type | Default |
|---|---|---|
| [`$treeSway`](https://developer.valvesoftware.com/wiki/$treeSway) | [int](https://developer.valvesoftware.com/wiki/Integer) | `0` |
| `$treeswayheight` | [float](https://developer.valvesoftware.com/wiki/Float) | `1000.0` |
| `$treeswaystartheight` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.1` |
| `$treeswayradius` | [float](https://developer.valvesoftware.com/wiki/Float) | `300.0` |
| `$treeswaystartradius` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.2` |
| `$treeswayspeed` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` |
| `$treeswayspeedhighwindmultiplier` | [float](https://developer.valvesoftware.com/wiki/Float) | `2.0` |
| `$treeswaystrength` | [float](https://developer.valvesoftware.com/wiki/Float) | `10.0` |
| `$treeswayscrumblespeed` | [float](https://developer.valvesoftware.com/wiki/Float) | `5.0` |
| `$treeswayscrumblestrength` | [float](https://developer.valvesoftware.com/wiki/Float) | `10.0` |
| `$treeswayscrumblefrequency` | [float](https://developer.valvesoftware.com/wiki/Float) | `12.0` |
| `$treeswayfalloffexp` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.5` |
| `$treeswayscrumblefalloffexp` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` |
| `$treeswayspeedlerpstart` | [float](https://developer.valvesoftware.com/wiki/Float) | `3.0` |
| `$treeswayspeedlerpend` | [float](https://developer.valvesoftware.com/wiki/Float) | `6.0` |

### Output

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$linearwrite` | [bool](https://developer.valvesoftware.com/wiki/Boolean) | `0` | Disables the sRGB conversion of the shader result. `Added on shaderapidx11` |

## Material flags

| Flag | Effect |
|---|---|
| [`$model`](https://developer.valvesoftware.com/wiki/$model) | Picks the model path: ambient cube plus up to four engine lights, hardware skinning. Unset means a brush — bumped lightmap, and the second layer becomes available. |
| [`$alphatest`](https://developer.valvesoftware.com/wiki/$alphatest) | Discards pixels whose opacity is below `$alphatestreference`. The surface stays opaque and keeps writing depth. |
| [`$translucent`](https://developer.valvesoftware.com/wiki/$translucent) | Alpha blending with depth writes off, matching the sort the engine has already chosen. `$pretendtranslucent` excludes a material from this. |
| [`$nocull`](https://developer.valvesoftware.com/wiki/$nocull) | Draws both faces. |
| [`$additive`](https://developer.valvesoftware.com/wiki/$additive) | Additive blending. |
| [`$color`](https://developer.valvesoftware.com/wiki/$color), `$color2`, [`$alpha`](https://developer.valvesoftware.com/wiki/$alpha), `$alpha2` | Modulate the result as on any Source material. |
| [`$surfaceprop`](https://developer.valvesoftware.com/wiki/$surfaceprop) | Physical surface, as everywhere else. |

Clustered lights, MSM local shadows and the cascaded sun shadow apply to models and brushes alike.

## Configuring the textures

| Texture | Channels |
|---|---|
| `$albedoTexture` | RGB albedo, alpha is opacity |
| `$normalTexture` | Red and green only, as a slope — see below. Blue is **never sampled** |
| `$glossTexture` | Red: gloss. Roughness is `1 - gloss`, floored at 0.04 |
| `$specTexture` | RGB: F0, the specular reflectance at normal incidence |
| `$aoTexture`, `$cavityTexture`, `$detailMaskTexture`, `$layerBlendTexture` | Red |
| `$emissiveTexture` | RGB radiance |

### The normal map is a slope

Only red and green are read: `n.xy = tex.xy * 2.867661 - 1.439453`, and z is implicitly 1 before the
normalize. Because blue is never sampled, a two-channel BC5 / ATI2N map works. A conventional Source
unit normal map is read about 1.43× steeper here than under
[VertexLitGeneric](https://developer.valvesoftware.com/wiki/VertexLitGeneric), and its stored z is
ignored.

> Respawn writes [VTF](https://developer.valvesoftware.com/wiki/Valve_Texture_Format) image format id
> **34** for BC5 where Source numbers it **37**. A `.vtf` left at 34 is read as a depth format and does
> not load.

## Registered but not consumed

Accepted so a ported Titanfall material loads without a warning and a Source material can be moved
onto this shader unedited, but **this build does not read them**. Setting one has no effect.

| Parameter | Type | Default | Note |
|---|---|---|---|
| `$albedoTint` | vector3 | `[1 1 1]` | Use [`$color`](https://developer.valvesoftware.com/wiki/$color) instead. |
| `$shadowBias` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | Normal-offset bias for the sun cascade. |
| `$uvDistortionTexture`, `$uvDistortion2Texture` | [texture](https://developer.valvesoftware.com/wiki/Texture) | none | |
| `$uvDistortionIntensity`, `$uvDistortion2Intensity` | vector2 | `[0 0]` | |
| `$uv1RotScaleX`, `$uv1RotScaleY`, `$uv1Translate` | vector2 | `[1 0]`, `[0 1]`, `[0 0]` | Titanfall's own UV transform rows. Use [`$basetexturetransform`](https://developer.valvesoftware.com/wiki/$basetexturetransform). |
| `$uv2RotScaleX`, `$uv2RotScaleY`, `$uv2Translate` | vector2 | same | |
| `$uv3RotScaleX`, `$uv3RotScaleY`, `$uv3Translate` | vector2 | same | |
| `$alphaDistanceFadeScale`, `$alphaDistanceFadeBias` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | |
| `$aspectRatioMulV` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | |
| `$fogColorFactor` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | Reaches the pixel shader, nothing reads it there. |
| `$perfGloss` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | Titanfall's performance-view override. |
| `$perfSpecColor` | vector3 | `[0 0 0]` | Likewise. |
| `$dofOpacityLuminanceScale` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | |
| `$dofEnable` | [int](https://developer.valvesoftware.com/wiki/Integer) | `1` | |
| `$useDitherFade` | [int](https://developer.valvesoftware.com/wiki/Integer) | `0` | |
| `$shadowMode` | [int](https://developer.valvesoftware.com/wiki/Integer) | `0` | Titanfall's VSM/CSM write mode. |
| `$vsm` | [bool](https://developer.valvesoftware.com/wiki/Boolean) | `0` | Write VSM moments instead of depth. |
| `$vsmScale` | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | |
| `$tsaaResponsive` | [int](https://developer.valvesoftware.com/wiki/Integer) | `0` | |
| `$tsaaDepthAlphaThreshold` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.9` | |
| `$tsaaMotionAlphaThreshold` | [float](https://developer.valvesoftware.com/wiki/Float) | `0.9` | |
| `$tsaaMotionAlphaRamp` | [float](https://developer.valvesoftware.com/wiki/Float) | `10.0` | |
| `$allowOverbright` | [int](https://developer.valvesoftware.com/wiki/Integer) | `0` | Allow modulated colour above 1.0. |
| `$bumptransform` | matrix | from [`$basetexturetransform`](https://developer.valvesoftware.com/wiki/$basetexturetransform) | The normal map follows `$basetexturetransform`. |
| [`$detailscale`](https://developer.valvesoftware.com/wiki/$detailscale) | [float](https://developer.valvesoftware.com/wiki/Float) | `4.0` | **Works in stock Source, inert here.** Scale detail with `$detailTextureTransform`. `Added on shaderapidx11` |
| [`$envmapcontrast`](https://developer.valvesoftware.com/wiki/$envmapcontrast) | [float](https://developer.valvesoftware.com/wiki/Float) | `0.0` | **Works in stock Source, inert here.** |
| [`$envmapsaturation`](https://developer.valvesoftware.com/wiki/$envmapsaturation) | [float](https://developer.valvesoftware.com/wiki/Float) | `1.0` | **Works in stock Source, inert here.** |
| `$allowdiffusemodulation` | [int](https://developer.valvesoftware.com/wiki/Integer) | `1` | **Works in stock Source, inert here:** per-instance modulation always applies. |

## Configuring the textures

Channels the shader actually samples, and the format to author each map in. The **measured in
Titanfall** rows count the `.vtf` files of that role in Titanfall 1's own content, as a sanity check on
what the game itself ships.

### $albedoTexture

| Channel/Info | Data |
|---|---|
| RGB | Albedo |
| Alpha | Opacity. Multiplied by `$opacity`, and it is what [`$alphatest`](https://developer.valvesoftware.com/wiki/$alphatest) cuts against |
| Format | DXT1 when opaque, DXT5 when the alpha is used |
| Measured in Titanfall | 103 DXT1, 17 DXT5 |

### $normalTexture

| Channel/Info | Data |
|---|---|
| Red | X slope |
| Green | Y slope |
| Blue | **Never sampled.** Z is implicitly 1 |
| Alpha | Unused |
| Format | ATI2N for a two-channel map, DXT1 or DXT5 for three |
| Measured in Titanfall | 62 DXT1, 38 ATI2N |

The slope is `n.xy = tex.xy * 2.867661 - 1.439453`, z implicitly 1 before the normalize. A conventional
Source unit normal map is therefore read about 1.43× steeper here than under
[VertexLitGeneric](https://developer.valvesoftware.com/wiki/VertexLitGeneric), and its stored z is
ignored.

> Titanfall and Source disagree on the [VTF](https://developer.valvesoftware.com/wiki/Valve_Texture_Format)
> image format id for ATI2N. A map taken straight out of the game keeps Titanfall's id, which Source
> reads as a depth format, and the texture does not load until the id is remapped.

### $glossTexture

| Channel/Info | Data |
|---|---|
| Red | Gloss. Roughness is `1 - gloss`, floored at 0.04, scaled first by `$glossScale` and `$glossBias` |
| Green, Blue, Alpha | Unused |
| Format | DXT1 |

> Titanfall 1 ships no separate gloss map. Its materials name the `_spc` file for both reflection tint
> and shininess, and 90 of its 99 `_spc` maps are DXT5 with a non-constant alpha — the shininess lives
> in that alpha. This shader reads gloss from **red**, so pointing `$glossTexture` at a `_spc` file
> reads the red of the specular tint instead of the shininess.

### $specTexture

| Channel/Info | Data |
|---|---|
| RGB | F0, the specular reflectance at normal incidence. Tinted by `$specTint` |
| Alpha | Unused by this shader |
| Format | DXT1, or DXT5 if the alpha carries a shininess map for another shader |
| Measured in Titanfall | 90 DXT5, 9 DXT1 |

### $emissiveTexture and $emissiveMultiplyTexture

| Channel/Info | Data |
|---|---|
| RGB | Emitted radiance, and a per-pixel multiplier on it |
| Alpha | Unused |
| Format | DXT1 |
| Measured in Titanfall | 35 DXT1 across its `_ilm` and `_glw` maps |

`$emissiveTint` defaults to `[0 0 0]`, so a material with an emissive texture and no tint does not glow.

### $aoTexture, $cavityTexture, $opacityMultiplyTexture, $detailMaskTexture, $layerBlendTexture

| Channel/Info | Data |
|---|---|
| Red | The value. Occlusion, opacity multiplier, detail mask or layer blend ramp |
| Green, Blue, Alpha | Unused |
| Format | DXT1 |

### $detailTexture

| Channel/Info | Data |
|---|---|
| RGB | Multiplied into the albedo at 2×, so 128 grey leaves the albedo unchanged |
| Alpha | Unused |
| Format | DXT1 |

### $detailNormalTexture

| Channel/Info | Data |
|---|---|
| Red, Green | Slope offset added around 0.5 to the base normal before it is decoded |
| Blue | Added and then discarded with the base normal's blue |
| Format | ATI2N, DXT1 or DXT5 |

### Second layer, brushes only

| Texture | Channels | Format |
|---|---|---|
| `$albedo2Texture` | RGB albedo, alpha opacity | DXT1, or DXT5 with alpha |
| `$normal2Texture` | Red and green as a slope, blue never sampled | ATI2N or DXT1 |
| `$gloss2Texture` | Red | DXT1 |
| `$spec2Texture` | RGB F0 | DXT1 |
| `$layerBlendTexture` | Red, the blend ramp | DXT1 |
