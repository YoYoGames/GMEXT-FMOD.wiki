<a id="top"></a>

# **Geometry**

> **FMOD Object:** [Geometry](https://www.fmod.com/docs/2.03/api/core-api-geometry.html)

<br />

This module holds the functionality for the setup and modification of geometry for occlusion.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_geometry_set_polygon_attributes](geometry#fmod_geometry_set_polygon_attributes)
* [fmod_geometry_get_polygon_attributes](geometry#fmod_geometry_get_polygon_attributes)
* [fmod_geometry_get_polygon_num_vertices](geometry#fmod_geometry_get_polygon_num_vertices)
* [fmod_geometry_set_polygon_vertex](geometry#fmod_geometry_set_polygon_vertex)
* [fmod_geometry_get_polygon_vertex](geometry#fmod_geometry_get_polygon_vertex)
* [fmod_geometry_set_position](geometry#fmod_geometry_set_position)
* [fmod_geometry_get_position](geometry#fmod_geometry_get_position)
* [fmod_geometry_set_rotation](geometry#fmod_geometry_set_rotation)
* [fmod_geometry_get_rotation](geometry#fmod_geometry_get_rotation)
* [fmod_geometry_set_scale](geometry#fmod_geometry_set_scale)
* [fmod_geometry_get_scale](geometry#fmod_geometry_get_scale)
* [fmod_geometry_add_polygon](geometry#fmod_geometry_add_polygon)
* [fmod_geometry_set_active](geometry#fmod_geometry_set_active)
* [fmod_geometry_get_active](geometry#fmod_geometry_get_active)
* [fmod_geometry_get_max_polygons](geometry#fmod_geometry_get_max_polygons)
* [fmod_geometry_get_num_polygons](geometry#fmod_geometry_get_num_polygons)
* [fmod_geometry_set_user_data](geometry#fmod_geometry_set_user_data)
* [fmod_geometry_get_user_data](geometry#fmod_geometry_get_user_data)
* [fmod_geometry_release](geometry#fmod_geometry_release)
* [fmod_geometry_save](geometry#fmod_geometry_save)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_set_polygon_attributes

> **:link: External:** False

> **FMOD Function:** [Geometry::setPolygonAttributes](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_setpolygonattributes)

<br />

This function sets individual attributes for a polygon inside a geometry object.

<br>

**Syntax:**

> ```gml
> fmod_geometry_set_polygon_attributes(geometry_ref, polygon_index, direct_occlusion, reverb_occlusion, double_sided)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|polygon_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The polygon index. A value in the range [0, [fmod_geometry_get_num_polygons](geometry#fmod_geometry_get_num_polygons)].|
|direct_occlusion|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The occlusion factor of the polygon for the direct path where 0 represents no occlusion and 1 represents full occlusion.|
|reverb_occlusion|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The occlusion factor of the polygon for the reverb path where 0 represents no occlusion and 1 represents full occlusion.|
|double_sided|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true`: The polygon is double-sided. `false`: The polygon is single-sided, and the winding of the polygon (which determines the polygon's normal) determines which side of the polygon will cause occlusion.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_polygon_attributes

> **:link: External:** False

> **FMOD Function:** [Geometry::getPolygonAttributes](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getpolygonattributes)

<br />

This function retrieves the attributes for a polygon.

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_polygon_attributes(geometry_ref, polygon_index)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|polygon_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The polygon index. A value in the range [0, [fmod_geometry_get_num_polygons](geometry#fmod_geometry_get_num_polygons)].|

<br>

 <br>

<br>

**Returns:**

> [FmodGeometryPolygonAttributes](structs#fmodgeometrypolygonattributes)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_polygon_num_vertices

> **:link: External:** False

> **FMOD Function:** [Geometry::getPolygonNumVertices](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getpolygonnumvertices)

<br />

This function gets the number of vertices in a polygon.

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_polygon_num_vertices(geometry_ref, polygon_index)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|polygon_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The polygon index. A value in the range [0, [fmod_geometry_get_num_polygons](geometry#fmod_geometry_get_num_polygons)].|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_set_polygon_vertex

> **:link: External:** False

> **FMOD Function:** [Geometry::setPolygonVertex](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_setpolygonvertex)

<br />

This function alters the position of a polygon's vertex inside a geometry object.

Vertices are relative to the position of the object. See [fmod_geometry_set_position](geometry#fmod_geometry_set_position).

There may be some significant overhead with this function as it may cause some reconfiguration of internal data structures used to speed up sound-ray testing.

You may get better results if you want to modify your object by using [fmod_geometry_set_position](geometry#fmod_geometry_set_position), [fmod_geometry_set_scale](geometry#fmod_geometry_set_scale) and [fmod_geometry_set_rotation](geometry#fmod_geometry_set_rotation).

<br>

**Syntax:**

> ```gml
> fmod_geometry_set_polygon_vertex(geometry_ref, polygon_index, vertex_index, position)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|polygon_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The polygon index. A value in the range [0, [fmod_geometry_get_num_polygons](geometry#fmod_geometry_get_num_polygons)].|
|vertex_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The polygon vertex index. A value in the range [0, [fmod_geometry_get_polygon_num_vertices](geometry#fmod_geometry_get_polygon_num_vertices)].|
|position|[FmodVector](structs#fmodvector)||

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_polygon_vertex

> **:link: External:** False

> **FMOD Function:** [Geometry::getPolygonVertex](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getpolygonvertex)

<br />

This function retrieves the position of a vertex.

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_polygon_vertex(geometry_ref, polygon_index, vertex_index)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|polygon_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The polygon index. A value in the range [0, [fmod_geometry_get_num_polygons](geometry#fmod_geometry_get_num_polygons)].|
|vertex_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The polygon vertex index. A value in the range [0, [fmod_geometry_get_polygon_num_vertices](geometry#fmod_geometry_get_polygon_num_vertices)].|

<br>

 <br>

<br>

**Returns:**

> [FmodVector](structs#fmodvector)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_set_position

> **:link: External:** False

> **FMOD Function:** [Geometry::setPosition](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_setposition)

<br />

This function sets the 3D position of the object.

> [!NOTE]
>
>  The position is in world space.

<br>

**Syntax:**

> ```gml
> fmod_geometry_set_position(geometry_ref, position)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|position|[FmodVector](structs#fmodvector)|The 3D position. Default is `{x: 0, y: 0, z: 0}`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_position

> **:link: External:** False

> **FMOD Function:** [Geometry::getPosition](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getposition)

<br />

This function retrieves the 3D position of the object.

> [!NOTE]
>
>  The position is in world space.

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_position(geometry_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|

<br>

 <br>

<br>

**Returns:**

> [FmodVector](structs#fmodvector)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_set_rotation

> **:link: External:** False

> **FMOD Function:** [Geometry::setRotation](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_setrotation)

<br />

This function sets the 3D orientation of the object.

See remarks in [fmod_system_set_3d_listener_attributes](system#fmod_system_set_3d_listener_attributes) for a more elaborate description on forward and up vectors.

<br>

**Syntax:**

> ```gml
> fmod_geometry_set_rotation(geometry_ref, forward, up)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|forward|[FmodVector](structs#fmodvector)|The forwards orientation. This vector must be of unit length and perpendicular to the up vector. Default is `{x: 0, y: 0, z: 1}`.|
|up|[FmodVector](structs#fmodvector)|The upwards orientation. This vector must be of unit length and perpendicular to the forwards vector. Default is `{x: 0, y: 1, z: 0}`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_rotation

> **:link: External:** False

> **FMOD Function:** [Geometry::getRotation](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getrotation)

<br />

This function retrieves the 3D orientation of the object.

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_rotation(geometry_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|

<br>

 <br>

<br>

**Returns:**

> [FmodGeometryRotation](structs#fmodgeometryrotation)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_set_scale

> **:link: External:** False

> **FMOD Function:** [Geometry::setScale](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_setscale)

<br />

This function sets the 3D scale of the object.

<br>

**Syntax:**

> ```gml
> fmod_geometry_set_scale(geometry_ref, scale)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|scale|[FmodVector](structs#fmodvector)|The scale value. Default is `{x: 1, y: 1, z: 1}`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_scale

> **:link: External:** False

> **FMOD Function:** [Geometry::getScale](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getscale)

<br />

This function retrieves the 3D scale of the object.

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_scale(geometry_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|

<br>

 <br>

<br>

**Returns:**

> [FmodVector](structs#fmodvector)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_add_polygon

> **:link: External:** False

> **FMOD Function:** [Geometry::addPolygon](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_addpolygon)

<br />

This function adds a polygon.

It returns the polygon index that you can use with other per polygon based functions as a handle.

> [!NOTE]
>
>  All vertices must lay in the same plane otherwise behavior may be unpredictable. The polygon is assumed to be convex. A non convex polygon will produce unpredictable behavior. Polygons with zero area will be ignored.

> [!NOTE]
>
>  Polygons cannot be added if already at the maximum number of polygons or if the addition of their vertices would result in exceeding the maximum number of vertices.

> [!NOTE]
>
>  Vertices of an object are in object space, not world space, and so are relative to the position, or center of the object. See [fmod_geometry_set_position](geometry#fmod_geometry_set_position).

<br>

**Syntax:**

> ```gml
> fmod_geometry_add_polygon(geometry_ref, direct_occlusion, reverb_occlusion, double_sided, vertices)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|direct_occlusion|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The occlusion factor of the polygon for the direct path where 0 represents no occlusion and 1 represents full occlusion. Default is 0.|
|reverb_occlusion|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The occlusion factor of the polygon for the reverb path where 0 represents no occlusion and 1 represents full occlusion. Default is 0.|
|double_sided|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true`: The polygon is double-sided. `false`: The polygon is single-sided, and the winding of the polygon (which determines the polygon's normal) determines which side of the polygon will cause occlusion.|
|vertices|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [FmodVector](structs#fmodvector)|An array of vertices located in object space.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_set_active

> **:link: External:** False

> **FMOD Function:** [Geometry::setActive](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_setactive)

<br />

This function sets whether an object is processed by the geometry engine.

<br>

**Syntax:**

> ```gml
> fmod_geometry_set_active(geometry_ref, active)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|active|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to allow this object to be processed by the geometry engine. Default is true.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_active

> **:link: External:** False

> **FMOD Function:** [Geometry::getActive](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getactive)

<br />

This function retrieves whether an object is processed by the geometry engine.

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_active(geometry_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_max_polygons

> **:link: External:** False

> **FMOD Function:** [Geometry::getMaxPolygons](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getmaxpolygons)

<br />

This function retrieves the maximum number of polygons and vertices allocatable for this object.

> [!NOTE]
>
>  The maximum number is set with [fmod_system_create_geometry](system#fmod_system_create_geometry).

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_max_polygons(geometry_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_num_polygons

> **:link: External:** False

> **FMOD Function:** [Geometry::getNumPolygons](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getnumpolygons)

<br />

This function retrieves the number of polygons in this object.

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_num_polygons(geometry_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_set_user_data

> **:link: External:** False

> **FMOD Function:** [Geometry::setUserData](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_setuserdata)

<br />

This function sets a floating-point user value associated with this object.

> [!NOTE]
>
>  While FMOD supports arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to set a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_geometry_set_user_data(geometry_ref, data)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value to be stored on this object.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_get_user_data

> **:link: External:** False

> **FMOD Function:** [Geometry::getUserData](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_getuserdata)

<br />

This function retrieves a user value associated with this object, as set with an earlier call to [fmod_geometry_set_user_data](geometry#fmod_geometry_set_user_data).

> [!NOTE]
>
>  While FMOD allows arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to get a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_geometry_get_user_data(geometry_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_release

> **:link: External:** False

> **FMOD Function:** [Geometry::release](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_release)

<br />

This function frees a geometry object and releases its memory.

<br>

**Syntax:**

> ```gml
> fmod_geometry_release(geometry_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_geometry_save

> **:link: External:** False

> **FMOD Function:** [Geometry::save](https://www.fmod.com/docs/2.03/api/core-api-geometry.html#geometry_save)

<br />

This function saves the geometry object as a serialized binary block to a [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm).

The function returns the size of the data written to the buffer, in bytes.

> [!NOTE]
>
>  The data can be saved to a file if required and loaded later with [fmod_system_load_geometry](system#fmod_system_load_geometry).

<br>

**Syntax:**

> ```gml
> fmod_geometry_save(geometry_ref, buff)
> ```

|Argument|Type|Description|
|----|----|----|
|geometry_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a geometry.|
|buff|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The address of the [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) to write the data to.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>