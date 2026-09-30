# Globals

### VMT Fallback
```c
VertexLitGeneric
{
$basetexture "models/my_phong_tex"

">=DX110"
{
$fallbackmaterial "models/my_pbr_mat"
}

}
```