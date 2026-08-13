# STEP
Long name of this format is _STEP(ISO 10303)_.<br>
Writting files of this format is provided by class `Mayo::IO::OccStepWriter`
## Schema
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `schema` | `Enumeration` | ` AP214_IS ` | 

Version of schema used for the output STEP file<br>

List of enumerated values:
* [ ] `AP214_CD`
* [ ] `AP214_DIS`
* [ ] `AP203`
* [ ] `AP214_IS`
* [ ] `AP242_DIS`

## Length Unit
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `lengthUnit` | `Enumeration` | ` Millimeter ` | 

Defines a unit in which the STEP file should be written. If set to unit other than millimeter, the model is converted to these units during the translation<br>

List of enumerated values:
* [ ] `Undefined`
* [ ] `Micrometer`
* [ ] `Millimeter`
* [ ] `Centimeter`
* [ ] `Meter`
* [ ] `Kilometer`
* [ ] `Inch`
* [ ] `Foot`
* [ ] `Mile`

## Assembly Mode
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `assemblyMode` | `Enumeration` | ` Auto ` | 

_No description_<br>

List of enumerated values:
* [ ] `Skip`
* [ ] `Write`
* [ ] `Auto`

## Mode for Free Vertices
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `freeVertexMode` | `Enumeration` | ` Compound ` | 

Parameter to write all free vertices in one SDR (name and style of vertex are lost) or each vertex in its own SDR (name and style of vertex are exported)<br>

List of enumerated values:
* [ ] `Compound` - All free vertices are united into one compound and exported in one shape definition representation (vertex name and style are lost)
* [ ] `Single` - Each vertex is exported in its own `SHAPE DEFINITION REPRESENTATION`(vertex name and style are not lost, but the STEP file size increases)

## Write Parametric Curves
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `writeParametericCurves` | `Bool` | ` true ` | 

Indicates whether parametric curves (curves in parametric space of surface) should be written into the STEP file.
It can be disabled in order to minimize the size of the resulting file.<br>
## Write Names of sub Shapes
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `writeSubShapesNames` | `Bool` | ` false ` | 

Indicates whether to write sub-shape names to 'Name' attributes of STEP Representation Items<br>
## Author(header)
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `headerAuthor` | `String` |  | 

Author attribute in STEP header<br>
## Organization(header)
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `headerOrganization` | `String` |  | 

Organization(of author) attribute in STEP header<br>
## Originating system(header)
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `headerOriginatingSystem` | `String` | ` Open CASCADE 7.9 ` | 

Originating system attribute in STEP header<br>
## Description(header)
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `headerDescription` | `String` | ` OpenCascade Model ` | 

Description attribute in STEP header<br>
# IGES
Long name of this format is _IGES(ASME Y14.26M)_.<br>
Writting files of this format is provided by class `Mayo::IO::OccIgesWriter`
## BRep Mode
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `brepMode` | `Enumeration` | ` Faces ` | 

_No description_<br>

List of enumerated values:
* [ ] `Faces` - OpenCascade TopoDS_Faces will be translated into IGES 144 (Trimmed Surface) entities, no BRep entities will be written to the IGES file
* [ ] `BRep` - OpenCascade TopoDS_Faces will be translated into IGES 510 (Face) entities, the IGES file will contain BRep entities

## Plane Mode
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `planeMode` | `Enumeration` | ` Plane ` | 

Indicates if planes should be saved as Bsplines or Planes (type 108). Writing p-curves on planes is disabled<br>

List of enumerated values:
* [ ] `Plane`
* [ ] `BSpline`

## Length Unit
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `lengthUnit` | `Enumeration` | ` Millimeter ` | 

_No description_<br>

List of enumerated values:
* [ ] `Undefined`
* [ ] `Micrometer`
* [ ] `Millimeter`
* [ ] `Centimeter`
* [ ] `Meter`
* [ ] `Kilometer`
* [ ] `Inch`
* [ ] `Foot`
* [ ] `Mile`

# STL
Long name of this format is _STL(STereo-Lithography)_.<br>
Writting files of this format is provided by class `Mayo::IO::OccStlWriter`
## Target Format
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `targetFormat` | `Enumeration` | ` Binary ` | 

_No description_<br>

List of enumerated values:
* [ ] `Ascii`
* [ ] `Binary`

# VRML
Long name of this format is _VRML(ISO/CEI 14772-2)_.<br>
Writting files of this format is provided by class `Mayo::IO::OccVrmlWriter`
## Shape Representation
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `shapeRepresentation` | `Enumeration` | ` BothRepresentation ` | 

_No description_<br>

List of enumerated values:
* [ ] `ShadedRepresentation`
* [ ] `WireFrameRepresentation`
* [ ] `BothRepresentation`

# GLTF
Long name of this format is _glTF(GL Transmission Format)_.<br>
Writting files of this format is provided by class `Mayo::IO::OccGltfWriter`
## Input Coordinate System
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `inputCoordinateSystem` | `Enumeration` | ` Undefined ` | 

Source coordinate system transformation<br>

List of enumerated values:
* [ ] `Undefined`
* [ ] `posYfwd_posZup`
* [ ] `negZfwd_posYup`

## Output Coordinate System
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `outputCoordinateSystem` | `Enumeration` | ` negZfwd_posYup ` | 

Target coordinate system transformation<br>

List of enumerated values:
* [ ] `Undefined`
* [ ] `posYfwd_posZup`
* [ ] `negZfwd_posYup`

## Transformation Format
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `transformationFormat` | `Enumeration` | ` Compact ` | 

Preferred transformation format for writing into glTF file<br>

