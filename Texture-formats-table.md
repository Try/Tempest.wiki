NOTE: Texture can be converted to supported format, if needed

|             | Texture | RT/Depth | MSAA4 | Storage | Atomic |
|-------------|---------|----------|-------|---------|--------|
| R8          | VD      | VD       |  D    | VD      |        |
| RG8         | VD      | VD       |  D    | V       |        |
| RGB8        |         |          |       |         |        |
| RGBA8       | VD      | VD       |  D    | VD      | V      |
| R16         |         |          |       |         |        |
| RG16        |  D      |  D       |  D    |  d      |        |
| RGB16       |         |          |       |         |        |
| RGBA16      |         |          |       |         |        |
| R32F        |  D      |  D       |  D    |  D      |        |
| RG32F       | VD      | VD       | VD    |  d      |        |
| RGB32F      |  D      |  d       |  D    |         |        |
| RGBA32F     | VD      | VD       |  D    |         |        |
| Depth16     | VD      |  D       |  D    |         |        |
| Depth24x8   |  D      |  D       |  D    |         |        |
| Depth24S8   |  D      |  D       |  D    |         |        |
| DXT1        |         |          |       |         |        |
| DXT3        |         |          |       |         |        |
| DXT5        |         |          |       |         |        |
| R11G11B10UF | VD      | D        | D     | V       |        |
| RGBA16F     | VD      | D        | D     | V       |        |

https://developer.apple.com/metal/Metal-Feature-Set-Tables.pdf