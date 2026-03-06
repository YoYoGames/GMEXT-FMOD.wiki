<a id="top"></a>

# **Event Description**

> **FMOD Object:** [Studio::EventDescription](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html)

<br />

This module holds functionality related to descriptions of FMOD Studio Events.

Event descriptions belong to banks and can be queried after the relevant bank has been loaded. Event descriptions may be retrieved via path or GUID lookup, or by enumerating all descriptions in a bank.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_studio_event_description_create_instance](event_description#fmod_studio_event_description_create_instance)
* [fmod_studio_event_description_get_instance_count](event_description#fmod_studio_event_description_get_instance_count)
* [fmod_studio_event_description_get_instance_list](event_description#fmod_studio_event_description_get_instance_list)
* [fmod_studio_event_description_release_all_instances](event_description#fmod_studio_event_description_release_all_instances)
* [fmod_studio_event_description_load_sample_data](event_description#fmod_studio_event_description_load_sample_data)
* [fmod_studio_event_description_unload_sample_data](event_description#fmod_studio_event_description_unload_sample_data)
* [fmod_studio_event_description_get_sample_loading_state](event_description#fmod_studio_event_description_get_sample_loading_state)
* [fmod_studio_event_description_is_3d](event_description#fmod_studio_event_description_is_3d)
* [fmod_studio_event_description_is_doppler_enabled](event_description#fmod_studio_event_description_is_doppler_enabled)
* [fmod_studio_event_description_is_oneshot](event_description#fmod_studio_event_description_is_oneshot)
* [fmod_studio_event_description_is_snapshot](event_description#fmod_studio_event_description_is_snapshot)
* [fmod_studio_event_description_is_stream](event_description#fmod_studio_event_description_is_stream)
* [fmod_studio_event_description_has_sustain_point](event_description#fmod_studio_event_description_has_sustain_point)
* [fmod_studio_event_description_get_min_max_distance](event_description#fmod_studio_event_description_get_min_max_distance)
* [fmod_studio_event_description_get_sound_size](event_description#fmod_studio_event_description_get_sound_size)
* [fmod_studio_event_description_get_parameter_description_by_name](event_description#fmod_studio_event_description_get_parameter_description_by_name)
* [fmod_studio_event_description_get_parameter_description_by_id](event_description#fmod_studio_event_description_get_parameter_description_by_id)
* [fmod_studio_event_description_get_parameter_description_by_index](event_description#fmod_studio_event_description_get_parameter_description_by_index)
* [fmod_studio_event_description_get_parameter_description_count](event_description#fmod_studio_event_description_get_parameter_description_count)
* [fmod_studio_event_description_get_parameter_label_by_name](event_description#fmod_studio_event_description_get_parameter_label_by_name)
* [fmod_studio_event_description_get_parameter_label_by_id](event_description#fmod_studio_event_description_get_parameter_label_by_id)
* [fmod_studio_event_description_get_parameter_label_by_index](event_description#fmod_studio_event_description_get_parameter_label_by_index)
* [fmod_studio_event_description_get_user_property](event_description#fmod_studio_event_description_get_user_property)
* [fmod_studio_event_description_get_user_property_by_index](event_description#fmod_studio_event_description_get_user_property_by_index)
* [fmod_studio_event_description_get_user_property_count](event_description#fmod_studio_event_description_get_user_property_count)
* [fmod_studio_event_description_get_id](event_description#fmod_studio_event_description_get_id)
* [fmod_studio_event_description_get_length](event_description#fmod_studio_event_description_get_length)
* [fmod_studio_event_description_get_path](event_description#fmod_studio_event_description_get_path)
* [fmod_studio_event_description_set_callback](event_description#fmod_studio_event_description_set_callback)
* [fmod_studio_event_description_set_user_data](event_description#fmod_studio_event_description_set_user_data)
* [fmod_studio_event_description_get_user_data](event_description#fmod_studio_event_description_get_user_data)
* [fmod_studio_event_description_is_valid](event_description#fmod_studio_event_description_is_valid)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_create_instance

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::createInstance](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_createinstance)

<br />

This function creates a playable instance, returning a handle to the new [EventInstance](https://www.fmod.com/docs/2.03/api/studio-api-eventinstance.html) object.

When an event instance is created, any required non-streaming sample data is loaded asynchronously.

Use [fmod_studio_event_description_get_sample_loading_state](event_description#fmod_studio_event_description_get_sample_loading_state) to check the loading status.

Sample data can be loaded ahead of time with [fmod_studio_event_description_load_sample_data](event_description#fmod_studio_event_description_load_sample_data) or [fmod_studio_bank_load_sample_data](bank#fmod_studio_bank_load_sample_data). See [Sample Data Loading](https://www.fmod.com/docs/2.03/api/studio-guide.html#sample-data-loading) for more information.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_create_instance(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_instance_count

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getInstanceCount](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getinstancecount)

<br />

This function retrieves the number of instances in the EventDescription.

May be used in conjunction with [fmod_studio_event_description_get_instance_list](event_description#fmod_studio_event_description_get_instance_list) to enumerate the instances of this event.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_instance_count(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_instance_list

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getInstanceList](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getinstancelist)

<br />

This function retrieves an array containing the instances in the given EventDescription.

May be used in conjunction with [fmod_studio_event_description_get_instance_count](event_description#fmod_studio_event_description_get_instance_count) to enumerate the instances of this event.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_instance_list(event_descriptor_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_descriptor_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_release_all_instances

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::releaseAllInstances](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_releaseallinstances)

<br />

This function immediately stops and releases all instances of the event.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_release_all_instances(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_load_sample_data

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::loadSampleData](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_loadsampledata)

<br />

This function will load all non-streaming sample data required by the event and any referenced events.

Sample data is loaded asynchronously, [fmod_studio_event_description_get_sample_loading_state](event_description#fmod_studio_event_description_get_sample_loading_state) may be used to poll the loading state.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_load_sample_data(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_unload_sample_data

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::unloadSampleData](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_unloadsampledata)

<br />

This function unloads all non-streaming sample data.

Sample data will not be unloaded until all instances of the event are released.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_unload_sample_data(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_sample_loading_state

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getSampleLoadingState](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getsampleloadingstate)

<br />

This function retrieves the sample data loading state.

If the event is invalid, then the state is set to `FMOD_STUDIO_LOADING_STATE.UNLOADED` and this results in `FMOD_RESULT.ERR_INVALID_HANDLE` (in the next [fmod_last_result](misc#fmod_last_result) call).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_sample_loading_state(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [FMOD_STUDIO_LOADING_STATE](constants#fmod_studio_loading_state)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_is_3d

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::is3D](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_is3d)

<br />

This function retrieves the event's 3D status. For more info, see [Studio::EventDescription::is3D](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_is3d).

This will return `true` if the event is 3D and `false` if not.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_is_3d(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_is_doppler_enabled

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::isDopplerEnabled](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_isdopplerenabled)

<br />

This function retrieves the event's doppler status.

This will return `true` if doppler is enabled, and `false` if not.

Note: If the event was built to a bank using versions of FMOD Studio prior to 2.01.09, then this function will return false regardless of the event's doppler state.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_is_doppler_enabled(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_is_oneshot

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::isOneshot](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_isoneshot)

<br />

This function retrieves the event's oneshot status.

This will return `true` if the event is a oneshot event, and `false` if not.

An event is considered oneshot if it is guaranteed to terminate without intervention in bounded time after being started. Instances of such events can be played in a fire-and-forget fashion by calling [fmod_studio_event_instance_start](event_instance#fmod_studio_event_instance_start) immediately followed by [fmod_studio_event_instance_release](event_instance#fmod_studio_event_instance_release).

Note: If the event contains nested events built to separate banks and those banks have not been loaded then this function may fail to correctly determine the event's oneshot status.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_is_oneshot(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_is_snapshot

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::isSnapshot](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_issnapshot)

<br />

This function retrieves the event's snapshot status.

This will return `true` if the event is a snapshot and `false` if not.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_is_snapshot(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_is_stream

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::isStream](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_isstream)

<br />

This function retrieves the event's stream status, returning `true` if the event contains one or more streamed sounds, otherwise `false`.

Note: If the event contains nested events built to separate banks and those banks have not been loaded then this function may fail to correctly determine the event's stream status.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_is_stream(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_has_sustain_point

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::hasSustainPoint](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_hassustainpoint)

<br />

This function retrieves whether the event has any sustain points (`true` or `false`).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_has_sustain_point(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_min_max_distance

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getMinMaxDistance](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getminmaxdistance)

<br />

This function retrieves the minimum and maximum distances for 3D attenuation, as a struct.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_min_max_distance(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [FmodMinMaxDistance](structs#fmodminmaxdistance)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_sound_size

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getSoundSize](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getsoundsize)

<br />

This function retrieves the sound size for 3D panning.

Retrieves the largest Sound Size value of all Spatializers and 3D Object Spatializers on the event's master track. Returns 0 if there are no Spatializers or 3D Object Spatializers.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_sound_size(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_parameter_description_by_name

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getParameterDescriptionByName](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getparameterdescriptionbyname)

<br />

This function retrieves an event parameter description by name.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_parameter_description_by_name(event_descriptor_ref, name)
> ```

|Argument|Type|Description|
|----|----|----|
|event_descriptor_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name (case-insensitive, UTF-8 string).|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioParameterDescription](structs#fmodstudioparameterdescription)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_parameter_description_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getParameterDescriptionByID](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getparameterdescriptionbyid)

<br />

This function retrieves an event parameter description by ID.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_parameter_description_by_id(event_descriptor_ref, parameter_id)
> ```

|Argument|Type|Description|
|----|----|----|
|event_descriptor_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|The parameter ID struct.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioParameterDescription](structs#fmodstudioparameterdescription)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_parameter_description_by_index

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getParameterDescriptionByIndex](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getparameterdescriptionbyindex)

<br />

This function retrieves an event parameter description by index.

May be used in combination with [fmod_studio_event_description_get_parameter_description_count](event_description#fmod_studio_event_description_get_parameter_description_count) to enumerate event parameters.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_parameter_description_by_index(event_descriptor_ref, parameter_index)
> ```

|Argument|Type|Description|
|----|----|----|
|event_descriptor_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
|parameter_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioParameterDescription](structs#fmodstudioparameterdescription)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_parameter_description_count

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getParameterDescriptionCount](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getparameterdescriptioncount)

<br />

This function retrieves the number of parameters in the event.

May be used in conjunction with [fmod_studio_event_description_get_parameter_description_by_index](event_description#fmod_studio_event_description_get_parameter_description_by_index) to enumerate event parameters.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_parameter_description_count(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_parameter_label_by_name

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getParameterLabelByName](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getparameterlabelbyname)

<br />

This function retrieves an event parameter label by name or path.

`name` can be the short name (such as 'Wind') or the full path (such as 'parameter:/Ambience/Wind'). Path lookups will only succeed if the strings bank has been loaded.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_parameter_label_by_name(event_description_ref, name, label_index)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name (UTF-8 string).|
|label_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Label index to retrieve.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_parameter_label_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getParameterLabelByID](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getparameterlabelbyid)

<br />

This function retrieves an event parameter label by ID.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_parameter_label_by_id(event_descriptor_ref, parameter_id, label_index)
> ```

|Argument|Type|Description|
|----|----|----|
|event_descriptor_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|The parameter ID struct.|
|label_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The label index to retrieve.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_parameter_label_by_index

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getParameterLabelByIndex](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getparameterlabelbyindex)

<br />

This function retrieves an event parameter label by index.

May be used in combination with [fmod_studio_event_description_get_parameter_description_count](event_description#fmod_studio_event_description_get_parameter_description_count) to enumerate event parameters.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_parameter_label_by_index(event_description_ref, index, label_index)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter index.|
|label_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The label index to retrieve.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_user_property

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getUserProperty](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getuserproperty)

<br />

This function retrieves a user property by name.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_user_property(event_description_ref, name)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user property name (UTF-8 string).|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioUserProperty](structs#fmodstudiouserproperty)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_user_property_by_index

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getUserPropertyByIndex](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getuserpropertybyindex)

<br />

This function retrieves a user property by index.

May be used in combination with [fmod_studio_event_description_get_user_property_count](event_description#fmod_studio_event_description_get_user_property_count) to enumerate event user properties.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_user_property_by_index(event_description_ref, index)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user property index.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioUserProperty](structs#fmodstudiouserproperty)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_user_property_count

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getUserPropertyCount](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getuserpropertycount)

<br />

This function retrieves the number of user properties attached to the event.

May be used in combination with [fmod_studio_event_description_get_user_property_by_index](event_description#fmod_studio_event_description_get_user_property_by_index) to enumerate event user properties.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_user_property_count(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_id

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getID](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getid)

<br />

This function retrieves the GUID of the EventDescription.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_id(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_length

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getLength](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getlength)

<br />

This function retrieves the length of the timeline in milliseconds.

A timeline's length is the largest of any logic markers, transition leadouts and the end of any trigger boxes on the timeline.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_length(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_get_path

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getPath](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getpath)

<br />

This function retrieves the path of the EventDescription.

The strings bank must be loaded prior to calling this function, otherwise `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next call to [fmod_last_result](misc#fmod_last_result).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_path(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_set_callback

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::setCallback](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_setcallback)

<br />

This function enables a user callback which will be assigned to all event instances subsequently created from the event. The callback for individual instances can be set with [fmod_studio_event_instance_set_callback](event_instance#fmod_studio_event_instance_set_callback).

This callback is triggered as an Async Social event.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_set_callback(event_description_ref, type)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
|type|[FMOD_STUDIO_EVENT_CALLBACK](constants#fmod_studio_event_callback)|The bitfield specifying which callback types are required.|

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

# fmod_studio_event_description_set_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::setUserData](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_setuserdata)

<br />

This allows a real value to be attached to this object. See [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data) for an example of how to get and set user data.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_set_user_data(event_description_ref, data)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|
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

# fmod_studio_event_description_get_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::getUserData](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_getuserdata)

<br />

This function retrieves the real value attached to the object in [fmod_studio_event_description_set_user_data](event_description#fmod_studio_event_description_set_user_data).

Returns `NaN` when no attached value is found.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_get_user_data(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_event_description_is_valid

> **:link: External:** False

> **FMOD Function:** [Studio::EventDescription::isValid](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#studio_eventdescription_isvalid)

<br />

This function checks that the EventDescription reference is valid.

<br>

**Syntax:**

> ```gml
> fmod_studio_event_description_is_valid(event_description_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to an EventDescription.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>