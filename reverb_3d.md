<a id="top"></a>

# **Reverb3D**

> **FMOD Object:** [Reverb3D](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html)

<br />

This module holds functionality related to virtual 3D reverb spheres. See the FMOD [3D Reverb](https://www.fmod.com/docs/2.03/api/white-papers-3d-reverb.html) guide for more information.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_reverb_3d_set_3d_attributes](reverb_3d#fmod_reverb_3d_set_3d_attributes)
* [fmod_reverb_3d_get_3d_attributes](reverb_3d#fmod_reverb_3d_get_3d_attributes)
* [fmod_reverb_3d_set_properties](reverb_3d#fmod_reverb_3d_set_properties)
* [fmod_reverb_3d_get_properties](reverb_3d#fmod_reverb_3d_get_properties)
* [fmod_reverb_3d_set_active](reverb_3d#fmod_reverb_3d_set_active)
* [fmod_reverb_3d_get_active](reverb_3d#fmod_reverb_3d_get_active)
* [fmod_reverb_3d_release](reverb_3d#fmod_reverb_3d_release)
* [fmod_reverb_3d_set_user_data](reverb_3d#fmod_reverb_3d_set_user_data)
* [fmod_reverb_3d_get_user_data](reverb_3d#fmod_reverb_3d_get_user_data)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_reverb_3d_set_3d_attributes

> **:link: External:** False

> **FMOD Function:** [Reverb3D::set3DAttributes](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html#reverb3d_set3dattributes)

<br />

This function sets the 3D attributes of a reverb sphere.

When the position of the listener is less than `max_distance` away from the position of one or more reverb objects, the listener's 3D reverb properties are a weighted combination of those reverb objects. Otherwise, the reverb DSP will use the global reverb settings.

See the [3D Reverb](https://www.fmod.com/docs/2.03/api/white-papers-3d-reverb.html) guide for more information.

<br>

**Syntax:**

> ```gml
> fmod_reverb_3d_set_3d_attributes(reverb_3d_ref, position, min_distance, max_distance)
> ```

|Argument|Type|Description|
|----|----|----|
|reverb_3d_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a Reverb3D.|
|position|[FmodVector](structs#fmodvector)|The position in 3D space representing the center of the reverb. Expressed in [Distance units](https://www.fmod.com/docs/2.03/api/glossary.html#distance-units).|
|min_distance|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The distance from the centerpoint within which the reverb will have full effect. Expressed in [Distance units](https://www.fmod.com/docs/2.03/api/glossary.html#distance-units).|
|max_distance|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The distance from the centerpoint beyond which the reverb will have no effect. Expressed in [Distance units](https://www.fmod.com/docs/2.03/api/glossary.html#distance-units).|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_reverb_3d_get_3d_attributes

> **:link: External:** False

> **FMOD Function:** [Reverb3D::get3DAttributes](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html#reverb3d_get3dattributes)

<br />

This function retrieves the 3D attributes of a reverb sphere.

See the [3D Reverb](https://www.fmod.com/docs/2.03/api/white-papers-3d-reverb.html) guide for more information.

<br>

**Syntax:**

> ```gml
> fmod_reverb_3d_get_3d_attributes(reverb_3d_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|reverb_3d_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a Reverb3D.|

<br>

 <br>

<br>

**Returns:**

> [FmodReverb3DAttributes](structs#fmodreverb3dattributes)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_reverb_3d_set_properties

> **:link: External:** False

> **FMOD Function:** [Reverb3D::setProperties](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html#reverb3d_setproperties)

<br />

This function sets the environmental properties of a reverb sphere.

> [!NOTE]
>
>  the default reverb properties are the same as the `FMOD_PRESET_GENERIC` preset under [FMOD_REVERB_PRESETS](constants#fmod_reverb_presets).

<br>

**Syntax:**

> ```gml
> fmod_reverb_3d_set_properties(reverb_3d_ref, decay_time, early_delay, late_delay, hf_reference, hf_decay_ratio, diffusion, density, low_shelf_frequency, low_shelf_gain, high_cut, early_late_mix, wet_level)
> ```

|Argument|Type|Description|
|----|----|----|
|reverb_3d_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a Reverb3D.|
|decay_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The reverberation decay time, expressed in milliseconds. A value in the range [0, 20000].|
|early_delay|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The initial reflection delay time, expressed in milliseconds. A value in the range [0, 300].|
|late_delay|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The late reverberation delay time relative to initial reflection, expressed in milliseconds. A value in the range [0, 100].|
|hf_reference|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The reference high frequency, in Hertz. A value in the range [20, 20000].|
|hf_decay_ratio|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The high-frequency to mid-frequency decay time ratio, as a percentage. A value in the range [10, 100].|
|diffusion|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A value that controls the echo density in the late reverberation decay, as a percentage. A value in the range [10, 100].|
|density|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A value that controls the modal density in the late reverberation decay, as a percentage. A value in the range [0, 100].|
|low_shelf_frequency|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The reference low frequency, in Hertz. A value in the range [20, 1000].|
|low_shelf_gain|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The relative room effect level at low frequencies, expressed in decibels (dB). A value in the range [-36, 12].|
|high_cut|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The relative room effect level at high frequencies, in Hertz. A value in the range [0, 20000].|
|early_late_mix|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The early reflections level relative to room effect, as a percentage.|
|wet_level|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The room effect level at mid frequencies, expressed in decibels (dB). A value in the range [-80, 20].|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_reverb_3d_get_properties

> **:link: External:** False

> **FMOD Function:** [Reverb3D::getProperties](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html#reverb3d_getproperties)

<br />

This function retrieves the environmental properties of a reverb sphere.

See the [3D Reverb](https://www.fmod.com/docs/2.03/api/white-papers-3d-reverb.html) guide for more information.

<br>

**Syntax:**

> ```gml
> fmod_reverb_3d_get_properties(reverb_3d_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|reverb_3d_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a Reverb3D.|

<br>

 <br>

<br>

**Returns:**

> [FmodReverbProperties](structs#fmodreverbproperties)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_reverb_3d_set_active

> **:link: External:** False

> **FMOD Function:** [Reverb3D::setActive](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html#reverb3d_setactive)

<br />

This function sets the active state.

See the [3D Reverb](https://www.fmod.com/docs/2.03/api/white-papers-3d-reverb.html) guide for more information.

<br>

**Syntax:**

> ```gml
> fmod_reverb_3d_set_active(reverb_3d_ref, active)
> ```

|Argument|Type|Description|
|----|----|----|
|reverb_3d_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a Reverb3D.|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The active state of the reverb sphere. The default is `true`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_reverb_3d_get_active

> **:link: External:** False

> **FMOD Function:** [Reverb3D::getActive](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html#reverb3d_getactive)

<br />

This function retrieves the active state of a reverb sphere.

See the [3D Reverb](https://www.fmod.com/docs/2.03/api/white-papers-3d-reverb.html) guide for more information.

<br>

**Syntax:**

> ```gml
> fmod_reverb_3d_get_active(reverb_3d_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|reverb_3d_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a Reverb3D.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_reverb_3d_release

> **:link: External:** False

> **FMOD Function:** [Reverb3D::release](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html#reverb3d_release)

<br />

This function releases the memory for a reverb object and makes it inactive.

> [!NOTE]
>
>  If you release all Reverb3D objects and have not added a new Reverb3D object, [fmod_system_set_reverb_properties](system#fmod_system_set_reverb_properties) should be called to reset the reverb properties.

<br>

**Syntax:**

> ```gml
> fmod_reverb_3d_release(reverb_3d_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|reverb_3d_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a Reverb3D.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_reverb_3d_set_user_data

> **:link: External:** False

> **FMOD Function:** [Reverb3D::setUserData](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html#reverb3d_setuserdata)

<br />

This function sets a single floating-point user value associated with this object.

> [!NOTE]
>
>  While FMOD supports arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to set a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_reverb_3d_set_user_data(reverb_3d_ref, data)
> ```

|Argument|Type|Description|
|----|----|----|
|reverb_3d_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a Reverb3D.|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value stored on this object.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_reverb_3d_get_user_data

> **:link: External:** False

> **FMOD Function:** [Reverb3D::getUserData](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html#reverb3d_getuserdata)

<br />

This function retrieves a floating-point user value associated with this object, as set with an earlier call to [fmod_reverb_3d_set_user_data](reverb_3d#fmod_reverb_3d_set_user_data).

> [!NOTE]
>
>  While FMOD allows arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to get a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_reverb_3d_get_user_data(reverb_3d_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|reverb_3d_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a Reverb3D.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>