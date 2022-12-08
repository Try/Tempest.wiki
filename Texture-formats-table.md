(WIP)
NOTE: Texture can be converted to supported format, if needed

|             | Texture | RT/Depth | MSAA4 | Storage | Atomic |
|-------------|---------|----------|-------|---------|--------|
| R8          | VD      | VD       | D     | VD      | V      |
| RG8         | VD      | D        | D     | VD      | V      |
| RGB8        |         |          |       |         |        |
| RGBA8       | VD      | VD       | D     | VD      | V      |
| R16         | D       | D        | D     | D       |        |
| RG16        | D       | D        | D     | D       |        |
| RGB16       |         |          |       |         |        |
| RGBA16      | D       | D        | D     | D       |        |
| R32F        | VD      | VD       | D     | D       | V      |
| RG32F       | VD      | VD       | D     | D       | V      |
| RGB32F      |         |          |       |         |        |
| RGBA32F     | VD      | VD       | D     | D       | V      |
| Depth16     | V       | D        | D     |         |        |
| Depth24x8   |         | D        | D     |         |        |
| Depth24S8   |         | D        | D     |         |        |
| Depth32F    | V       | D        | D     |         |        |
| DXT1        | D       |          |       |         |        |
| DXT3        | D       |          |       |         |        |
| DXT5        | D       |          |       |         |        |
| R11G11B10UF | VD      | D        | D     | D       |        |
| RGBA16F     | VD      | VD       | D     | VD      | V      |

https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/hardware-support-for-direct3d-12-0-formats  
https://developer.apple.com/metal/Metal-Feature-Set-Tables.pdf