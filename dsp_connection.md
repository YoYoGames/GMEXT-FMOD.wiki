<a id="top"></a>

# **DSP Connection**

> **FMOD Object:** [DSPConnection](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html)

<br />

This module holds the functionality related to Digital Signal Processor (DSP) Connections.

See the [DSP Architecture Guide](https://www.fmod.com/docs/2.03/api/white-papers-dsp-architecture.html) for more information.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_dsp_connection_set_mix](dsp_connection#fmod_dsp_connection_set_mix)
* [fmod_dsp_connection_get_mix](dsp_connection#fmod_dsp_connection_get_mix)
* [fmod_dsp_connection_set_mix_matrix](dsp_connection#fmod_dsp_connection_set_mix_matrix)
* [fmod_dsp_connection_get_mix_matrix](dsp_connection#fmod_dsp_connection_get_mix_matrix)
* [fmod_dsp_connection_get_input](dsp_connection#fmod_dsp_connection_get_input)
* [fmod_dsp_connection_get_output](dsp_connection#fmod_dsp_connection_get_output)
* [fmod_dsp_connection_get_type](dsp_connection#fmod_dsp_connection_get_type)
* [fmod_dsp_connection_set_user_data](dsp_connection#fmod_dsp_connection_set_user_data)
* [fmod_dsp_connection_get_user_data](dsp_connection#fmod_dsp_connection_get_user_data)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_connection_set_mix

> **:link: External:** False

> **FMOD Function:** [DSPConnection::setMix](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html#dspconnection_setmix)

<br />

This function sets the connection's volume scale.

<br>

**Syntax:**

> ```gml
> fmod_dsp_connection_set_mix(dsp_connection_ref, volume)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSPConnection.|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The volume scale applied to the input before being passed to the output. 0 = silent, 1 = full. Negative level inverts the signal. Values larger than 1 amplify the signal.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_connection_get_mix

> **:link: External:** False

> **FMOD Function:** [DSPConnection::getMix](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html#dspconnection_getmix)

<br />

This function retrieves the connection's volume scale.

The function returns the volume scale applied to the input before being passed to the output. 0 = silent, 1 = full. Negative level inverts the signal. Values larger than 1 amplify the signal.

<br>

**Syntax:**

> ```gml
> fmod_dsp_connection_get_mix(dsp_connection_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSPConnection.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_connection_set_mix_matrix

> **:link: External:** False

> **FMOD Function:** [DSPConnection::setMixMatrix](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html#dspconnection_setmixmatrix)

<br />

This function sets a 2 dimensional pan matrix that maps the signal from input channels (columns) to output speakers (rows).

A matrix element is referenced from the incoming matrix data as `out_channel * in_channel_hop + in_channel`.

If 0 or equivalent is passed in via `matrix` a default upmix, downmix, or unit matrix will take its place. A unit matrix allows a signal to pass through unchanged.

Example 5.1 unit matrix:

```
1 0 0 0 0 0
0 1 0 0 0 0
0 0 1 0 0 0
0 0 0 1 0 0
0 0 0 0 1 0
0 0 0 0 0 1
```

> [!NOTE]
>
>  Matrix element values can be below 0 to invert a signal and above 1 to amplify the signal. Note that increasing the signal level too far may cause audible distortion.

<br>

**Syntax:**

> ```gml
> fmod_dsp_connection_set_mix_matrix(dsp_connection_ref, matrix, out_channels, in_channels, in_channel_hop)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSPConnection.|
|matrix|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A two-dimensional array of volume levels in row-major order. Each row represents an output speaker, each column represents an input channel. 0 or equivalent sets a 'default' matrix.|
|out_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of output channels (rows) in `matrix`. A value in the range [0, [FMOD_MAX_CHANNEL_WIDTH](constants#fmod_max_channel_width)];|
|in_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of input channels (columns) in `matrix`. A value in the range [0, [FMOD_MAX_CHANNEL_WIDTH](constants#fmod_max_channel_width)];|
|in_channel_hop|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|OPTIONAL The width (total number of columns) of source `matrix`. Can be larger than `in_channels` to represent a smaller valid region inside a larger matrix. A value in the range [0, [FMOD_MAX_CHANNEL_WIDTH](constants#fmod_max_channel_width)]. Defaults to `in_channels`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_connection_get_mix_matrix

> **:link: External:** False

> **FMOD Function:** [DSPConnection::getMixMatrix](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html#dspconnection_getmixmatrix)

<br />

This function retrieves a 2 dimensional pan matrix that maps the signal from input channels (columns) to output speakers (rows).

A matrix element is referenced from the incoming matrix data as `out_channel * in_channel_hop + in_channel`.

<br>

**Syntax:**

> ```gml
> fmod_dsp_connection_get_mix_matrix(dsp_connection_ref, in_channel_hop)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSPConnection.|
|in_channel_hop|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The width (total number of columns) of the destination matrix. Can be larger than `in_channels` to represent a smaller valid region inside a larger matrix.|

<br>

 <br>

<br>

**Returns:**

> [FmodDSPConnectionMixMatrix](structs#fmoddspconnectionmixmatrix)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_connection_get_input

> **:link: External:** False

> **FMOD Function:** [DSPConnection::getInput](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html#dspconnection_getinput)

<br />

This function retrieves the connection's input DSP unit.

If [fmod_dsp_add_input](DSP#fmod_dsp_add_input) was just called, the connection might not be ready because the DSP system is still queued to be connected, and may need to wait several milliseconds for the next mix to occur. If so [fmod_last_result](misc#fmod_last_result) will return `FMOD_RESULT.ERR_NOTREADY` and the value 0 will be returned.

<br>

**Syntax:**

> ```gml
> fmod_dsp_connection_get_input(dsp_connection_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSPConnection.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_connection_get_output

> **:link: External:** False

> **FMOD Function:** [DSPConnection::getOutput](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html#dspconnection_getoutput)

<br />

This function retrieves the connection's output DSP unit.

If [fmod_dsp_add_input](DSP#fmod_dsp_add_input) was just called, the connection might not be ready because the DSP system is still queued to be connected, and may need to wait several milliseconds for the next mix to occur. If so the function will return `FMOD_RESULT.ERR_NOTREADY` and the value 0 will be returned.

<br>

**Syntax:**

> ```gml
> fmod_dsp_connection_get_output(dsp_connection_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSPConnection.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_connection_get_type

> **:link: External:** False

> **FMOD Function:** [DSPConnection::getType](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html#dspconnection_gettype)

<br />

This function retrieves the type of DSP connection between 2 DSP units.

<br>

**Syntax:**

> ```gml
> fmod_dsp_connection_get_type(dsp_connection_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSPConnection.|

<br>

 <br>

<br>

**Returns:**

> [FMOD_DSPCONNECTION_TYPE](constants#fmod_dspconnection_type)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_connection_set_user_data

> **:link: External:** False

> **FMOD Function:** [DSPConnection::setUserData](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html#dspconnection_setuserdata)

<br />

This function sets a floating-point user value associated with this object.

> [!NOTE]
>
>  While FMOD supports arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to set a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_dsp_connection_set_user_data(dsp_connection_ref, data)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSPConnection.|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The floating-point value to set.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_connection_get_user_data

> **:link: External:** False

> **FMOD Function:** [DSPConnection::getUserData](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html#dspconnection_getuserdata)

<br />

This function retrieves the floating-point user value associated with this object, as set by an earlier call to [fmod_dsp_connection_set_user_data](dsp_connection#fmod_dsp_connection_set_user_data).

> [!NOTE]
>
>  While FMOD supports arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to get a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_dsp_connection_get_user_data(dsp_connection_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSPConnection.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>