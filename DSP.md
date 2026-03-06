<a id="top"></a>

# **DSP**

> **FMOD Object:** [DSP](https://www.fmod.com/docs/2.03/api/core-api-dsp.html)

<br />

This module contains functionality related to DSPs (Digital Signal Processors), which are nodes within a graph that transforms input audio signals to an output stream.

See the [DSP Architecture Guide](https://www.fmod.com/docs/2.03/api/white-papers-dsp-architecture.html) for more information.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_dsp_add_input](DSP#fmod_dsp_add_input)
* [fmod_dsp_get_input](DSP#fmod_dsp_get_input)
* [fmod_dsp_get_output](DSP#fmod_dsp_get_output)
* [fmod_dsp_get_num_inputs](DSP#fmod_dsp_get_num_inputs)
* [fmod_dsp_get_num_outputs](DSP#fmod_dsp_get_num_outputs)
* [fmod_dsp_disconnect_all](DSP#fmod_dsp_disconnect_all)
* [fmod_dsp_disconnect_from](DSP#fmod_dsp_disconnect_from)
* [fmod_dsp_get_data_parameter_index](DSP#fmod_dsp_get_data_parameter_index)
* [fmod_dsp_get_num_parameters](DSP#fmod_dsp_get_num_parameters)
* [fmod_dsp_set_parameter_bool](DSP#fmod_dsp_set_parameter_bool)
* [fmod_dsp_get_parameter_bool](DSP#fmod_dsp_get_parameter_bool)
* [fmod_dsp_set_parameter_data](DSP#fmod_dsp_set_parameter_data)
* [fmod_dsp_get_parameter_data](DSP#fmod_dsp_get_parameter_data)
* [fmod_dsp_set_parameter_float](DSP#fmod_dsp_set_parameter_float)
* [fmod_dsp_get_parameter_float](DSP#fmod_dsp_get_parameter_float)
* [fmod_dsp_set_parameter_int](DSP#fmod_dsp_set_parameter_int)
* [fmod_dsp_get_parameter_int](DSP#fmod_dsp_get_parameter_int)
* [fmod_dsp_get_parameter_info](DSP#fmod_dsp_get_parameter_info)
* [fmod_dsp_set_channel_format](DSP#fmod_dsp_set_channel_format)
* [fmod_dsp_get_channel_format](DSP#fmod_dsp_get_channel_format)
* [fmod_dsp_get_output_channel_format](DSP#fmod_dsp_get_output_channel_format)
* [fmod_dsp_get_metering_info](DSP#fmod_dsp_get_metering_info)
* [fmod_dsp_set_metering_enabled](DSP#fmod_dsp_set_metering_enabled)
* [fmod_dsp_get_metering_enabled](DSP#fmod_dsp_get_metering_enabled)
* [fmod_dsp_set_active](DSP#fmod_dsp_set_active)
* [fmod_dsp_get_active](DSP#fmod_dsp_get_active)
* [fmod_dsp_set_bypass](DSP#fmod_dsp_set_bypass)
* [fmod_dsp_get_bypass](DSP#fmod_dsp_get_bypass)
* [fmod_dsp_set_wet_dry_mix](DSP#fmod_dsp_set_wet_dry_mix)
* [fmod_dsp_get_wet_dry_mix](DSP#fmod_dsp_get_wet_dry_mix)
* [fmod_dsp_get_idle](DSP#fmod_dsp_get_idle)
* [fmod_dsp_reset](DSP#fmod_dsp_reset)
* [fmod_dsp_release](DSP#fmod_dsp_release)
* [fmod_dsp_get_type](DSP#fmod_dsp_get_type)
* [fmod_dsp_get_info](DSP#fmod_dsp_get_info)
* [fmod_dsp_get_cpu_usage](DSP#fmod_dsp_get_cpu_usage)
* [fmod_dsp_set_user_data](DSP#fmod_dsp_set_user_data)
* [fmod_dsp_get_user_data](DSP#fmod_dsp_get_user_data)
* [fmod_dsp_set_callback](DSP#fmod_dsp_set_callback)
* [fmod_dsp_get_system_object](DSP#fmod_dsp_get_system_object)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_add_input

> **:link: External:** False

> **FMOD Function:** [DSP::addInput](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_addinput)

<br />

This function adds a [DSP](https://www.fmod.com/docs/2.03/api/core-api-dsp.html) unit as an input to this object and returns the new [DSPConnection](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html) between the two units.

The returned connection will remain valid until the units are disconnected.

> [!NOTE]
>
>  When a DSP has multiple inputs the signals are automatically mixed together, sent to the unit's output(s).

<br>

**Syntax:**

> ```gml
> fmod_dsp_add_input(dsp_ref, dsp_input_ref, dsp_connection_type)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a [DSP](https://www.fmod.com/docs/2.03/api/core-api-dsp.html).|
|dsp_input_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to the DSP unit to be added to `dsp_ref`.|
|dsp_connection_type|[FMOD_DSPCONNECTION_TYPE](constants#fmod_dspconnection_type)|The type of connection between the two units. Optional. Default is `FMOD_DSPCONNECTION_TYPE.STANDARD`.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_input

> **:link: External:** False

> **FMOD Function:** [DSP::getInput](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getinput)

<br />

This function retrieves the DSP unit at the specified index in the input list.

The returned connection will remain valid until the units are disconnected.

> [!NOTE]
>
>  This will flush the DSP queue (which blocks against the mixer) to ensure the input list is correct, avoid this during time-sensitive operations.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_input(dsp_ref, dsp_chain_index)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|dsp_chain_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into `dsp_ref`'s input list. A value in the range [0, [fmod_dsp_get_num_inputs](DSP#fmod_dsp_get_num_inputs)]|

<br>

 <br>

<br>

**Returns:**

> [FmodDSPConnectionData](structs#fmoddspconnectiondata)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_output

> **:link: External:** False

> **FMOD Function:** [DSP::getOutput](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getoutput)

<br />

This function retrieves the DSP unit at the specified index in the output list.

The returned connection will remain valid until the units are disconnected.

> [!NOTE]
>
>  This will flush the DSP queue (which blocks against the mixer) to ensure the input list is correct, avoid this during time sensitive operations.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_output(dsp_ref, dsp_chain_index)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|dsp_chain_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A value in the range [0, [fmod_dsp_get_num_inputs](DSP#fmod_dsp_get_num_inputs)]|

<br>

 <br>

<br>

**Returns:**

> [FmodDSPConnectionData](structs#fmoddspconnectiondata)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_num_inputs

> **:link: External:** False

> **FMOD Function:** [DSP::getNumInputs](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getnuminputs)

<br />

This function retrieves the number of DSP units in the given DSP's input list.

> [!NOTE]
>
>  This will flush the DSP queue (which blocks against the mixer) to ensure the input list is correct, avoid this during time sensitive operations.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_num_inputs(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_num_outputs

> **:link: External:** False

> **FMOD Function:** [DSP::getNumOutputs](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getnumoutputs)

<br />

This function retrieves the number of DSP units in the given DSP's output list.

> [!NOTE]
>
>  This will flush the DSP queue (which blocks against the mixer) to ensure the input list is correct, avoid this during time sensitive operations.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_num_outputs(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_disconnect_all

> **:link: External:** False

> **FMOD Function:** [DSP::disconnectAll](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_disconnectall)

<br />

This function disconnects all inputs and/or outputs.

This is a convenience function that is faster than disconnecting all inputs and outputs individually.

<br>

**Syntax:**

> ```gml
> fmod_dsp_disconnect_all(dsp_ref, inputs, outputs)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|inputs|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether all inputs should be disconnected.|
|outputs|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether all outputs should be disconnected.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_disconnect_from

> **:link: External:** False

> **FMOD Function:** [DSP::disconnectFrom](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_disconnectfrom)

<br />

This function disconnects the specified input DSP.

If `dsp_other_ref` had only one output, after this operation that entire subgraph will no longer be connected to the DSP network.

After this operation `dsp_connection_ref` is no longer valid.

<br>

**Syntax:**

> ```gml
> fmod_dsp_disconnect_from(dsp_ref, dsp_other_ref, dsp_connection_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|dsp_other_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The input unit to disconnect, if not specified all inputs and outputs are disconnected from this unit.|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|When there is more than one connection between two units this can be used to define which of the connections should be disconnected. Defaults to the value 0.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_data_parameter_index

> **:link: External:** False

> **FMOD Function:** [DSP::getDataParameterIndex](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getdataparameterindex)

<br />

This function retrieves the index of the first data parameter of a particular data type.

The function returns the index of the first data parameter of type `data_type` after the function is called. This will be -1 if no matches were found.

[fmod_last_result](misc#fmod_last_result) returns `FMOD_RESULT.OK` if a parameter of matching type is found and `FMOD_RESULT.ERR_INVALID_PARAM` if no matches were found.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_data_parameter_index(dsp_ref, data_type)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|data_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of data to find. Typically of type `FMOD_DSP_PARAMETER_DATA_TYPE`.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_num_parameters

> **:link: External:** False

> **FMOD Function:** [DSP::getNumParameters](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getnumparameters)

<br />

This function retrieves the number of parameters exposed by this unit.

You can use this value to enumerate all parameters of a DSP unit with [fmod_dsp_get_parameter_info](DSP#fmod_dsp_get_parameter_info).

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_num_parameters(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_parameter_bool

> **:link: External:** False

> **FMOD Function:** [DSP::setParameterBool](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setparameterbool)

<br />

This function sets a boolean parameter by index.

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_parameter_bool(dsp_ref, parameter_index, value)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index. A value in the range [0, [fmod_dsp_get_num_parameters](DSP#fmod_dsp_get_num_parameters) - 1].|
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter value.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_parameter_bool

> **:link: External:** False

> **FMOD Function:** [DSP::getParameterBool](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getparameterbool)

<br />

This function retrieves a boolean parameter by index.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_parameter_bool(dsp_ref, parameter_index)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index. A value in the range [0, [fmod_dsp_get_num_parameters](DSP#fmod_dsp_get_num_parameters) - 1].|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_parameter_data

> **:link: External:** False

> **FMOD Function:** [DSP::setParameterData](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setparameterdata)

<br />

This function sets a binary data parameter by index.

You write the binary data for the parameter to a buffer using the [Buffer functions](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) and then pass the buffer and the length of the data, in bytes, to this function. The first byte of the buffer is the first byte of the data.

> [!NOTE]
>
>  This function doesn't take an offset, so the first byte of data is at the start of the buffer (at an offset of 0 bytes).

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_parameter_data(dsp_ref, parameter_index, buffer, length)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index. A value in the range [0, [fmod_dsp_get_num_parameters](DSP#fmod_dsp_get_num_parameters) - 1].|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) that stores the data.|
|length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The length of the data in the buffer, in bytes.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_parameter_data

> **:link: External:** False

> **FMOD Function:** [DSP::getParameterData](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getparameterdata)

<br />

This function retrieves a binary data parameter by index.

It returns 0 if the function succeeds or a value greater than 0 that's the buffer size needed to store the parameter data. In this case you should resize the buffer to the return value using [buffer_resize](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_resize.htm).

The binary data is copied to the [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) that you specify. A total number of `length` bytes are written.

> [!NOTE]
>
>  This function doesn't take an offset, so the data is written to the start of the buffer (at an offset of 0 bytes).

> [!WARNING]
>
>  The [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) that receives the data should be large enough to hold the parameter value, as this function doesn't resize the buffer. Any parameter data beyond the length of the buffer will not be included.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_parameter_data(dsp_ref, parameter_index, buffer, length)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index. A value in the range [0, [fmod_dsp_get_num_parameters](DSP#fmod_dsp_get_num_parameters) - 1].|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) that receives the data.|
|length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The length of the data to copy into the buffer, in bytes.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
/// Step Event
var _required_size = fmod_dsp_get_parameter_data(dsp_fft, FMOD_DSP_FFT.SPECTRUMDATA, fft_buffer);
if (buffer_get_size(fft_buffer) < _required_size)
{
    buffer_resize(fft_buffer, _required_size);
}
```
The code example above attempts to get the spectrum data of an FFT DSP and store it in a buffer `fft_buffer`.
If the size of the buffer is less than the size returned, the buffer is resized.
Note that no new call to the function is made since this code executes in the Step event and will be executed again in the next step anyway.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_parameter_float

> **:link: External:** False

> **FMOD Function:** [DSP::setParameterFloat](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setparameterfloat)

<br />

This function sets a floating point parameter by index.

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_parameter_float(dsp_ref, parameter_index, value)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index. A value in the range [0, [fmod_dsp_get_num_parameters](DSP#fmod_dsp_get_num_parameters) - 1].|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter floating point data.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_parameter_float

> **:link: External:** False

> **FMOD Function:** [DSP::getParameterFloat](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getparameterfloat)

<br />

This function retrieves a floating point parameter by index.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_parameter_float(dsp_ref, parameter_index)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index. A value in the range [0, [fmod_dsp_get_num_parameters](DSP#fmod_dsp_get_num_parameters) - 1].|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_parameter_int

> **:link: External:** False

> **FMOD Function:** [DSP::setParameterInt](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setparameterint)

<br />

This function sets an integer parameter by index.

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_parameter_int(dsp_ref, parameter_index, value)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index. A value in the range [0, [fmod_dsp_get_num_parameters](DSP#fmod_dsp_get_num_parameters) - 1].|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter integer data.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_parameter_int

> **:link: External:** False

> **FMOD Function:** [DSP::getParameterInt](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getparameterint)

<br />

This function retrieves an integer parameter by index.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_parameter_int(dsp_ref, parameter_index)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index. A value in the range [0, [fmod_dsp_get_num_parameters](DSP#fmod_dsp_get_num_parameters) - 1].|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_parameter_info

> **:link: External:** False

> **FMOD Function:** [DSP::getParameterInfo](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getparameterinfo)

<br />

This function retrieves information about a specified parameter.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_parameter_info(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [FmodDspParameterDesc](structs#fmoddspparameterdesc)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_channel_format

> **:link: External:** False

> **FMOD Function:** [DSP::setChannelFormat](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setchannelformat)

<br />

This function sets the PCM input format this DSP will receive when processing.

> [!NOTE]
>
>  Setting the number of channels on a unit will force either a down or up mix to that channel count before processing the DSP read/process callback.

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_channel_format(dsp_ref, channel_mask, num_channels, speaker_mode)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|channel_mask|[FMOD_CHANNELMASK](constants#fmod_channelmask)|Deprecated.|
|num_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of channels to be processed. A value in the range [0, [FMOD_MAX_CHANNEL_WIDTH](constants#fmod_max_channel_width)fmod_dsp_get_output_channel_format].|
|speaker_mode|[FMOD_SPEAKERMODE](constants#fmod_speakermode)|The speaker mode to describe the channel mapping.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_channel_format

> **:link: External:** False

> **FMOD Function:** [DSP::getChannelFormat](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getchannelformat)

<br />

This function retrieves the PCM input format this DSP will receive when processing.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_channel_format(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [FmodDSPChannelFormat](structs#fmoddspchannelformat)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_output_channel_format

> **:link: External:** False

> **FMOD Function:** [DSP::getOutputChannelFormat](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getoutputchannelformat)

<br />

This function retrieves the output format this DSP will produce when processing based on the input specified.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_output_channel_format(dsp_ref, channel_mask_in, num_channels_in, speaker_mode_in)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|channel_mask_in|[FMOD_CHANNELMASK](constants#fmod_channelmask)|Deprecated.|
|num_channels_in|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of channels for the input signal.|
|speaker_mode_in|[FMOD_SPEAKERMODE](constants#fmod_speakermode)|The speaker mode for the input signal.|

<br>

 <br>

<br>

**Returns:**

> [FmodDSPChannelFormat](structs#fmoddspchannelformat)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_metering_info

> **:link: External:** False

> **FMOD Function:** [DSP::getMeteringInfo](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getmeteringinfo)

<br />

This function retrieves the signal metering information.

> [!NOTE]
>
>  Requesting metering information when it hasn't been enabled will result in `FMOD_RESULT.ERR_BADCOMMAND`.

> [!NOTE]
>
>  `FMOD_INIT.PROFILE_METER_ALL` with [fmod_system_init](system#fmod_system_init) will automatically enable metering for all DSP units inside the mixer graph.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_metering_info(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [FmodDSPInOutMeteringInfo](structs#fmoddspinoutmeteringinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_metering_enabled

> **:link: External:** False

> **FMOD Function:** [DSP::setMeteringEnabled](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setmeteringenabled)

<br />

This function sets the input and output signal metering enabled states.

Input metering is pre-processing, while output metering is post-processing.

Enabled metering allows [fmod_dsp_get_metering_info](DSP#fmod_dsp_get_metering_info) to return metering information and allows FMOD profiling tools to visualize the levels.

> [!NOTE]
>
>  `FMOD_INIT.PROFILE_METER_ALL` with [fmod_system_init](system#fmod_system_init) will automatically enable metering for all DSP units inside the mixer graph.

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_metering_enabled(dsp_ref, enabled_in, enabled_out)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|enabled_in|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The metering enabled state for the input signal.|
|enabled_out|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The metering enabled state for the output signal.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_metering_enabled

> **:link: External:** False

> **FMOD Function:** [DSP::getMeteringEnabled](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getmeteringenabled)

<br />

This function retrieves the input and output signal metering enabled states.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_metering_enabled(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [FmodDSPMeteringEnableInfo](structs#fmoddspmeteringenableinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_active

> **:link: External:** False

> **FMOD Function:** [DSP::setActive](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setactive)

<br />

This function sets the processing active state.

If `active` is false, processing of this unit and its inputs are stopped.

> [!NOTE]
>
>  When created, a DSP is inactive. If [fmod_channel_control_add_dsp](channel_control#fmod_channel_control_add_dsp) is used it will automatically be activated, otherwise it must be set to active manually.

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_active(dsp_ref, active)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The active state. Default is `false`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_active

> **:link: External:** False

> **FMOD Function:** [DSP::getActive](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getactive)

<br />

This function retrieves the processing active state.

If `active` is false, processing of this unit and its inputs are stopped.

> [!NOTE]
>
>  When created, a DSP is inactive. If [fmod_channel_control_add_dsp](channel_control#fmod_channel_control_add_dsp) is used it will automatically be activated, otherwise it must be set to active manually.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_active(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_bypass

> **:link: External:** False

> **FMOD Function:** [DSP::setBypass](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setbypass)

<br />

This function sets the processing bypass state.

If `bypass` is `true`, processing of this unit is skipped but it continues to process its inputs.

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_bypass(dsp_ref, bypass)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|bypass|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The bypass state. Default is `false`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_bypass

> **:link: External:** False

> **FMOD Function:** [DSP::getBypass](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getbypass)

<br />

This function retrieves the processing bypass state.

If the returned value is `true`, processing of this unit is skipped but it continues to process its inputs.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_bypass(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_wet_dry_mix

> **:link: External:** False

> **FMOD Function:** [DSP::setWetDryMix](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setwetdrymix)

<br />

This function sets the scale of the wet and dry signal components.

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_wet_dry_mix(dsp_ref, prewet, postwet, dry)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|prewet|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The level of the 'Dry' (pre-processed signal) mix that is processed by the DSP. 0 = silent, 1 = full. Negative level inverts the signal. Values larger than 1 amplify the signal. Default is 1.|
|postwet|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The level of the 'Wet' (post-processed signal) mix that is output. 0 = silent, 1 = full. Negative level inverts the signal. Values larger than 1 amplify the signal. Default is 1.|
|dry|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The level of the 'Dry' (pre-processed signal) mix that is output. 0 = silent, 1 = full. Negative level inverts the signal. Values larger than 1 amplify the signal. The default is 0.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_wet_dry_mix

> **:link: External:** False

> **FMOD Function:** [DSP::getWetDryMix](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getwetdrymix)

<br />

This function retrieves the scale of the wet and dry signal components.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_wet_dry_mix(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [FmodDSPWetDryMixInfo](structs#fmoddspwetdrymixinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_idle

> **:link: External:** False

> **FMOD Function:** [DSP::getIdle](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getidle)

<br />

This function retrieves the idle state.

A DSP is considered idle when it stops receiving input signal and all internal processing of stored input has been exhausted.

Each DSP type has the potential to have differing idle behaviour based on the type of effect. A reverb or echo may take a longer time to go idle after it stops receiving a valid signal, compared to an effect with a shorter tail length like an EQ filter.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_idle(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_reset

> **:link: External:** False

> **FMOD Function:** [DSP::reset](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_reset)

<br />

This function resets a DSP's internal state ready for new input signal.

This will clear all internal state derived from input signal while retaining any set parameter values. The intended use of the function is to avoid audible artifacts if moving the DSP from one part of the DSP network to another.

<br>

**Syntax:**

> ```gml
> fmod_dsp_reset(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_release

> **:link: External:** False

> **FMOD Function:** [DSP::release](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_release)

<br />

This function frees a DSP object.

If the DSP is not removed from the network with [fmod_channel_control_remove_dsp](channel_control#fmod_channel_control_remove_dsp) after being added with [fmod_channel_control_add_dsp](channel_control#fmod_channel_control_add_dsp), it will not release and [fmod_last_result](misc#fmod_last_result) will return `FMOD_RESULT.ERR_DSP_INUSE`.

<br>

**Syntax:**

> ```gml
> fmod_dsp_release(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_type

> **:link: External:** False

> **FMOD Function:** [DSP::getType](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_gettype)

<br />

This function retrieves the pre-defined type of an FMOD registered DSP unit.

This is only valid for built-in FMOD effects. Any user plugins will simply return `FMOD_DSP_TYPE.UNKNOWN`.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_type(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [FMOD_DSP_TYPE](constants#fmod_dsp_type)

The DSP type.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_info

> **:link: External:** False

> **FMOD Function:** [DSP::getInfo](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getinfo)

<br />

This function retrieves information about this DSP unit.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_info(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [FmodDSPInfo](structs#fmoddspinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_cpu_usage

> **:link: External:** False

> **FMOD Function:** [DSP::getCPUUsage](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getcpuusage)

<br />

This function retrieves statistics on the mixer thread CPU usage for this unit.

> [!NOTE]
>
>  `FMOD_INIT.PROFILE_ENABLE` with [fmod_system_init](system#fmod_system_init) is required to call this function.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_cpu_usage(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [FmodCPUTimeUsage](structs#fmodcputimeusage)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_user_data

> **:link: External:** False

> **FMOD Function:** [DSP::setUserData](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setuserdata)

<br />

This function sets a floating-point user value associated with this object.

> [!NOTE]
>
>  While FMOD supports arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to set a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_user_data(dsp_ref, data)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The floating point value stored on this object.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_user_data

> **:link: External:** False

> **FMOD Function:** [DSP::getUserData](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getuserdata)

<br />

This function retrieves a floating point user value associated with this object.

> [!NOTE]
>
>  While FMOD supports arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to get a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_user_data(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_set_callback

> **:link: External:** False

> **FMOD Function:** [DSP::setCallback](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_setcallback)

<br />

This function enables DSP notifications for the given DSP.

When enabled, callbacks for this DSP will be triggered as an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fmod_dsp_set_callback(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"fmod_dsp_set_callback"`.|
|kind|[FMOD_DSP_CALLBACK_TYPE](constants#fmod_dsp_callback_type)|The kind of DSP callback.|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The DSP for which this callback is triggered.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|OPTIONAL The index of the DSP parameter that's released (only included when `kind` is `FMOD_DSP_CALLBACK_TYPE.DATAPARAMETERRELEASE`).|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_dsp_get_system_object

> **:link: External:** False

> **FMOD Function:** [DSP::getSystemObject](https://www.fmod.com/docs/2.03/api/core-api-dsp.html#dsp_getsystemobject)

<br />

This function retrieves the parent System object.

<br>

**Syntax:**

> ```gml
> fmod_dsp_get_system_object(dsp_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a DSP.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>