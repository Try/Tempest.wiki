NOTE: Texture can be converted to supported format, if needed

|             | Texture | RT/Depth | MSAA4 | Storage | Atomic |
|-------------|---------|----------|-------|---------|--------|
| R8          | VD      | VD       | D     | VD      |        |
| RG8         | VD      | VD       | D     | V       |        |
| RGB8        |         |          |       |         |        |
| RGBA8       | VD      | VD       | D     | VD      | V      |
| R16         |         |          |       |         |        |
| RG16        | D       | D        | D     | d       |        |
| RGB16       |         |          |       |         |        |
| RGBA16      |         |          |       |         |        |
| R32F        | D       | D        | D     | D       |        |
| RG32F       |         |          |       |         |        |
| RGB32F      |         |          |       |         |        |
| RGBA32F     |         |          |       |         |        |
| Depth16     |         |          |       |         |        |
| Depth24x8   |         |          |       |         |        |
| Depth24S8   |         |          |       |         |        |
| DXT1        |         |          |       |         |        |
| DXT3        |         |          |       |         |        |
| DXT5        |         |          |       |         |        |
| R11G11B10UF | VD      | D        | D     | V       |        |
| RGBA16F     | VD      | D        | D     | V       |        |

https://developer.apple.com/metal/Metal-Feature-Set-Tables.pdf