List of enumerated values:
* [ ] `Compact` - Automatically choose most compact representation between Mat4 and TRS
* [ ] `Mat4` - 4x4 transformation matrix
* [ ] `TRS` - Transformation decomposed into Translation vector, Rotation quaternion and Scale factor(T * R * S)

## Target Format
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `format` | `Enumeration` | ` Binary ` | 

_No description_<br>

List of enumerated values:
* [ ] `Json`
* [ ] `Binary`

## Force UV Export
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `forceExportUV` | `Bool` | ` false ` | 

Export UV coordinates even if there is no mapped texture<br>
## Node Name Format
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `nodeNameFormat` | `Enumeration` | ` ProductOrInstance ` | 

Name format for exporting nodes<br>

List of enumerated values:
* [ ] `Empty`
* [ ] `Product`
* [ ] `Instance`
* [ ] `InstanceOrProduct`
* [ ] `ProductOrInstance`
* [ ] `ProductAndInstance`

## Mesh Name Format
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `meshNameFormat` | `Enumeration` | ` Product ` | 

Name format for exporting meshes<br>

List of enumerated values:
* [ ] `Empty`
* [ ] `Product`
* [ ] `Instance`
* [ ] `InstanceOrProduct`
* [ ] `ProductOrInstance`
* [ ] `ProductAndInstance`

## Embed Textures
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `embedTextures` | `Bool` | ` true ` | 

Write image textures into target file.

If set to `false` then texture images will be written as separate files.

Applicable only if option `Target Format` is set to `Binary`<br>
## Merge Faces
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `mergeFaces` | `Bool` | ` false ` | 

Merge faces within a single part.

May reduce JSON size thanks to smaller number of primitive arrays<br>
## Keep 16bit Indices
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `keepIndices16b` | `Bool` | ` false ` | 

Prefer keeping 16-bit indexes while merging face.

May reduce binary data size thanks to smaller triangle indexes.

Applicable only if option `Merge Faces` is on<br>
# OBJ
Long name of this format is _Wavefront OBJ_.<br>
Writting files of this format is provided by class `Mayo::IO::OccObjWriter`
## Input Coordinate System
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `inputCoordinateSystem` | `Enumeration` | ` Undefined ` | 

Source coordinate system transformation<br>

List of enumerated values:
* [ ] `Undefined`
* [ ] `posYfwd_posZup`
* [ ] `negZfwd_posYup`

## Output Coordinate System
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `outputCoordinateSystem` | `Enumeration` | ` negZfwd_posYup ` | 

Target coordinate system transformation<br>

List of enumerated values:
* [ ] `Undefined`
* [ ] `posYfwd_posZup`
* [ ] `negZfwd_posYup`

# PLY
Long name of this format is _Polygon File Format_.<br>
Writting files of this format is provided by class `Mayo::IO::PlyWriter`
## targetFormat
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `targetFormat` | `Enumeration` | ` Binary ` | 

_No description_<br>

List of enumerated values:
* [ ] `Ascii`
* [ ] `Binary`

## writeColors
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `writeColors` | `Bool` | ` true ` | 

_No description_<br>
## defaultColor
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `defaultColor` | `RGB Color` | ` #868686 ` | 

_No description_<br>
## comment
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `comment` | `String` |  | 

Line that will appear in header<br>
# Image
Writting files of this format is provided by class `Mayo::IO::ImageWriter`
## Width
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `width` | `Int` | ` 128 ` | 

Image width in pixels<br>
## Height
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `height` | `Int` | ` 128 ` | 

Image height in pixels<br>
## Background Color Start
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `backgroundColorStart` | `RGB Color` | ` #000000 ` | 

Start color of the image background gradient<br>
## Background Color End
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `backgroundColorEnd` | `RGB Color` | ` #000000 ` | 

End color of the image background gradient<br>
## Background Gradient Fill
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `backgroundGradientFill` | `Enumeration` | ` None ` | 

Type of gradient fill for the image background<br>

List of enumerated values:
* [ ] `None` - No gadient fill, single color background
* [ ] `Horizontal` - Gradient directed from left to right
* [ ] `Vertical` - Gradient directed from top to bottom
* [ ] `DiagonalTopLeftBottomRight` - Gradient directed from top left corner to bottom right
* [ ] `DiagonalTopRightBottomLeft` - Gradient directed from top right corner to bottom left
* [ ] `Radial` - Gradient directed from center in all directions forming concentric circles

## Camera Orientation
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `cameraOrientation` | `3D Vector` | ` 1, -1, 1 ` | 

Camera orientation expressed in Z-up convention as a unit vector<br>
## Camera Projection
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `cameraProjection` | `Enumeration` | ` Orthographic ` | 

Camera projection type, specifies how the 3D scene is projected onto a 2D image for display<br>

List of enumerated values:
* [ ] `Perspective`
* [ ] `Orthographic`

## Display Mode for Shape Objects
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `GraphicsShapeObjectDriver_displayMode` | `Enumeration` | ` ShadedWithFaceBoundary ` | 

Graphics display mode for the objects of type `Shape`<br>

List of enumerated values:
* [ ] `Wireframe`
* [ ] `HiddenLineRemoval`
* [ ] `Shaded`
* [ ] `ShadedWithFaceBoundary`

## Display Mode for Mesh Objects
| Key | Type | Default value |
| --- | ---- |:-------------:|
| `GraphicsMeshObjectDriver_displayMode` | `Enumeration` | ` Shaded ` | 

Graphics display mode for the objects of type `Mesh`<br>

List of enumerated values:
* [ ] `Wireframe`
* [ ] `Shaded`
* [ ] `Shrink`
