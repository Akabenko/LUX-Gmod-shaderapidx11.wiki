# Globals

### VMT Fallback
```cpp
VertexLitGeneric
{
	$basetexture "models/my_phong_tex"

	">=DX110"
	{
		$fallbackmaterial "models/my_pbr_mat"
	}
}
```