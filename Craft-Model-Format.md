# CRFT/CPLX/SHIP Craft Model Format

The CRFT format defines the ship models in the 1993 Floppy version of X-wing. The CPLX format defines the ship models in the 1994 CD-ROM version of X-wing. The CPLX format is an extension to the CRFT format. The SHIP format is used for TIE Fighter and is another extension of the formats.
Most of the models are found in the `RESOURCE\SPECIES.LFD` file as either CRFT- or CPLX- type records (see the LFD format documented earlier). In the X-Wing games, the B-wing is stored in a separate file, `RESOURCE\BWING.CFT`.

## Header (CRFT/CPLX only)
Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | `int16` (2 bytes) | Data length | Total length of the model record, less these two bytes
2 | `int8` (1 byte) | Section Count |
3 | 1 byte | CRFT: (unknown); CPLX: Shading Record Count | Always 0 for CRFT

## Header (SHIP only)
Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | `int16` (2 bytes) | Data length | Total length of the model record, less these two bytes
2 | 30 bytes | Unknown |
32 | `int8` (1 byte) | Section count
33 | `int8` (1 byte) | Shading Set Count | Number of shading sets, perhaps the equivalent of LOD for shading
34 | 2 bytes | Unknown |

### Shading Set Offsets Records (SHIP format only)
Repeats **Shading Set** Count times

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | `int16` (2 bytes) | Shading set offset | Relative to byte 0 of this record
2 | 4 bytes | Distance? |

## Extended Section Info (SHIP format only)
Immediately following the **Shading Set Offset** records, there will be the extended hardpoint info
Repeats **Section Count** times

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | int16 (2 bytes) | Section Type |
2 | 41 bytes | Unknown |
43 | 1 byte | Hardpoint Count |
44 | int16 (2 bytes) | Section Offset | Offset from byte 0 of this Extended Section Info record; points to the start of the related Section record (LOD Offsets)
46 | int16 (2 bytes) | Hardpoint Offset | Offset from byte 0 of this Extended Section Info record; points to the start of the hardpoints for this section
48 | 16 bytes | Unknown

### Hardpoint (SHIP format only)
Pointed to by the Extended Section Info **Hardpoint Offset** that contains these hardpoints
Repeats **Hardpoint Count** times for each section

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | int16 (2 bytes) | Hardpoint Type |
2 | Vector (6 bytes) | Position | Position of the hardpoint; note that this vector does not need to be converted for use in Unity, unlike the other vectors. It does need to be scaled.
8 | 4 bytes | Unknown |
12 | 1 byte | Accumulator / Missile count? |
13 | 3 bytes | Unknown |

## Shading
### Shading Sets (SHIP format only)
Pointed to by the **Shading Set Offset**. Immediately following the shading set record, there will be **Shading Record Count** shading records.

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | `int8` (1 byte) | Unknown | Might be the number of sections that are applicable. The largest and final record seems to match the section count.
1 | `int8` (1 byte) | Shading Record Count | There will be this many shading records immediately following this shading set record.

### Shading Records (CPLX/SHIP format only)
Repeats **Shading Record Count** times. First record in the set will appear either immediately after the count in the CPLX header or the Shading Set SHIP record.

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | 16 bytes | (unknown) | Probably shading data; more research needed. The first 6 bytes appear to be a vector.

### Section Offsets (CRFT/CPLX format only)
Repeats Section Count times

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | `int16` (2 bytes) | Section Offset | Offset of section data (relative to the byte 0 of this record)

## Section
### LOD Offsets
Repeats a variable number of times until a record with an LOD Distance of the maximum possible signed 32-bit value is found (`FF FF FF 7F` in little endian)

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | `int32` (4 bytes) | LOD Distance | Maximum distance (units?) at which the LOD should be active (the final record will have the maximum signed 32-bit integer value)
4 | `int16` (2 bytes) | LOD Offset | Offset (from byte 0 of this offset record) to find the LOD model. It is possible for multiple distance entries to have offsets that point to the same LOD record.

### LOD Model
#### LOD Model Header

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | 2 bytes | (unknown) | Usually `83 40` or `81 40` for CRFT data
2 | `int8` (1 byte) | Vertex Count |
3 | `byte` | (unknown) |
4 | `int8` (1 byte) | Shape Count |

#### Shape Colors
Repeats **Shape Count** times

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | 1 byte | Color | See color/palette mapping section

#### Section Bounding Box

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | Vector (6 bytes) | Bounding Box Minimum | 3 `int16` values (x, y, z)
6 | Vector (6 bytes) | Bounding Box Maximum | 3 `int16` values (x, y, z)

