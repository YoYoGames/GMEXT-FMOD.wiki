<a id="top"></a>

# **Event Instance**

> **FMOD Object:** [Studio::EventInstance](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html)

<br />

This module holds functionality related to instances of an FMOD Studio Event.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_studio_event_instance_start](event_instance#fmod_studio_event_instance_start)
* [fmod_studio_event_instance_stop](event_instance#fmod_studio_event_instance_stop)
* [fmod_studio_event_instance_get_playback_state](event_instance#fmod_studio_event_instance_get_playback_state)
* [fmod_studio_event_instance_set_paused](event_instance#fmod_studio_event_instance_set_paused)
* [fmod_studio_event_instance_get_paused](event_instance#fmod_studio_event_instance_get_paused)
* [fmod_studio_event_instance_keyoff](event_instance#fmod_studio_event_instance_keyoff)
* [fmod_studio_event_instance_set_pitch](event_instance#fmod_studio_event_instance_set_pitch)
* [fmod_studio_event_instance_get_pitch](event_instance#fmod_studio_event_instance_get_pitch)
* [fmod_studio_event_instance_set_property](event_instance#fmod_studio_event_instance_set_property)
* [fmod_studio_event_instance_get_property](event_instance#fmod_studio_event_instance_get_property)
* [fmod_studio_event_instance_set_timeline_position](event_instance#fmod_studio_event_instance_set_timeline_position)
* [fmod_studio_event_instance_get_timeline_position](event_instance#fmod_studio_event_instance_get_timeline_position)
* [fmod_studio_event_instance_set_volume](event_instance#fmod_studio_event_instance_set_volume)
* [fmod_studio_event_instance_get_volume](event_instance#fmod_studio_event_instance_get_volume)
* [fmod_studio_event_instance_is_virtual](event_instance#fmod_studio_event_instance_is_virtual)
* [fmod_studio_event_instance_set_3d_attributes](event_instance#fmod_studio_event_instance_set_3d_attributes)
* [fmod_studio_event_instance_get_3d_attributes](event_instance#fmod_studio_event_instance_get_3d_attributes)
* [fmod_studio_event_instance_set_listener_mask](event_instance#fmod_studio_event_instance_set_listener_mask)
* [fmod_studio_event_instance_get_listener_mask](event_instance#fmod_studio_event_instance_get_listener_mask)
* [fmod_studio_event_instance_get_min_max_distance](event_instance#fmod_studio_event_instance_get_min_max_distance)
* [fmod_studio_event_instance_set_parameter_by_name](event_instance#fmod_studio_event_instance_set_parameter_by_name)
* [fmod_studio_event_instance_set_parameter_by_name_with_label](event_instance#fmod_studio_event_instance_set_parameter_by_name_with_label)
* [fmod_studio_event_instance_get_parameter_by_name](event_instance#fmod_studio_event_instance_get_parameter_by_name)
* [fmod_studio_event_instance_set_parameter_by_id](event_instance#fmod_studio_event_instance_set_parameter_by_id)
* [fmod_studio_event_instance_set_parameter_by_id_with_label](event_instance#fmod_studio_event_instance_set_parameter_by_id_with_label)
* [fmod_studio_event_instance_get_parameter_by_id](event_instance#fmod_studio_event_instance_get_parameter_by_id)
* [fmod_studio_event_instance_get_channel_group](event_instance#fmod_studio_event_instance_get_channel_group)
* [fmod_studio_event_instance_set_reverb_level](event_instance#fmod_studio_event_instance_set_reverb_level)
* [fmod_studio_event_instance_get_reverb_level](event_instance#fmod_studio_event_instance_get_reverb_level)
* [fmod_studio_event_instance_get_cpu_usage](event_instance#fmod_studio_event_instance_get_cpu_usage)
* [fmod_studio_event_instance_get_memory_usage](event_instance#fmod_studio_event_instance_get_memory_usage)
* [fmod_studio_event_instance_set_callback](event_instance#fmod_studio_event_instance_set_callback)
* [fmod_studio_event_instance_set_user_data](event_instance#fmod_studio_event_instance_set_user_data)
* [fmod_studio_event_instance_get_user_data](event_instance#fmod_studio_event_instance_get_user_data)
* [fmod_studio_event_instance_get_description](event_instance#fmod_studio_event_instance_get_description)
* [fmod_studio_event_instance_release](event_instance#fmod_studio_event_instance_release)
* [fmod_studio_event_instance_is_valid](event_instance#fmod_studio_event_instance_is_valid)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_start

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::start](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_start)

<br />

This function starts playback.

If the instance was already playing then calling this function will restart the event.

Generally it is a best practice to call [fmod_studio_event_instance_release](event_instance#fmod_studio_event_instance_release) on event instances immediately after starting them, unless you want to play the event instance multiple times or explicitly stop it and start it again later.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_start(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_stop

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::stop](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_stop)

<br />

This function stops playback.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_stop(event_instance_ref, mode)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|mode|[FMOD_STUDIO_STOP_MODE](constants#fmod_studio_stop_mode)|The stop mode to use.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_playback_state

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getPlaybackState](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getplaybackstate)

<br />

This function retrieves the playback state of the EventInstance.

If the instance is invalid, this will return `FMOD_STUDIO_PLAYBACK_STATE.STOPPED`.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_playback_state(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [FMOD_STUDIO_PLAYBACK_STATE](constants#fmod_studio_playback_state)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_paused

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setPaused](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setpaused)

<br />

This function sets the pause state of the EventInstance.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_paused(event_instance_ref, pause)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|pause|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to pause, `false` to unpause|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_paused

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getPaused](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getpaused)

<br />

This function returns the pause state of the EventInstance (`true` if paused, otherwise `false`).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_paused(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_keyoff

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::keyOff](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_keyoff)

<br />

This function allows an event to continue past a sustain point.

Multiple sustain points may be bypassed ahead of time and the key off count will be decremented each time the timeline cursor passes a sustain point.

This results in `FMOD_RESULT.ERR_EVENT_NOTFOUND` (in the next call to [fmod_last_result](misc#fmod_last_result)) if the event has no sustain points.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_keyoff(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_pitch

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setPitch](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setpitch)

<br />

This function sets the pitch multiplier.

The pitch multiplier is used to modulate the event instance's pitch. The pitch multiplier can be set to any value greater than or equal to zero but the final combined pitch is clamped to the range [0, 100] before being applied.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_pitch(event_instance_ref, pitch)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|pitch|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pitch multiplier, range: (0, inf), default: 1|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_pitch

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getPitch](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getpitch)

<br />

This function retrieves the pitch multiplier assigned to the EventInstance.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_pitch(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_property

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setProperty](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setproperty)

<br />

This function sets the value of a built-in property.

This will override the value set in Studio. Using the default [FMOD_STUDIO_EVENT_PROPERTY](constants#fmod_studio_event_property) value (e.g. -1) will revert back to the default values set in Studio.

An FMOD spatializer or object spatializer may override the values set for `FMOD_STUDIO_EVENT_PROPERTY.MINIMUM_DISTANCE` and `FMOD_STUDIO_EVENT_PROPERTY.MAXIMUM_DISTANCE`.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_property(event_instance_ref, property, value)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|property|[FMOD_STUDIO_EVENT_PROPERTY](constants#fmod_studio_event_property)|Property type to set.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Property value to set.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_property

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getProperty](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getproperty)

<br />

This function retrieves the value of a built-in property.

A default [FMOD_STUDIO_EVENT_PROPERTY](constants#fmod_studio_event_property) value means that the Instance is using the value set in Studio and it has not been overridden using [fmod_studio_event_instance_set_property](event_instance#fmod_studio_event_instance_set_property).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_property(event_instance_ref, property)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|property|[FMOD_STUDIO_EVENT_PROPERTY](constants#fmod_studio_event_property)|Property type to get the value of.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_timeline_position

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setTimelinePosition](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_settimelineposition)

<br />

This function sets the timeline cursor position.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_timeline_position(event_instance_ref, position)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The timeline position in milliseconds.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_timeline_position

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getTimelinePosition](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_gettimelineposition)

<br />

This function retrieves the timeline cursor position.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_timeline_position(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_volume

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setVolume](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setvolume)

<br />

This function sets the volume level.

This volume is applied as a scaling factor for the event volume. It does not override the volume level set in FMOD Studio, nor any internal volume automation or modulation.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_volume(event_instance_ref, volume)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Volume, Range: (0, inf), Default: 1|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_volume

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getVolume](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getvolume)

<br />

This function retrieves the volume level.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_volume(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioEventInstanceVolume](structs#fmodstudioeventinstancevolume)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_is_virtual

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::isVirtual](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_isvirtual)

<br />

This function checks whether an event instance has been virtualized due to the polyphony limit being exceeded (`true` or `false`).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_is_virtual(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_3d_attributes

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::set3DAttributes](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_set3dattributes)

<br />

This function sets the 3D attributes for the given EventInstance.

An event's 3D attributes specify its position, velocity and orientation. The 3D attributes are used to calculate 3D panning, doppler and the values of automatic distance and angle parameters.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_3d_attributes(event_instance_ref, attributes)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|attributes|[Fmod3DAttributes](structs#fmod3dattributes)|The 3D attributes struct.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_3d_attributes

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::get3DAttributes](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_get3dattributes)

<br />

This function retrieves the 3D attributes struct for the given EventInstance.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_3d_attributes(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Fmod3DAttributes](structs#fmod3dattributes)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_listener_mask

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setListenerMask](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setlistenermask)

<br />

This function sets the listener mask.

The listener mask controls which listeners are considered when calculating 3D panning and the values of listener relative [automatic parameters](https://www.fmod.com/docs/2.03/api/glossary.html#automatic-parameter).

To create the mask you must perform bitwise OR and shift operations, the basic form is `1 << listener_index` OR'd together with other required listener indices.
For example to create a mask for listener index 0 and 2 the calculation would be `mask = (1 << 0) | (1 << 2)`, to include all listeners use the default mask of `0xFFFFFFFF`.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_listener_mask(event_instance_ref, mask)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|mask|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Listener mask (default: 0xFFFFFFFF)|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_listener_mask

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getListenerMask](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getlistenermask)

<br />

This function retrieves the listener mask.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_listener_mask(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_min_max_distance

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getMinMaxDistance](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getminmaxdistance)

<br />

This function retrieves the minimum and maximum distances for 3D attenuation as an [FmodMinMaxDistance](structs#fmodminmaxdistance) struct.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_min_max_distance(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [FmodMinMaxDistance](structs#fmodminmaxdistance)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_parameter_by_name

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setParameterByName](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setparameterbyname)

<br />

This function sets a parameter value by name.

The value will be set instantly regardless of `ignoreseekspeed` when the Event playback state is `FMOD_STUDIO_PLAYBACK_STATE.STOPPED`.

If the specified parameter is read only, is an automatic parameter or is not of type `FMOD_STUDIO_PARAMETER_TYPE.GAME_CONTROLLED` then `FMOD_RESULT.ERR_INVALID_PARAM` is returned in the next [fmod_last_result](misc#fmod_last_result) call.

If the event has no parameter matching name then `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next [fmod_last_result](misc#fmod_last_result) call.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_parameter_by_name(event_instance_ref, name, value, ignore_seek_speed=false)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name (case-insensitive, UTF-8 string).|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Value for given name.|
|ignore_seek_speed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to ignore the parameter's seek speed and set the value immediately.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_parameter_by_name_with_label

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setParameterByNameWithLabel](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setparameterbynamewithlabel)

<br />

This function sets a parameter value by name, looking up the value label.

The value will be set instantly regardless of `ignoreseekspeed` when the Event playback state is `FMOD_STUDIO_PLAYBACK_STATE.STOPPED`.

If the specified parameter is read only, is an automatic parameter or is not of type `FMOD_STUDIO_PARAMETER_TYPE.GAME_CONTROLLED` then `FMOD_RESULT.ERR_INVALID_PARAM` is returned in the next [fmod_last_result](misc#fmod_last_result) call.

If the event has no parameter matching name then `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next [fmod_last_result](misc#fmod_last_result) call.

If the specified label is not found, `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next [fmod_last_result](misc#fmod_last_result) call. This lookup is case sensitive.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_parameter_by_name_with_label(event_instance_ref, name, label, ignore_seek_speed=false)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name (case-insensitive, UTF-8 string).|
|label|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Labeled value for the given name.|
|ignore_seek_speed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to ignore the parameter's seek speed and set the value immediately.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_parameter_by_name

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getParameterByName](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getparameterbyname)

<br />

This function retrieves a parameter value by name.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_parameter_by_name(event_instance_ref, name)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name (case-insensitive, UTF-8 string).|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioParameter](structs#fmodstudioparameter)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_parameter_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setParameterByID](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setparameterbyid)

<br />

This function sets a parameter value by unique identifier.

The value will be set instantly regardless of `ignoreseekspeed` when the Event playback state is `FMOD_STUDIO_PLAYBACK_STATE.STOPPED`.

If the specified parameter is read only, is an automatic parameter or is not of type `FMOD_STUDIO_PARAMETER_TYPE.GAME_CONTROLLED` then `FMOD_RESULT.ERR_INVALID_PARAM` is returned in the next [fmod_last_result](misc#fmod_last_result) call.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_parameter_by_id(event_instance_ref, parameter_id, value, ignore_seek_speed=false)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|Parameter identifier.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Value for given identifier.|
|ignore_seek_speed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to ignore the parameter's seek speed and set the value immediately.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_parameter_by_id_with_label

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setParameterByIDWithLabel](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setparameterbyidwithlabel)

<br />

This function sets a parameter value by unique identifier, looking up the value label.

The value will be set instantly regardless of `ignoreseekspeed` when the Event playback state is `FMOD_STUDIO_PLAYBACK_STATE.STOPPED`.

If the specified parameter is read only, is an automatic parameter or is not of type `FMOD_STUDIO_PARAMETER_TYPE.GAME_CONTROLLED` then `FMOD_RESULT.ERR_INVALID_PARAM` is returned in the next [fmod_last_result](misc#fmod_last_result) call.

If the specified label is not found, `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next [fmod_last_result](misc#fmod_last_result) call. This lookup is case sensitive.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_parameter_by_id_with_label(event_instance_ref, parameter_id, label, ignore_seek_speed=false)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|Parameter identifier.|
|label|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Labeled value for given name.|
|ignore_seek_speed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to ignore the parameter's seek speed and set the value immediately.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_parameter_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getParameterByID](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getparameterbyid)

<br />

This function retrieves a parameter value by unique identifier.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_parameter_by_id(event_instance_ref, parameter_id)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|The parameter identifier.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioParameter](structs#fmodstudioparameter)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_channel_group

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getChannelGroup](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getchannelgroup)

<br />

This function retrieves the core `ChannelGroup` corresponding to the master track.

Until the event instance has been fully created this function will result in `FMOD_RESULT.ERR_STUDIO_NOT_LOADED` (in the next [fmod_last_result](misc#fmod_last_result) call).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_channel_group(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_reverb_level

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setReverbLevel](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setreverblevel)

<br />

This function sets the core reverb send level.

This controls the send level for the signal from the event instance to a core reverb instance.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_reverb_level(event_instance_ref, index, level)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Core reverb instance index, Range: [0, 3]|
|level|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Reverb send level, Linear, Range: [0, 1], Default: 0\|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_reverb_level

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getReverbLevel](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getreverblevel)

<br />

This function retrieves the core reverb send level.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_reverb_level(event_instance_ref, index)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Core reverb instance index, Range: [0, 3]|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_cpu_usage

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getCPUUsage](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getcpuusage)

<br />

This function retrieves the event CPU usage data.

`FMOD_INIT.PROFILE_ENABLE` with [fmod_system_init](system#fmod_system_init) is required to call this function.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_cpu_usage(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [FmodCPUUsage](structs#fmodcpuusage)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_memory_usage

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getMemoryUsage](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getmemoryusage)

<br />

This function retrieves memory usage statistics.

Memory usage statistics are only available in logging builds, in release builds the struct will contain zero for all values.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_memory_usage(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioMemoryUsage](structs#fmodstudiomemoryusage)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_callback

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setCallback](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setcallback)

<br />

This function enables the user callback in the Async Social event.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_callback(event_instance_ref, type)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|type|[FMOD_STUDIO_EVENT_CALLBACK](constants#fmod_studio_event_callback)|Bitfield specifying which callback types are required.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"fmod_studio_event_description_set_callback"`|
|kind|[FMOD_STUDIO_EVENT_CALLBACK](constants#fmod_studio_event_callback)|The callback type passed into the original function.|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the EventInstance that has changed state.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Valid when kind=`FMOD_STUDIO_EVENT_CALLBACK.CREATE_PROGRAMMER_SOUND` or `FMOD_STUDIO_EVENT_CALLBACK.DESTROY_PROGRAMMER_SOUND` or `FMOD_STUDIO_EVENT_CALLBACK.TIMELINE_MARKER`|
|sub_sound_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Valid when kind=`FMOD_STUDIO_EVENT_CALLBACK.CREATE_PROGRAMMER_SOUND` or `FMOD_STUDIO_EVENT_CALLBACK.DESTROY_PROGRAMMER_SOUND`|
|sound_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Valid when kind=`FMOD_STUDIO_EVENT_CALLBACK.CREATE_PROGRAMMER_SOUND` or `FMOD_STUDIO_EVENT_CALLBACK.DESTROY_PROGRAMMER_SOUND`|
|position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Valid when kind=`FMOD_STUDIO_EVENT_CALLBACK.TIMELINE_MARKER` or `FMOD_STUDIO_EVENT_CALLBACK.TIMELINE_BEAT` or `FMOD_STUDIO_EVENT_CALLBACK.NESTED_TIMELINE_BEAT`|
|bar|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Valid when kind=`FMOD_STUDIO_EVENT.CALLBACK_TIMELINE_BEAT` or `FMOD_STUDIO_EVENT_CALLBACK.NESTED_TIMELINE_BEAT`|
|beat|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Valid when kind=`FMOD_STUDIO_EVENT.CALLBACK_TIMELINE_BEAT` or `FMOD_STUDIO_EVENT_CALLBACK.NESTED_TIMELINE_BEAT`|
|tempo|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Valid when kind=`FMOD_STUDIO_EVENT.CALLBACK_TIMELINE_BEAT` or `FMOD_STUDIO_EVENT_CALLBACK.NESTED_TIMELINE_BEAT`|
|time_signature_lower|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Valid when kind=`FMOD_STUDIO_EVENT.CALLBACK_TIMELINE_BEAT` or `FMOD_STUDIO_EVENT_CALLBACK.NESTED_TIMELINE_BEAT`|
|time_signature_upper|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Valid when kind=`FMOD_STUDIO_EVENT.CALLBACK_TIMELINE_BEAT` or `FMOD_STUDIO_EVENT_CALLBACK.NESTED_TIMELINE_BEAT`|
|event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Valid when kind=`FMOD_STUDIO_EVENT_CALLBACK.NESTED_TIMELINE_BEAT`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_set_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::setUserData](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_setuserdata)

<br />

This allows a real value to be attached to this object. See [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data) for an example of how to get and set user data.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_set_user_data(event_instance_ref, data)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The real value to attach.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getUserData](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getuserdata)

<br />

This function retrieves the real value attached to this object in [fmod_studio_event_instance_set_user_data](event_instance#fmod_studio_event_instance_set_user_data).

Returns `NaN` if no attached user data is found.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_user_data(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_get_description

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::getDescription](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_getdescription)

<br />

This function retrieves a handle to the EventDescription for the given EventInstance.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_get_description(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_release

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::release](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_release)

<br />

This function marks the event instance to be released. Event instances marked for release are destroyed by the asynchronous update when they are in the stopped state (`FMOD_STUDIO_PLAYBACK_STATE.STOPPED`).

Generally it is a best practice to release event instances immediately after calling [fmod_studio_event_instance_start](event_instance#fmod_studio_event_instance_start), unless you want to play the event instance multiple times or explicitly stop it and start it again later. It is possible to interact with the instance after calling release(), however if the sound has stopped `FMOD_RESULT.ERR_INVALID_HANDLE` will be returned in the next [fmod_last_result](misc#fmod_last_result) call.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_release(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_instance_is_valid

> **:link: External:** False

> **FMOD Function:** [Studio::EventInstance::isValid](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html#studio_eventinstance_isvalid)

<br />

This function checks whether the EventInstance reference is valid (`true`) or not (`false`).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_instance_is_valid(event_instance_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventInstance.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>