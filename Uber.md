`Uber` is a [Pixel shader](https://developer.valvesoftware.com/wiki/Shader#Pixel_shaders) avable in [Titanfall 2](https://developer.valvesoftware.com/wiki/Titanfall_2). Ported as universal shader both for models and brushes. Use `$model 1` for model usage as on Strata PBR.

# Examples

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


