  Format  |  Import   |  Export  | Notes
----------|-----------|----------|------------------------------
STEP      |  &#10004; | &#10004; | AP203, 214, 242(some parts)
IGES      |  &#10004; | &#10004; | v5.3
BREP      |  &#10004; | &#10004; | OpenCascade native format
DXF       |  &#10004; | &#10060; |
OBJ       |  &#10004; | &#10004; | Import requires OpenCascade &#8805; v7.4.0<br>Export requires OpenCascade &#8805; v7.6.0
glTF      |  &#10004; | &#10004; | Supports 1.0, 2.0 and GLB<br>Import requires OpenCascade &#8805; v7.4.0<br>Export requires OpenCascade &#8805; v7.5.0
VRML      |  &#10004; | &#10004; | v2.0 UTF8<br>Import requires OpenCascade &#8805; v7.7.0
STL       |  &#10004; | &#10004; | ASCII/binary
PLY       |  &#10004; | &#10004; | ASCII/binary(little and big endian)<br>Colors supported<br>Point clouds supported
OFF       |  &#10004; | &#10004; | Vertex colors supported
AMF       |  &#10004; | &#10004; | Import requires Assimp library<br>Export requires [gmio](https://github.com/fougue/gmio) &#8805; v0.4.0<br>Export format is v1.2 Text/ZIP
3MF       |  &#10004; | &#10060; | Requires Assimp library
3DS       |  &#10004; | &#10060; | Requires Assimp library
FBX       |  &#10004; | &#10060; | Animations not supported<br>Requires Assimp library
Collada   |  &#10004; | &#10060; | Requires Assimp library
X3D       |  &#10004; | &#10060; | Requires Assimp library
X(DirectX)|  &#10004; | &#10060; | Animations not supported<br>Requires Assimp library
Image     |  &#10060; | &#10004; | PNG, JPEG, BMP, GIF, ...<br>See export [options](https://github.com/fougue/mayo/wiki/Export-parameters-by-CAD-format#image)

Mayo provides precise control over [import](https://github.com/fougue/mayo/wiki/Import-parameters-by-CAD-format) and [export](https://github.com/fougue/mayo/wiki/Export-parameters-by-CAD-format) with many parameters per format.