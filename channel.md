<a id="top"></a>

# **Channel**

> **FMOD Object:** [Channel](https://www.fmod.com/docs/2.03/api/core-api-channel.html)

<br />

This module holds functionality related to Channels, which are a source of audio signal that connects to the [ChannelGroup](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html) mixing hierarchy.

Create a channel with [fmod_system_play_sound](system#fmod_system_play_sound) or [fmod_system_play_dsp](system#fmod_system_play_dsp).

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_channel_set_frequency](channel#fmod_channel_set_frequency)
* [fmod_channel_get_frequency](channel#fmod_channel_get_frequency)
* [fmod_channel_set_priority](channel#fmod_channel_set_priority)
* [fmod_channel_get_priority](channel#fmod_channel_get_priority)
* [fmod_channel_set_position](channel#fmod_channel_set_position)
* [fmod_channel_get_position](channel#fmod_channel_get_position)
* [fmod_channel_set_channel_group](channel_group#fmod_channel_set_channel_group)
* [fmod_channel_get_channel_group](channel_group#fmod_channel_get_channel_group)
* [fmod_channel_set_loop_count](channel#fmod_channel_set_loop_count)
* [fmod_channel_get_loop_count](channel#fmod_channel_get_loop_count)
* [fmod_channel_set_loop_points](channel#fmod_channel_set_loop_points)
* [fmod_channel_get_loop_points](channel#fmod_channel_get_loop_points)
* [fmod_channel_is_virtual](channel#fmod_channel_is_virtual)
* [fmod_channel_get_current_sound](channel#fmod_channel_get_current_sound)
* [fmod_channel_get_index](channel#fmod_channel_get_index)
* [fmod_channel_get_system_object](channel#fmod_channel_get_system_object)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_set_frequency

> **:link: External:** False

> **FMOD Function:** [Channel::setFrequency](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_setfrequency)

<br />

This function sets the frequency or playback rate.

> [!NOTE]
>
>  The default frequency is determined by the audio format of the [Sound](https://www.fmod.com/docs/2.03/api/core-api-sound.html) or [DSP](https://www.fmod.com/docs/2.03/api/core-api-dsp.html).

> [!NOTE]
>
>  Sounds opened as `FMOD_MODE.CREATESAMPLE` (not `FMOD_MODE.CREATESTREAM` or `FMOD_MODE.CREATECOMPRESSEDSAMPLE`) can be played backwards by giving a negative frequency.

<br>

**Syntax:**

> ```gml
> fmod_channel_set_frequency(channel_ref, frequency)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|
|frequency|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The playback rate, expressed in Hertz.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_get_frequency

> **:link: External:** False

> **FMOD Function:** [Channel::getFrequency](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_getfrequency)

<br />

This function retrieves the playback frequency or playback rate.

<br>

**Syntax:**

> ```gml
> fmod_channel_get_frequency(channel_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_set_priority

> **:link: External:** False

> **FMOD Function:** [Channel::setPriority](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_setpriority)

<br />

This function sets the priority used for virtual voice ordering.

> [!NOTE]
>
>  Priority is used as a coarse grain control for the virtual voice system, lower priority channels will always be stolen before higher ones. For channels of equal priority, those with the quietest [fmod_channel_control_get_audibility](channel_control#fmod_channel_control_get_audibility) value will be stolen first.

See the FMOD [Virtual Voices](https://www.fmod.com/docs/2.03/api/white-papers-virtual-voices.html) guide for more information.

<br>

**Syntax:**

> ```gml
> fmod_channel_set_priority(channel_ref, priority)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The priority value where 0 represents most important and 256 represents least important. The default is 128.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_get_priority

> **:link: External:** False

> **FMOD Function:** [Channel::getPriority](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_getpriority)

<br />

This function retrieves the priority used for virtual voice ordering.

The function returns the priority value where 0 represents most important and 256 represents least important.

> [!NOTE]
>
>  Priority is used as a coarse grain control for the virtual voice system, lower priority channels will always be stolen before higher ones. For channels of equal priority, those with the quietest [fmod_channel_control_get_audibility](channel_control#fmod_channel_control_get_audibility) value will be stolen first.

<br>

**Syntax:**

> ```gml
> fmod_channel_get_priority(channel_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

priority

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_set_position

> **:link: External:** False

> **FMOD Function:** [Channel::setPosition](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_setposition)

<br />

This function sets the current playback position.

> [!NOTE]
>
>  Certain [FMOD_TIMEUNIT](constants#fmod_timeunit) types are always available: `FMOD_TIMEUNIT.PCM`, `FMOD_TIMEUNIT.PCMBYTES` and `FMOD_TIMEUNIT.MS`. The others are format specific such as `FMOD_TIMEUNIT.MODORDER` / `FMOD_TIMEUNIT.MODROW` / `FMOD_TIMEUNIT.MODPATTERN` which is specific to files of type MOD / S3M / XM / IT.

> [!NOTE]
>
>  If playing a Sound created with [fmod_system_create_stream](system#fmod_system_create_stream) or `FMOD_MODE.CREATESTREAM` changing the position may cause a slow reflush operation while the file seek and decode occurs. You can avoid this by creating the stream with `FMOD_MODE.NONBLOCKING`. This will cause the stream to go into `FMOD_OPENSTATE.SETPOSITION` state (see [fmod_sound_get_open_state](sound#fmod_sound_get_open_state)) and Sound commands will return `FMOD_RESULT.ERR_NOTREADY`. [fmod_channel_get_position](channel#fmod_channel_get_position) will also not update until this non-blocking set position operation has completed.

> [!NOTE]
>
>  Using a VBR source that does not have an associated seek table or seek information (such as MP3 or MOD/S3M/XM/IT) may cause inaccurate seeking if you specify `FMOD_TIMEUNIT.MS` or `FMOD_TIMEUNIT.PCM`. If you want FMOD to create a PCM vs bytes seek table so that seeking is accurate, you will have to specify `FMOD_MODE.ACCURATETIME` when loading or opening the sound. This means there is a slight delay as FMOD scans the whole file when loading the sound to create this table.

<br>

**Syntax:**

> ```gml
> fmod_channel_set_position(channel_ref, position, time_unit)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|
|position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The playback position.|
|time_unit|[FMOD_TIMEUNIT](constants#fmod_timeunit)|The time units in which the `position` parameter is expressed.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_get_position

> **:link: External:** False

> **FMOD Function:** [Channel::getPosition](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_getposition)

<br />

This function retrieves the current playback position.

> [!NOTE]
>
>  Certain [FMOD_TIMEUNIT](constants#fmod_timeunit) types are always available: `FMOD_TIMEUNIT.PCM`, `FMOD_TIMEUNIT.PCMBYTES` and `FMOD_TIMEUNIT.MS`. The others are format specific such as `FMOD_TIMEUNIT.MODORDER` / `FMOD_TIMEUNIT.MODROW` / `FMOD_TIMEUNIT.MODPATTERN` which is specific to files of type MOD / S3M / XM / IT.

> [!NOTE]
>
>  If `FMOD_TIMEUNIT.MS` or `FMOD_TIMEUNIT.PCMBYTES` are used, the value is internally converted from `FMOD_TIMEUNIT.PCM`, so the retrieved value may not exactly match the set value.

<br>

**Syntax:**

> ```gml
> fmod_channel_get_position(channel_ref, time_unit)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|
|time_unit|[FMOD_TIMEUNIT](constants#fmod_timeunit)|The time units in which the `position` parameter is expressed.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_set_channel_group

> **:link: External:** False

> **FMOD Function:** [Channel::setChannelGroup](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_setchannelgroup)

<br />

This function sets the channelgroup this object outputs to.

> [!NOTE]
>
>  A channelgroup may contain many channels.

> [!NOTE]
>
>  Channels may only output to a single channelgroup. This operation will remove it from the previous group first.

<br>

**Syntax:**

> ```gml
> fmod_channel_set_channel_group(channel_ref, channel_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to the channelgroup to use as the output group.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_get_channel_group

> **:link: External:** False

> **FMOD Function:** [Channel::getChannelGroup](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_getchannelgroup)

<br />

This function retrieves the ChannelGroup this object outputs to.

<br>

**Syntax:**

> ```gml
> fmod_channel_get_channel_group(channel_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_set_loop_count

> **:link: External:** False

> **FMOD Function:** [Channel::setLoopCount](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_setloopcount)

<br />

This function sets the number of times to loop before stopping.

> [!NOTE]
>
>  The 'mode' of the sound or channel must be `FMOD_MODE.LOOP_NORMAL` or `FMOD_MODE.LOOP_BIDI` for this function to work.

<br>

**Syntax:**

> ```gml
> fmod_channel_set_loop_count(channel_ref, loop_count)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|
|loop_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of times to loop before stopping where 0 represents "oneshot", 1 represents "loop once then stop" and -1 represents "loop forever".|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_get_loop_count

> **:link: External:** False

> **FMOD Function:** [Channel::getLoopCount](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_getloopcount)

<br />

This function retrieves the number of times to loop before stopping.

The returned value is the times to loop before stopping where 0 represents "oneshot", 1 represents "loop once then stop" and -1 represents "loop forever".

> [!NOTE]
>
>  This is the current loop countdown value that will decrement as it plays until reaching 0. You can reset it with [fmod_channel_set_loop_count](channel#fmod_channel_set_loop_count).

<br>

**Syntax:**

> ```gml
> fmod_channel_get_loop_count(channel_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_set_loop_points

> **:link: External:** False

> **FMOD Function:** [Channel::setLoopPoints](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_setlooppoints)

<br />

This function sets the loop start and end points.

Loop points may only be set on a channel playing a sound, not a channel playing a DSP (See [fmod_system_play_dsp](system#fmod_system_play_dsp)).

> [!NOTE]
>
>  Valid [FMOD_TIMEUNIT](constants#fmod_timeunit) types are `FMOD_TIMEUNIT.PCM`, `FMOD_TIMEUNIT.MS`, `FMOD_TIMEUNIT.PCMBYTES`. Any other time units return `FMOD_RESULT.ERR_FORMAT`.
> If `FMOD_TIMEUNIT.MS` or `FMOD_TIMEUNIT.PCMBYTES` are used, the value is internally converted from `FMOD_TIMEUNIT.PCM`, so the retrieved value may not exactly match the set value.

The Channel's mode must be set to `FMOD_MODE.LOOP_NORMAL` or `FMOD_MODE.LOOP_BIDI` for loop points to affect playback.

See also: [Streaming Issues](https://www.fmod.com/docs/2.03/api/glossary.html#streaming-issues)

<br>

**Syntax:**

> ```gml
> fmod_channel_set_loop_points(channel_ref, loop_start, loop_start_type, loop_end, loop_end_type)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|
|loop_start|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The loop start point.|
|loop_start_type|[FMOD_TIMEUNIT](constants#fmod_timeunit)|The time units in which the `loop_start` parameter is expressed.|
|loop_end|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The loop end point.|
|loop_end_type|[FMOD_TIMEUNIT](constants#fmod_timeunit)|The time units in which the `loop_end` parameter is expressed.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_get_loop_points

> **:link: External:** False

> **FMOD Function:** [Channel::getLoopPoints](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_getlooppoints)

<br />

This function retrieves the loop start and end points.

> [!NOTE]
>
>  Valid [FMOD_TIMEUNIT](constants#fmod_timeunit) types are `FMOD_TIMEUNIT.PCM`, `FMOD_TIMEUNIT.MS`, `FMOD_TIMEUNIT.PCMBYTES`. For all other time units [fmod_last_result](misc#fmod_last_result) returns `FMOD_RESULT.ERR_FORMAT`.
> If `FMOD_TIMEUNIT.MS` or `FMOD_TIMEUNIT.PCMBYTES` are used, the value is internally converted from `FMOD_TIMEUNIT.PCM`, so the retrieved value may not exactly match the set value.

<br>

**Syntax:**

> ```gml
> fmod_channel_get_loop_points(channel_ref, loop_start_type, loop_end_type)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|
|loop_start_type|[FMOD_TIMEUNIT](constants#fmod_timeunit)|The time units in which to return `loop_start`|
|loop_end_type|[FMOD_TIMEUNIT](constants#fmod_timeunit)|The time units in which to return `loop_end`|

<br>

 <br>

<br>

**Returns:**

> [FmodLoopPoints](structs#fmodlooppoints)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_is_virtual

> **:link: External:** False

> **FMOD Function:** [Channel::isVirtual](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_isvirtual)

<br />

This function retrieves whether the channel is being emulated by the virtual voice system.

If `true` is returned, the channel is silent / emulated. If `false` is returned, the channel is audible / real.

See the FMOD [Virtual Voices](https://www.fmod.com/docs/2.03/api/white-papers-virtual-voices.html) guide for more information.

<br>

**Syntax:**

> ```gml
> fmod_channel_is_virtual(channel_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_get_current_sound

> **:link: External:** False

> **FMOD Function:** [Channel::getCurrentSound](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_getcurrentsound)

<br />

This function retrieves the currently playing sound.

> [!NOTE]
>
>  The function may return 0 if no sound is playing.

<br>

**Syntax:**

> ```gml
> fmod_channel_get_current_sound(channel_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_get_index

> **:link: External:** False

> **FMOD Function:** [Channel::getIndex](https://www.fmod.com/docs/2.03/api/core-api-channel.html#channel_getindex)

<br />

This function retrieves the index of this object in the system channel pool.

> [!NOTE]
>
>  This value is in the range \[0, `max_channels` value passed to [fmod_system_init](system#fmod_system_init) - 1\].

<br>

**Syntax:**

> ```gml
> fmod_channel_get_index(channel_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_get_system_object

> **:link: External:** False

> **FMOD Function:** [ChannelControl::getSystemObject](https://www.fmod.com/docs/2.03/api/core-api-channelcontrol.html#channelcontrol_getsystemobject)

<br />

This function retrieves the system that created this object.

<br>

**Syntax:**

> ```gml
> fmod_channel_get_system_object(channel_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a channel.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>