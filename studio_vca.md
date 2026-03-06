<a id="top"></a>

# **VCA**

> **FMOD Object:** [Studio::VCA](https://www.fmod.com/docs/2.03/api/studio-api-vca.html)

<br />

This module holds functionality related to global mixer [VCAs](https://www.fmod.com/docs/2.00/studio/mixing.html#vcas).

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_studio_vca_set_volume](studio_vca#fmod_studio_vca_set_volume)
* [fmod_studio_vca_get_volume](studio_vca#fmod_studio_vca_get_volume)
* [fmod_studio_vca_get_id](studio_vca#fmod_studio_vca_get_id)
* [fmod_studio_vca_get_path](studio_vca#fmod_studio_vca_get_path)
* [fmod_studio_vca_is_valid](studio_vca#fmod_studio_vca_is_valid)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_vca_set_volume

> **:link: External:** False

> **FMOD Function:** [Studio::VCA::setVolume](https://www.fmod.com/docs/2.03/api/studio-api-vca.html#studio_vca_setvolume)

<br />

This function sets the volume level.

The VCA volume level is used to linearly modulate the levels of the buses and VCAs which it controls.

<br>

**Syntax:**

> ```gml
> fmod_studio_vca_set_volume(vca_ref, volume)
> ```

|Argument|Type|Description|
|----|----|----|
|vca_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a vca.|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Volume level. Negative level inverts the signal. Range: [-inf, inf], Default: 1|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_vca_get_volume

> **:link: External:** False

> **FMOD Function:** [Studio::VCA::getVolume](https://www.fmod.com/docs/2.03/api/studio-api-vca.html#studio_vca_getvolume)

<br />

This function retrieves the volume level set by [fmod_studio_vca_set_volume](studio_vca#fmod_studio_vca_set_volume).

<br>

**Syntax:**

> ```gml
> fmod_studio_vca_get_volume(vca_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|vca_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a vca.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_vca_get_id

> **:link: External:** False

> **FMOD Function:** [Studio::VCA::getID](https://www.fmod.com/docs/2.03/api/studio-api-vca.html#studio_vca_getid)

<br />

This function retrieves the GUID of the given VCA.

<br>

**Syntax:**

> ```gml
> fmod_studio_vca_get_id(vca_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|vca_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a vca.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_vca_get_path

> **:link: External:** False

> **FMOD Function:** [Studio::VCA::getPath](https://www.fmod.com/docs/2.03/api/studio-api-vca.html#studio_vca_getpath)

<br />

This function retrieves the path.

The strings bank must be loaded prior to calling this function, otherwise `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next call to [fmod_last_result](misc#fmod_last_result).

<br>

**Syntax:**

> ```gml
> fmod_studio_vca_get_path(vca_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|vca_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a vca.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_vca_is_valid

> **:link: External:** False

> **FMOD Function:** [Studio::VCA::isValid](https://www.fmod.com/docs/2.03/api/studio-api-vca.html#studio_vca_isvalid)

<br />

This function checks that the VCA reference is valid.

<br>

**Syntax:**

> ```gml
> fmod_studio_vca_is_valid(vca_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|vca_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a vca.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>