#### Vertices
Repeats **Vertex Count** times

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | Depends (2 bytes) | X | If the most significant byte is `7F`, then the least significant byte is a backreference. Otherwise it is a 16-bit integer. If this is a backreference, the x coordinate of this vertex will be half the backreference value (bitshift right, or take the 1st 7 bits) and look that many records backwards and use the matching coordinate (i.e., y's first byte’s value of 4 means to look back 2 records and take the y coordinate value)
2 | Depends (2 bytes) | Y | (See X)
4 | Depends (2 bytes) | Z | (See X)

#### Vertex Normals
(CPLX/SHIP format only)
Repeats **Vertex Count** times

Offset | Type/Length | Name | Notes
------ | ----------- | ---- | -----
0 | Vector (6 bytes) | Vertex normal | 3 `int16` values (x, y, z)

#### Shape/Polygons
The next _<shape/polygon count>_ records will describe the shapes.
* Bytes 0-1, 2-3, 4-5: x, y, z normals (note: these point away from the visible side)
* Bytes 6-7: offset, _from byte 0 of this record_, to find the variable-length record describing which vertices to use for this shape
The next _<shape/polygon count>_ records are variable-length records connecting the vertices of the object. For each shape:
First byte: 1st bit: indicates if 1-sided (0) or 2-sided (1); 2nd bit: indicates if it should be flat shaded (0) or Gouraud shaded (1); remaining bits: number of vertices (e.g., if `0x86` then we have a two-sided polygon of 6 vertices like a TIE Fighter panel)

If a line (2 vertices):
* Byte 0: radius of line
* Byte 1: unknown (always 0?)
* Bytes 2-3: vertex indices
* Bytes 4-6: unknown (always 0?)

If a polygon:
* Unknown byte
* For each vertex: unknown byte, vertex index byte
* 2 bytes (repeats the values for the first vertex)

Each vertex index references the vertices found earlier.

If the first unknown byte for the LOD record is not `0x81`, the next 3 * **Shape Count** bytes will contain unknown data. (More research needed here.)

#### Marks

2 bytes: number of marked polygons

For each marked polygon:
* 1 byte: Polygon number (0-based)
* 2 bytes: Offset of the marking data for this polygon (relative to the previous byte)

For each marked polygon:
* 1 byte: Mark count for this polygon
* For each mark:
  * 1 byte: Color
* For each mark:
  * 1 byte: Mark Type
  * The next bytes contain the data for the mark and will vary depending on the mark type. The data usually comes in sets of 3 bytes, representing corners of the shape that forms the marking.
Each corner has:
    * Reference Vertex #: (1 byte). Number of the polygon vertex used as reference, times 2.
    * Left edge factor. (1 byte)
    * Right edge factor (1 byte)
The position of the corner C is determined like this: C = V + ((U-V)L+(W-V)R) / 16
Where
V: Reference vertex.
U: Vertex to the left (or clockwise in the polygon) of V
W: Vertex to the right (or counterclockwise in the polygon) of V
L: Left edge factor value
R: Right edge factor value
      * `0x02`: Line with 6.25% width
      * `0x03`: Standard fill, 3 corners; 3 bytes per corner (vertex#, left factor, right factor)
      * `0x04`: Standard fill, 4 corners; 3 bytes per corner
      * `0x05`: Standard fill, 5 corners; 3 bytes per corner
      * `0x06`: Standard fill, 6 corners; 3 bytes per corner
      * `0x09`: Standard fill, 9 corners; 3 bytes per corner
      * ...
      * `0x0e`: Standard fill, 14 corners; 3 bytes per corner
      * `0x11`: Same as `0x02`, but line is 1 unit thick.
      * `0x12` to `0xfe`: Same as `0x11`, but the line is increasingly thicker.
      * `0xff`: Marking clipping distance marker:
This special marking has no visual representation and its format is 
`[FF]` [32-bit signed int] (respecting endianness of the system)
Its effect is that all marks listed after this one for the current polygon will be drawn only if the camera is closer than the distance specified on the value. Beyond that distance, the markings after this marker on this polygon will not be drawn.

(Note: additional "mark types" have been found in the lower LOD models and in CPLX data, all 6 bytes each.)

## Color/Palette Mapping

Most colors are defined in the palette file `VGA.PAC`. This file contains colors in pairs of 3 bytes (1 byte each: red, green, blue). Each component's value can range between 0-63.

Each color value will map to multiple palette entries depending on the angle or shading in use. e.g., the color value 13 is "yellow," but the shade of yellow will vary depending on the shading in use. (Only 256 colors can be displayed at once, and the palette is a table which defines which colors are currently available.)
