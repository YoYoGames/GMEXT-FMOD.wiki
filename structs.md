<a id="top"></a>

# **Structs**

This module contains the structs used by the FMOD extension.

When a function of the FMOD extension returns multiple values, it returns them as a [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) or as an [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of structs.
This happens in two situations:

* The original FMOD function returns multiple values through [Out](https://www.fmod.com/docs/2.03/api/glossary.html#documentation-conventions) parameters. The extension groups these values into a [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) of which you can access variables by name. For example: [fmod_system_get_record_driver_info](system#fmod_system_get_record_driver_info) returns a [FmodSystemRecordDriverInfo](structs#fmodsystemrecorddriverinfo).
* The original FMOD function returns multiple values in an FMOD "struct". The extension also groups these values into a [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm), which has the same variables as the corresponding FMOD "struct". For example: [fmod_studio_system_get_sound_info](studio_system#fmod_studio_system_get_sound_info) returns a [FmodStudioSoundInfo](structs#fmodstudiosoundinfo), which maps to FMOD's [FMOD_STUDIO_SOUND_INFO](https://www.fmod.com/docs/2.03/api/studio-api-system.html#fmod_studio_sound_info) struct.

The returned [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)s are not actually created using the constructor function of their type. They do, however, have identical variable names.

> [!NOTE]
>
>  The FMOD extension is able to return these more complex data types (i.e. other than [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) and [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)) by packing the values received from FMOD into a [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm) and unpacking them on the other side.

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [FmodVector](structs#fmodvector)
* [FmodCPUUsage](structs#fmodcpuusage)
* [FmodCPUTimeUsage](structs#fmodcputimeusage)
* [FmodLoopPoints](structs#fmodlooppoints)
* [FmodMinMaxDistance](structs#fmodminmaxdistance)
* [FmodReverbProperties](structs#fmodreverbproperties)
* [Fmod3DConeSettings](structs#fmod3dconesettings)
* [Fmod3DAttributes](structs#fmod3dattributes)
* [FmodMemoryStats](structs#fmodmemorystats)
* [FmodSystemCreateSoundExInfo](structs#fmodsystemcreatesoundexinfo)
* [FmodSystemAdvancedSettings](structs#fmodsystemadvancedsettings)
* [FmodSystemDriverInfo](structs#fmodsystemdriverinfo)
* [FmodSystemSoftwareFormat](structs#fmodsystemsoftwareformat)
* [FmodSystemDSPBufferSize](structs#fmodsystemdspbuffersize)
* [FmodSystemStreamBufferSize](structs#fmodsystemstreambuffersize)
* [FmodSystemSpeakerPosition](structs#fmodsystemspeakerposition)
* [FmodSystem3DSettings](structs#fmodsystem3dsettings)
* [FmodSystemChannelsPlaying](structs#fmodsystemchannelsplaying)
* [FmodSystemFileUsage](structs#fmodsystemfileusage)
* [FmodSystemRecordNumDrivers](structs#fmodsystemrecordnumdrivers)
* [FmodSystemRecordDriverInfo](structs#fmodsystemrecorddriverinfo)
* [FmodSystemGeometryOcclusion](structs#fmodsystemgeometryocclusion)
* [FmodControl3DAttributes](structs#fmodcontrol3dattributes)
* [FmodControl3DDistanceFilter](structs#fmodcontrol3ddistancefilter)
* [FmodControl3DMinMaxDistance](structs#fmodcontrol3dminmaxdistance)
* [FmodControl3DOcclusion](structs#fmodcontrol3docclusion)
* [FmodControlMixMatrix](structs#fmodcontrolmixmatrix)
* [FmodControlDSPClock](structs#fmodcontroldspclock)
* [FmodControlDelay](structs#fmodcontroldelay)
* [FmodControlFadePoints](structs#fmodcontrolfadepoints)
* [FmodDSPConnectionData](structs#fmoddspconnectiondata)
* [FmodDSPChannelFormat](structs#fmoddspchannelformat)
* [FmodDSPMeteringInfo](structs#fmoddspmeteringinfo)
* [FmodDSPInOutMeteringInfo](structs#fmoddspinoutmeteringinfo)
* [FmodDSPMeteringEnableInfo](structs#fmoddspmeteringenableinfo)
* [FmodDSPWetDryMixInfo](structs#fmoddspwetdrymixinfo)
* [FmodDSPInfo](structs#fmoddspinfo)
* [FmodDSPConnectionMixMatrix](structs#fmoddspconnectionmixmatrix)
* [FmodDspParameterDesc](structs#fmoddspparameterdesc)
* [FmodDspParameterDescValue](structs#fmoddspparameterdescvalue)
* [FmodGeometryPolygonAttributes](structs#fmodgeometrypolygonattributes)
* [FmodGeometryRotation](structs#fmodgeometryrotation)
* [FmodReverb3DAttributes](structs#fmodreverb3dattributes)
* [FmodSoundFormat](structs#fmodsoundformat)
* [FmodSoundNumTags](structs#fmodsoundnumtags)
* [FmodSoundTag](structs#fmodsoundtag)
* [FmodSoundDefaults](structs#fmodsounddefaults)
* [FmodSoundOpenState](structs#fmodsoundopenstate)
* [FmodSoundLockChunck](structs#fmodsoundlockchunck)
* [FmodSoundLock](structs#fmodsoundlock)
* [FmodSyncPoint](structs#fmodsyncpoint)
* [FmodStudioMemoryUsage](structs#fmodstudiomemoryusage)
* [FmodStudioParameter](structs#fmodstudioparameter)
* [FmodStudioParameterId](structs#fmodstudioparameterid)
* [FmodCommandReplayCurrentCommand](structs#fmodcommandreplaycurrentcommand)
* [FmodCommandReplayCommandInfo](structs#fmodcommandreplaycommandinfo)
* [FmodStudioEventInstanceVolume](structs#fmodstudioeventinstancevolume)
* [FmodStudioListenerAttributes](structs#fmodstudiolistenerattributes)
* [FmodStudioBufferInfo](structs#fmodstudiobufferinfo)
* [FmodStudioBufferUsage](structs#fmodstudiobufferusage)
* [FmodStudioCPUUsage](structs#fmodstudiocpuusage)
* [FmodStudioSoundInfo](structs#fmodstudiosoundinfo)
* [FmodStudioStringInfo](structs#fmodstudiostringinfo)
* [FmodStudioParameterDescription](structs#fmodstudioparameterdescription)
* [FmodStudioUserProperty](structs#fmodstudiouserproperty)
* [FmodStudioAdvancedSettings](structs#fmodstudioadvancedsettings)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodVector

> **:link: External:** False

> **FMOD Struct:** [FMOD_VECTOR](https://www.fmod.com/docs/2.03/api/core-api-common.html#fmod_vector)

This struct describes a vector in 3D space.

> [!IMPORTANT]
>
>  Vectors must be provided in the correct [handedness](https://www.fmod.com/docs/2.03/api/glossary.html#handedness).

This struct is referenced by the following functions:

* [fmod_channel_control_set_3d_attributes](channel_control#fmod_channel_control_set_3d_attributes)
* [fmod_channel_control_set_3d_cone_orientation](channel_control#fmod_channel_control_set_3d_cone_orientation)
* [fmod_channel_control_get_3d_cone_orientation](channel_control#fmod_channel_control_get_3d_cone_orientation)
* [fmod_channel_control_set_3d_custom_rolloff](channel_control#fmod_channel_control_set_3d_custom_rolloff)
* [fmod_channel_control_get_3d_custom_rolloff](channel_control#fmod_channel_control_get_3d_custom_rolloff)
* [fmod_geometry_set_polygon_vertex](geometry#fmod_geometry_set_polygon_vertex)
* [fmod_geometry_get_polygon_vertex](geometry#fmod_geometry_get_polygon_vertex)
* [fmod_geometry_set_position](geometry#fmod_geometry_set_position)
* [fmod_geometry_get_position](geometry#fmod_geometry_get_position)
* [fmod_geometry_set_rotation](geometry#fmod_geometry_set_rotation)
* [fmod_geometry_set_scale](geometry#fmod_geometry_set_scale)
* [fmod_geometry_get_scale](geometry#fmod_geometry_get_scale)
* [fmod_geometry_add_polygon](geometry#fmod_geometry_add_polygon)
* [fmod_reverb_3d_set_3d_attributes](reverb_3d#fmod_reverb_3d_set_3d_attributes)
* [fmod_sound_set_3d_custom_rolloff](sound#fmod_sound_set_3d_custom_rolloff)
* [fmod_sound_get_3d_custom_rolloff](sound#fmod_sound_get_3d_custom_rolloff)
* [fmod_studio_system_set_listener_attributes](studio_system#fmod_studio_system_set_listener_attributes)
* [fmod_system_set_3d_listener_attributes](system#fmod_system_set_3d_listener_attributes)

This struct is referenced by the following structs:

* [Fmod3DAttributes](structs#fmod3dattributes)
* [FmodSystemGeometryOcclusion](structs#fmodsystemgeometryocclusion)
* [FmodControl3DAttributes](structs#fmodcontrol3dattributes)
* [FmodGeometryRotation](structs#fmodgeometryrotation)
* [FmodReverb3DAttributes](structs#fmodreverb3dattributes)
* [FmodStudioListenerAttributes](structs#fmodstudiolistenerattributes)

<br>

|Member|Type|Description|
|----|----|----|
|x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The x coordinate of the 3D vector.|
|y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The y coordinate of the 3D vector.|
|z|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The z coordinate of the 3D vector.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodCPUUsage

> **:link: External:** False

> **FMOD Struct:** [FMOD_CPU_USAGE](https://www.fmod.com/docs/2.03/api/core-api-common.html#fmod_cpu_usage)

This struct stores performance information for FMOD's Core API functionality.

This struct is referenced by the following functions:

* [fmod_studio_bus_get_cpu_usage](bus#fmod_studio_bus_get_cpu_usage)
* [fmod_studio_event_instance_get_cpu_usage](event_instance#fmod_studio_event_instance_get_cpu_usage)
* [fmod_system_get_cpu_usage](system#fmod_system_get_cpu_usage)

This struct is referenced by the following structs:

* [FmodStudioCPUUsage](structs#fmodstudiocpuusage)

<br>

|Member|Type|Description|
|----|----|----|
|dsp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The DSP mixing engine CPU usage. A percentage of `FMOD_THREAD_TYPE.MIXER`, or main thread if `FMOD_INIT.MIX_FROM_UPDATE` flag is used with [fmod_system_init](system#fmod_system_init).|
|stream|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The streaming engine CPU usage. A percentage of `FMOD_THREAD_TYPE.STREAM`, or main thread if `FMOD_INIT.STREAM_FROM_UPDATE` flag is used with [fmod_system_init](system#fmod_system_init).|
|geometry|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The geometry engine CPU usage. A percentage of `FMOD_THREAD_TYPE.GEOMETRY`.|
|update|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The [fmod_system_update](system#fmod_system_update) CPU usage. A percentage of the main thread.|
|convolution1|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The convolution reverb processing thread #1 CPU usage. A percentage of `FMOD_THREAD_TYPE.CONVOLUTION1`.|
|convolution2|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The convolution reverb processing thread #2 CPU usage. A percentage of `FMOD_THREAD_TYPE.CONVOLUTION2`.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodCPUTimeUsage

> **:link: External:** False

This struct stores information about CPU time spent.

This struct is referenced by the following functions:

* [fmod_dsp_get_cpu_usage](DSP#fmod_dsp_get_cpu_usage)

<br>

|Member|Type|Description|
|----|----|----|
|inclusive|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The CPU time spent processing just this unit during the last mixer update. Expressed in microseconds.|
|exclusive|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The CPU time spent processing this unit and all of its input during the last mixer update. Expressed in microseconds.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodLoopPoints

> **:link: External:** False

This struct stores a loop start and end point.

This struct is referenced by the following functions:

* [fmod_channel_get_loop_points](channel#fmod_channel_get_loop_points)
* [fmod_sound_get_loop_points](sound#fmod_sound_get_loop_points)

<br>

|Member|Type|Description|
|----|----|----|
|loop_start|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The loop start point. A value in the range [0, [fmod_sound_get_length](sound#fmod_sound_get_length) - 1].|
|loop_end|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The loop end point. A value in the range [0, [fmod_sound_get_length](sound#fmod_sound_get_length) - 1].|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodMinMaxDistance

> **:link: External:** False

This struct stores a minimum and maximum volume distance.

This struct is referenced by the following functions:

* [fmod_sound_get_3d_min_max_distance](sound#fmod_sound_get_3d_min_max_distance)
* [fmod_studio_event_description_get_min_max_distance](event_description#fmod_studio_event_description_get_min_max_distance)
* [fmod_studio_event_instance_get_min_max_distance](event_instance#fmod_studio_event_instance_get_min_max_distance)

<br>

|Member|Type|Description|
|----|----|----|
|min_distance|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The minimum volume distance for the sound.|
|max_distance|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum volume distance for the sound.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodReverbProperties

> **:link: External:** False

> **FMOD Struct:** [FMOD_REVERB_PROPERTIES](https://www.fmod.com/docs/2.03/api/core-api-system.html#fmod_reverb_properties)

This struct defines a reverb environment.

> [!NOTE]
>
>  Several presets for these properties are defined as [macros](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Constants.htm#macros) in GameMaker, which you can find under [FMOD_REVERB_PRESETS](constants#fmod_reverb_presets).

> [!NOTE]
>
>  the default reverb properties are the same as the `FMOD_PRESET_GENERIC` preset.

This struct is referenced by the following functions:

* [fmod_reverb_3d_get_properties](reverb_3d#fmod_reverb_3d_get_properties)
* [fmod_system_set_reverb_properties](system#fmod_system_set_reverb_properties)
* [fmod_system_get_reverb_properties](system#fmod_system_get_reverb_properties)

<br>

|Member|Type|Description|
|----|----|----|
|decay_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The reverberation decay time, in milliseconds. A value in the range [0, 20000].|
|early_delay|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The initial reflection delay time, in milliseconds. A value in the range [0, 300].|
|late_delay|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The late reverberation delay time relative to initial reflection, in milliseconds. A value in the range [0, 100].|
|hf_reference|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The reference high frequency, in Hertz. A value in the range [20, 20000].|
|hf_decay_ratio|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The high-frequency to mid-frequency decay time ratio, in percent. A value in the range [10, 100].Value that controls the modal density in the late reverberation decay.|
|diffusion|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A (percent) value that controls the echo density in the late reverberation decay. A value in the range [10, 100].|
|density|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A (percent) value that controls the modal density in the late reverberation decay. A value in the range [0, 100].|
|low_shelf_frequency|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The reference low frequency, in Hertz. A value in the range [20, 1000].|
|low_shelf_gain|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The relative room effect level at low frequencies, in decibels (dB). A value in the range [-36, 12].|
|high_cut|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The relative room effect level at high frequencies, in Hertz. A value in the range [0, 20000].|
|early_late_mix|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The early reflections level relative to room effect, as a percentage. A value in the range [0, 100].|
|wet_level|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The room effect level at mid frequencies, in decibels (dB). A value in the range [-80, 20].|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Fmod3DConeSettings

> **:link: External:** False

This struct stores the angles and attenuation levels of a 3D cone shape, for simulated occlusion which is based on direction.

This struct is referenced by the following functions:

* [fmod_channel_control_get_3d_cone_settings](channel_control#fmod_channel_control_get_3d_cone_settings)
* [fmod_sound_get_3d_cone_settings](sound#fmod_sound_get_3d_cone_settings)

<br>

|Member|Type|Description|
|----|----|----|
|inside_cone_angle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The inside cone angle, in degrees. This is the angle spread within which the sound is unattenuated. Default is 360.|
|outside_cone_angle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The outside cone angle, in degrees. This is the angle spread outside of which the sound is attenuated to its `outsidevolume`. Default is 360.|
|outside_volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The cone outside volume. A value in the range [0, 1]. Default is 1.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Fmod3DAttributes

> **:link: External:** False

> **FMOD Struct:** [FMOD_3D_ATTRIBUTES](https://www.fmod.com/docs/2.03/api/core-api-common.html#fmod_3d_attributes)

This structure describes a position, velocity and orientation.

> [!IMPORTANT]
>
>  Vectors must be provided in the correct [handedness](https://www.fmod.com/docs/2.03/api/glossary.html#handedness).

This struct is referenced by the following functions:

* [fmod_studio_event_instance_set_3d_attributes](event_instance#fmod_studio_event_instance_set_3d_attributes)
* [fmod_studio_event_instance_get_3d_attributes](event_instance#fmod_studio_event_instance_get_3d_attributes)
* [fmod_studio_system_set_listener_attributes](studio_system#fmod_studio_system_set_listener_attributes)
* [fmod_system_get_3d_listener_attributes](system#fmod_system_get_3d_listener_attributes)

This struct is referenced by the following structs:

* [FmodStudioListenerAttributes](structs#fmodstudiolistenerattributes)

<br>

|Member|Type|Description|
|----|----|----|
|position|[FmodVector](structs#fmodvector)|The position in 3D space used for panning and attenuation.|
|velocity|[FmodVector](structs#fmodvector)|The velocity in 3D space used for doppler.|
|forward|[FmodVector](structs#fmodvector)|The "forward" vector as the first vector that defines orientation in 3D space. Must be of unit length (1.0) and perpendicular to `up`.|
|up|[FmodVector](structs#fmodvector)|The "up" vector as the second vector that defines orientation in 3D space. Must be of unit length (1.0) and perpendicular to `forward`.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodMemoryStats

> **:link: External:** False

This struct stores on the memory usage of FMOD.

This struct is referenced by the following functions:

* [fmod_memory_get_stats](misc#fmod_memory_get_stats)

<br>

|Member|Type|Description|
|----|----|----|
|current_alloced|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The currently allocated memory at the time of the call.|
|max_alloced|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum allocated memory since [fmod_system_init](system#fmod_system_init).|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemCreateSoundExInfo

> **:link: External:** False

> **FMOD Struct:** [FMOD_CREATESOUNDEXINFO](https://www.fmod.com/docs/2.03/api/core-api-system.html#fmod_createsoundexinfo)

This struct holds additional options for creating a Sound.

This struct is referenced by the following functions:

* [fmod_system_create_sound](system#fmod_system_create_sound)
* [fmod_system_create_stream](system#fmod_system_create_stream)

This struct is referenced by the following structs:

* [FmodStudioSoundInfo](structs#fmodstudiosoundinfo)

<br>

|Member|Type|Description|
|----|----|----|
|length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes to read starting at `file_offset`, or the length of the Sound to create for `FMOD_MODE.OPENUSER`, or the length of `name_or_buff` for `FMOD_MODE.OPENMEMORY` / `FMOD_MODE.OPENMEMORY_POINT`.|
|file_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The file offset (in bytes) to start reading from.|
|num_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of channels in sound data for `FMOD_MODE.OPENUSER` / `FMOD_MODE.OPENRAW`. A value in the range [0, [FMOD_MAX_CHANNEL_WIDTH](constants#fmod_max_channel_width)].|
|default_frequency|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The default frequency (in Hertz) of sound data for `FMOD_MODE.OPENUSER` / `FMOD_MODE.OPENRAW`.|
|format|[FMOD_SOUND_FORMAT](constants#fmod_sound_format)|The format of sound data for `FMOD_MODE.OPENUSER` / `FMOD_MODE.OPENRAW`.|
|decode_buffer_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size (in samples) of the decoded buffer for `FMOD_MODE.CREATESTREAM`, or the block size used for `FMOD_MODE.OPENUSER`.|
|initial_subsound|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The initial subsound to seek to for `FMOD_MODE.CREATESTREAM`.|
|num_subsounds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of subsounds available for `FMOD_MODE.OPENUSER`, or the maximum subsounds to load from file.|
|inclusion_list_num|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The list of subsound indices to load from file.|
|dls_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file path to a `FMOD_SOUND_TYPE.DLS` sample set to use when loading a `FMOD_SOUND_TYPE.MIDI` file, see the description for defaults.|
|encryption_key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Key for encrypted `FMOD_SOUND_TYPE.FSB` file, cannot be used in conjunction with `FMOD_MODE.OPENMEMORY_POINT`.|
|max_polyphony|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum voice count for `FMOD_SOUND_TYPE.MIDI` / `FMOD_SOUND_TYPE.IT`. Default is 64.|
|suggested_sound_type|[FMOD_SOUND_TYPE](constants#fmod_sound_type)|Attempt to load using the specified type first instead of loading in codec priority order.|
|file_buffer_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The buffer size for reading the file, use -1 to disable buffering.|
|channel_order|[FMOD_CHANNELORDER](constants#fmod_channelorder)|Custom ordering of speakers for this sound data.|
|initial_seek_position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The initial position to seek to for `FMOD_MODE.CREATESTREAM`.|
|initial_seek_pos_type|[FMOD_TIMEUNIT](constants#fmod_timeunit)|The time units for `initial_seek_position`.|
|ignore_set_filesystem|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Ignore [System::setFileSystem](https://www.fmod.com/docs/2.03/api/core-api-system.html#system_setfilesystem) and `FMOD_CREATESOUNDEXINFO` file callbacks. Not implemented.|
|audio_queue_policy|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The hardware / software decoding policy for `FMOD_SOUND_TYPE.AUDIOQUEUE`, see `FMOD_AUDIOQUEUE_CODECPOLICY`.|
|min_midi_granularity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The mixer granularity for `FMOD_SOUND_TYPE.MIDI` sounds, smaller numbers give a more accurate reproduction at the cost of higher CPU usage.|
|non_block_thread_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The thread index to execute `FMOD_MODE.NONBLOCKING` loads on for parallel Sound loading.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemAdvancedSettings

> **:link: External:** False

> **FMOD Struct:** [FMOD_ADVANCEDSETTINGS](https://www.fmod.com/docs/2.03/api/core-api-system.html#fmod_advancedsettings)

This struct stores advanced configuration settings.

This is a structure to allow configuration of lesser used system level settings. These tweaks generally allow the user to set resource limits and customize settings to better fit their application.

Specifying one of the codec maximums will help determine the maximum CPU usage of playing `FMOD_MODE.CREATECOMPRESSEDSAMPLE` Sounds of that type as well as the memory requirements. Memory will be allocated for 'up front' (during [fmod_system_init](system#fmod_system_init)) if these values are specified as non zero. If any are zero, it allocates memory for the codec whenever a file of the type in question is loaded. So if `max_mpeg_codecs` is 0 for example, it will allocate memory for the MPEG codecs the first time an MP3 is loaded or an MP3 based .FSB file is loaded.

Setting `dsp_buffer_pool_size` will pre-allocate memory for the FMOD DSP network. See [DSP architecture guide](https://www.fmod.com/docs/2.03/api/white-papers-dsp-architecture.html). By default 8 buffers are created up front. A large network might require more if the aim is to avoid real-time allocations from the FMOD mixer thread.

This struct is referenced by the following functions:

* [fmod_system_set_advanced_settings](system#fmod_system_set_advanced_settings)
* [fmod_system_get_advanced_settings](system#fmod_system_get_advanced_settings)

<br>

|Member|Type|Description|
|----|----|----|
|max_mpeg_codecs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of MPEG Sounds created as `FMOD_MODE.CREATECOMPRESSEDSAMPLE`. A value in the range [0, 256].|
|max_adpcm_codecs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of IMA-ADPCM Sounds created as `FMOD_MODE.CREATECOMPRESSEDSAMPLE`. A value in the range [0, 256].|
|max_xma_codecs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of XMA Sounds created as `FMOD_MODE.CREATECOMPRESSEDSAMPLE`. A value in the range [0, 256].|
|max_vorbis_codecs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of Vorbis Sounds created as `FMOD_MODE.CREATECOMPRESSEDSAMPLE`. A value in the range [0, 256].|
|max_at9_codecs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of AT9 Sounds created as `FMOD_MODE.CREATECOMPRESSEDSAMPLE`. A value in the range [0, 256].|
|max_fadpcm_codecs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of FADPCM Sounds created as `FMOD_MODE.CREATECOMPRESSEDSAMPLE`. A value in the range [0, 256].|
|max_pcm_codecs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Deprecated.|
|asio_num_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of elements in the `ASIOSpeakerList` on input, the number of elements in `ASIOChannelList` on output. A value in the range [0, [FMOD_MAX_CHANNEL_WIDTH](constants#fmod_max_channel_width)].|
|vol0_virtual_vol|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|For use with `FMOD_INIT.VOL0_BECOMES_VIRTUAL`, Channels with audibility below this will become virtual. See the [Virtual Voices](https://www.fmod.com/docs/2.03/api/white-papers-virtual-voices.html) guide for more information.|
|default_decode_buffer_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|For use with Streams, the default size of the double buffer. A value in the range [0, 30000].|
|profile_port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|For use with `FMOD_INIT.PROFILE_ENABLE`, specify the port to listen on for connections by FMOD Studio or FMOD Profiler.|
|geometry_max_fade_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|For use with [Geometry](https://www.fmod.com/docs/2.03/api/core-api-geometry.html), the maximum time it takes for a [Channel](https://www.fmod.com/docs/2.03/api/core-api-channel.html) to fade to the new volume level when its occlusion changes.|
|distance_filter_center_freq|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|For use with `FMOD_INIT.CHANNEL_DISTANCEFILTER`, the default center frequency for the distance filtering effect. A value in the range [10, 22050].|
|reverb_3d_instance|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|For use with [Reverb3D](https://www.fmod.com/docs/2.03/api/core-api-reverb3d.html), selects which global reverb instance to use. A value in the range [0, [FMOD_REVERB_MAXINSTANCES](constants#fmod_reverb_maxinstances)].|
|dsp_buffer_pool_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of intermediate mixing buffers in the 'DSP buffer pool'. Each buffer in bytes will be `buffer_length` (See [fmod_system_get_dsp_buffer_size](system#fmod_system_get_dsp_buffer_size)) * sizeof(float) * output mode speaker count (See [FMOD_SPEAKERMODE](https://www.fmod.com/docs/2.03/api/core-api-common.html#fmod_speakermode)). i.e. 7.1 @ 1024 DSP block size = 1024 * 4 * 8 = 32kB.|
|resampler_method|[FMOD_DSP_RESAMPLER](constants#fmod_dsp_resampler)|The resampling method used by [Channels](https://www.fmod.com/docs/2.03/api/core-api-channel.html).|
|random_seed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The seed value to initialize the internal random number generator.|
|max_convolution_threads|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of CPU threads to use for `FMOD_DSP_TYPE.CONVOLUTIONREVERB` effect. 1 = effect is entirely processed inside the `FMOD_THREAD_TYPE.MIXER` thread. 2 and 3 offloads different parts of the convolution processing into different threads (`FMOD_THREAD_TYPE.CONVOLUTION1` and `FMOD_THREAD_TYPE.CONVOLUTION2` to increase throughput. A value in the range [0, 3].|
|max_opus_codecs|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of Opus Sounds created as `FMOD_MODE.CREATECOMPRESSEDSAMPLE`. A value in the range [0, 256].|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemDriverInfo

> **:link: External:** False

This struct holds identification information about a sound device specified by its index, and specific to a given output mode.

This struct is referenced by the following functions:

* [fmod_system_get_driver_info](system#fmod_system_get_driver_info)

<br>

|Member|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the sound driver device. A value in the range [0, [fmod_system_get_num_drivers](system#fmod_system_get_num_drivers)].|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the device.|
|guid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The GUID that uniquely identifies the device.|
|system_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The sample rate this device operates at.|
|speaker_mode|[FMOD_SPEAKERMODE](constants#fmod_speakermode)|The speaker setup this device is currently using.|
|speaker_mode_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of channels in the current speaker setup.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemSoftwareFormat

> **:link: External:** False

This struct stores the output format for the software mixer.

This struct is referenced by the following functions:

* [fmod_system_get_software_format](system#fmod_system_get_software_format)

<br>

|Member|Type|Description|
|----|----|----|
|sample_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The sample rate of the mixer.|
|speaker_mode|[FMOD_SPEAKERMODE](constants#fmod_speakermode)|The speaker setup of the mixer.|
|num_raw_speakers|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of speakers for `FMOD_SPEAKERMODE.RAW` mode.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemDSPBufferSize

> **:link: External:** False

This struct stores the buffer size settings for the FMOD software mixing engine.

This struct is referenced by the following functions:

* [fmod_system_get_dsp_buffer_size](system#fmod_system_get_dsp_buffer_size)

<br>

|Member|Type|Description|
|----|----|----|
|buff_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The mixer engine block size, in samples. The default value is 1024.|
|num_buffers|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of buffers used by the mixer engine. The default value is 4.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemStreamBufferSize

> **:link: External:** False

This struct stores the default file buffer size for newly opened streams.

This struct is referenced by the following functions:

* [fmod_system_get_stream_buffer_size](system#fmod_system_get_stream_buffer_size)

<br>

|Member|Type|Description|
|----|----|----|
|file_buffer_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The buffer size.|
|file_buffer_size_type|[FMOD_TIMEUNIT](constants#fmod_timeunit)|The type of units for `file_buffer_size`. The default is `FMOD_TIMEUNIT.RAWBYTES`.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemSpeakerPosition

> **:link: External:** False

This struct stores the position of a speaker and its active state.

This struct is referenced by the following functions:

* [fmod_system_get_speaker_position](system#fmod_system_get_speaker_position)

<br>

|Member|Type|Description|
|----|----|----|
|x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The speaker's 2D X position relative to the listener. -1 = left, 0 = middle, +1 = right.|
|y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The speaker's 2D Y position relative to the listener. -1 = back, 0 = middle, +1 = front.|
|active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The active state of the speaker. `true` = included in 3D calculations, `false` = ignored.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystem3DSettings

> **:link: External:** False

This struct stores the global doppler scale, distance factor and roll-off scale for all 3D sounds.

This struct is referenced by the following functions:

* [fmod_system_get_3d_settings](system#fmod_system_get_3d_settings)

<br>

|Member|Type|Description|
|----|----|----|
|doppler_scale|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This is a scaling factor for doppler shift.|
|distance_factor|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This is a factor for converting game distance units to FMOD distance units.|
|rolloff_scale|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This is a scaling factor for distance attenuation. When a sound uses a roll-off mode other than `FMOD_MODE.AS_3D_CUSTOMROLLOFF` and the distance is greater than the sound's minimum distance, the distance is scaled by the roll-off scale.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemChannelsPlaying

> **:link: External:** False

This struct holds information on the number of playing [Channels](https://www.fmod.com/docs/2.03/api/core-api-channel.html).

For differences between real and virtual voices see the [Virtual Voices](https://www.fmod.com/docs/2.03/api/white-papers-virtual-voices.html) guide for more information.

This struct is referenced by the following functions:

* [fmod_system_get_channels_playing](system#fmod_system_get_channels_playing)

<br>

|Member|Type|Description|
|----|----|----|
|channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of playing Channels (both real and virtual).|
|real_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of playing real (non-virtual) Channels.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemFileUsage

> **:link: External:** False

This struct holds information about file reads.

This struct is referenced by the following functions:

* [fmod_system_get_file_usage](system#fmod_system_get_file_usage)

<br>

|Member|Type|Description|
|----|----|----|
|sample_bytes_read|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Total bytes read from file for loading sample data.|
|stream_bytes_read|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Total bytes read from file for streaming sounds.|
|other_bytes_read|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Total bytes read for non-audio data such as FMOD Studio banks.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemRecordNumDrivers

> **:link: External:** False

This struct holds the number of recording devices available in a certain output mode.

This struct is referenced by the following functions:

* [fmod_system_get_record_num_drivers](system#fmod_system_get_record_num_drivers)

<br>

|Member|Type|Description|
|----|----|----|
|num_drivers|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of recording drivers available for this output mode.|
|num_connected|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of recording drivers currently plugged in.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemRecordDriverInfo

> **:link: External:** False

This struct holds identification information about an audio device, specific to an output mode.

This struct is referenced by the following functions:

* [fmod_system_get_record_driver_info](system#fmod_system_get_record_driver_info)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the device.|
|guid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A GUID that uniquely identifies the device.|
|system_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The sample rate the device operates at.|
|speaker_mode|[FMOD_SPEAKERMODE](constants#fmod_speakermode)|The speaker configuration the device is currently using.|
|speaker_mode_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of channels in the current speaker setup.|
|state|[FMOD_DRIVER_STATE](constants#fmod_driver_state)|Flags that provide additional information about the driver.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSystemGeometryOcclusion

> **:link: External:** False

This struct stores geometry occlusion values between a listener and a sound source.

This struct is referenced by the following functions:

* [fmod_system_get_geometry_occlusion](system#fmod_system_get_geometry_occlusion)

<br>

|Member|Type|Description|
|----|----|----|
|direct|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The direct occlusion value. 0 = not occluded at all / full volume, 1 = fully occluded / silent.|
|reverb|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The reverb occlusion value. 0 = not occluded at all / wet, 1 = fully occluded / dry.|
|listener|[FmodVector](structs#fmodvector)|The listener position.|
|source|[FmodVector](structs#fmodvector)|The source position.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodControl3DAttributes

> **:link: External:** False

This struct stores the 3D position and velocity used to apply panning, attenuation and doppler.

This struct is referenced by the following functions:

* [fmod_channel_control_get_3d_attributes](channel_control#fmod_channel_control_get_3d_attributes)

<br>

|Member|Type|Description|
|----|----|----|
|pos|[FmodVector](structs#fmodvector)|The position in 3D space used for panning and attenuation. Expressed in [Distance units](https://www.fmod.com/docs/2.03/api/glossary.html#distance-units).|
|vel|[FmodVector](structs#fmodvector)|The velocity in 3D space used for doppler. Expressed in [Distance units](https://www.fmod.com/docs/2.03/api/glossary.html#distance-units) per second.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodControl3DDistanceFilter

> **:link: External:** False

This struct holds override values for the 3D distance filter.

This struct is referenced by the following functions:

* [fmod_channel_control_get_3d_distance_filter](channel_control#fmod_channel_control_get_3d_distance_filter)

<br>

|Member|Type|Description|
|----|----|----|
|custom|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to override automatic distance filtering and use `custom_level` instead.|
|custom_level|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The attenuation factor where 1 represents no attenuation and 0 represents complete attenuation.|
|center_freq|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The center frequency of the band-pass filter used to simulate distance attenuation. A value in the range [10, 22050]. 0 for default of `FmodSystemAdvancedSettings.distance_filter_center_freq`.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodControl3DMinMaxDistance

> **:link: External:** False

This struct holds the minimum and maximum distances used to calculate the 3D roll-off attenuation.

This struct is referenced by the following functions:

* [fmod_channel_control_get_3d_min_max_distance](channel_control#fmod_channel_control_get_3d_min_max_distance)

<br>

|Member|Type|Description|
|----|----|----|
|min_dist|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The distance from the source where attenuation begins, expressed in [Distance units](https://www.fmod.com/docs/2.03/api/glossary.html#distance-units). A value in the range [0, `infinity`]. Default is 1.|
|max_dist|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The distance from the source where attenuation ends, expressed in [Distance units](https://www.fmod.com/docs/2.03/api/glossary.html#distance-units). A value in the range [`min_dist`, `infinity`]. Default is 1.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodControl3DOcclusion

> **:link: External:** False

This struct stores 3D attenuation factors for the direct and reverb paths.

This struct is referenced by the following functions:

* [fmod_channel_control_get_3d_occlusion](channel_control#fmod_channel_control_get_3d_occlusion)

<br>

|Member|Type|Description|
|----|----|----|
|direct|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The occlusion factor for the direct path where 0 represents no occlusion and 1 represents full occlusion. Default is 0.|
|reverb|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The occlusion factor for the reverb path where 0 represents no occlusion and 1 represents full occlusion. Default is 0.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodControlMixMatrix

> **:link: External:** False

This struct stores a 2 dimensional pan matrix that maps the signal from input channels (columns) to output speakers (rows).

> [!NOTE]
>
>  Matrix element values can be below 0 to invert a signal and above 1 to amplify the signal. Note that increasing the signal level too far may cause audible distortion.

This struct is referenced by the following functions:

* [fmod_channel_control_get_mix_matrix](channel_control#fmod_channel_control_get_mix_matrix)

<br>

|Member|Type|Description|
|----|----|----|
|matrix|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A two-dimensional array of volume levels in row-major order. Each row represents an output speaker, each column represents an input channel.|
|out_channels|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of valid output channels (rows) in `matrix`. A value in the range [0, [FMOD_MAX_CHANNEL_WIDTH](constants#fmod_max_channel_width)].|
|in_channels|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of valid input channels (columns) in `matrix`. A value in the range [0, [FMOD_MAX_CHANNEL_WIDTH](constants#fmod_max_channel_width)].|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodControlDSPClock

> **:link: External:** False

This struct holds the [DSP](https://www.fmod.com/docs/2.03/api/core-api-dsp.html) clock values at a point in time.

This struct is referenced by the following functions:

* [fmod_channel_control_get_dsp_clock](channel_control#fmod_channel_control_get_dsp_clock)

<br>

|Member|Type|Description|
|----|----|----|
|dsp_clock|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The DSP clock value for the tail DSP (`FMOD_CHANNELCONTROL_DSP_INDEX.TAIL`) node. Expressed in samples.|
|parent_clock|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|DSP clock value for the tail DSP (`FMOD_CHANNELCONTROL_DSP_INDEX.TAIL`) node of the parent ChannelGroup. Expressed in samples.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodControlDelay

> **:link: External:** False

This struct holds a sample accurate start (and/or stop) time relative to the parent ChannelGroup DSP clock.

This struct is referenced by the following functions:

* [fmod_channel_control_get_delay](channel_control#fmod_channel_control_get_delay)

<br>

|Member|Type|Description|
|----|----|----|
|dsp_clock_start|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|[DSP](https://www.fmod.com/docs/2.03/api/core-api-dsp.html) clock of the parent [ChannelGroup](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html) to audibly start playing sound at, expressed in samples.|
|dsp_clock_end|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|DSP clock of the parent ChannelGroup to audibly stop playing sound at, expressed in samples.|
|stop_channels|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|True: When `dspclock_end` is reached, behaves like [fmod_channel_control_stop](channel_control#fmod_channel_control_stop) has been called.<br>False: When `dspclock_end` is reached, behaves like [fmod_channel_control_set_paused](channel_control#fmod_channel_control_set_paused) has been called, a subsequent `dspclock_start` allows it to resume.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodControlFadePoints

> **:link: External:** False

This struct holds information about stored fade points.

This struct is referenced by the following functions:

* [fmod_channel_control_get_fade_points](channel_control#fmod_channel_control_get_fade_points)

<br>

|Member|Type|Description|
|----|----|----|
|num_points|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of fade points.|
|point_dsp_clock|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|An array of [DSP](https://www.fmod.com/docs/2.03/api/core-api-dsp.html) clock values that represent the fade point times. Expressed in samples.|
|point_volume|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|An array of volume levels that represent the fade point values.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDSPConnectionData

> **:link: External:** False

This struct holds the DSP unit at a specified index in a DSP's input list and the DSPConnection to it.

This struct is referenced by the following functions:

* [fmod_dsp_get_input](DSP#fmod_dsp_get_input)
* [fmod_dsp_get_output](DSP#fmod_dsp_get_output)

<br>

|Member|Type|Description|
|----|----|----|
|dsp_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The DSP unit at a specific index in a DSP's input list.|
|dsp_connection_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The [DSPConnection](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html) through which the two are connected.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDSPChannelFormat

> **:link: External:** False

This struct holds the PCM input format a DSP will receive when processing.

This struct is referenced by the following functions:

* [fmod_dsp_get_channel_format](DSP#fmod_dsp_get_channel_format)
* [fmod_dsp_get_output_channel_format](DSP#fmod_dsp_get_output_channel_format)

<br>

|Member|Type|Description|
|----|----|----|
|channel_mask|[FMOD_CHANNELMASK](constants#fmod_channelmask)|Deprecated.|
|num_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of channels to be processed.|
|speaker_mode|[FMOD_SPEAKERMODE](constants#fmod_speakermode)|The speaker mode to describe the channel mapping.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDSPMeteringInfo

> **:link: External:** False

> **FMOD Struct:** [FMOD_DSP_METERING_INFO](https://www.fmod.com/docs/2.03/api/plugin-api-dsp.html#fmod_dsp_metering_info)

This struct stores DSP metering information.

This struct is referenced by the following structs:

* [FmodDSPInOutMeteringInfo](structs#fmoddspinoutmeteringinfo)

<br>

|Member|Type|Description|
|----|----|----|
|num_samples|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of samples considered for this metering info.|
|peak_level|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The peak level per channel.|
|rms_level|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The RMS level per channel.|
|num_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of channels.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDSPInOutMeteringInfo

> **:link: External:** False

This struct stores input and output signal metering information.

This struct is referenced by the following functions:

* [fmod_dsp_get_metering_info](DSP#fmod_dsp_get_metering_info)

<br>

|Member|Type|Description|
|----|----|----|
|in|[FmodDSPMeteringInfo](structs#fmoddspmeteringinfo)|Input metering information before the DSP has processed.|
|out|[FmodDSPMeteringInfo](structs#fmoddspmeteringinfo)|Output metering information after the DSP has processed.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDSPMeteringEnableInfo

> **:link: External:** False

This struct holds information on whether input/output signal metering is enabled for a given [DSP](https://www.fmod.com/docs/2.03/api/core-api-dsp.html).

This struct is referenced by the following functions:

* [fmod_dsp_get_metering_enabled](DSP#fmod_dsp_get_metering_enabled)

<br>

|Member|Type|Description|
|----|----|----|
|enabled_in|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether metering is enabled for the input signal.|
|enabled_out|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether metering is enabled for the output signal.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDSPWetDryMixInfo

> **:link: External:** False

This struct stores the scale of the wet and dry signal components.

This struct is referenced by the following functions:

* [fmod_dsp_get_wet_dry_mix](DSP#fmod_dsp_get_wet_dry_mix)

<br>

|Member|Type|Description|
|----|----|----|
|pre_wet|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The level of the 'Dry' (pre-processed signal) mix that is processed by the DSP. 0 = silent, 1 = full. A negative level inverts the signal. Values larger than 1 amplify the signal. Default is 1.|
|post_wet|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The level of the 'Wet' (post-processed signal) mix that is output. 0 = silent, 1 = full. A negative level inverts the signal. Values larger than 1 amplify the signal. Default is 1.|
|dry|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The level of the 'Dry' (pre-processed signal) mix that is output. 0 = silent, 1 = full. A negative level inverts the signal. Values larger than 1 amplify the signal. Default is 1.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDSPInfo

> **:link: External:** False

This struct stores information about a DSP unit.

This struct is referenced by the following functions:

* [fmod_dsp_get_info](DSP#fmod_dsp_get_info)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of this unit will be written (null-terminated) to the provided 32 byte buffer.|
|version|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The version number of this unit, usually formated as hex AAAABBBB where the AAAA is the major version number and the BBBB is the minor version number.|
|channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of channels this unit processes where 0 represents "any".|
|config_width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The configuration dialog box width where 0 represents "no dialog box".|
|config_height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The configuration dialog box height where 0 represents "no dialog box".|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDSPConnectionMixMatrix

> **:link: External:** False

This struct stores a 2 dimensional pan matrix that maps the signal from input channels (columns) to output speakers (rows).

A matrix element is referenced from the incoming matrix data as `outchannel * inchannel_hop + inchannel`.

This struct is referenced by the following functions:

* [fmod_dsp_connection_get_mix_matrix](dsp_connection#fmod_dsp_connection_get_mix_matrix)

<br>

|Member|Type|Description|
|----|----|----|
|matrix|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A two-dimensional array of volume levels in row-major order. Each row represents an output speaker, each column represents an input channel.|
|out_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of valid output channels (rows) in `matrix`.|
|in_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of valid input channels (columns) in `matrix`|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDspParameterDesc

> **:link: External:** False

> **FMOD Struct:** [FMOD_DSP_PARAMETER_DESC](https://www.fmod.com/docs/2.03/api/plugin-api-dsp.html#fmod_dsp_parameter_desc)

This struct is a base structure for DSP parameter descriptions.

This struct is referenced by the following functions:

* [fmod_dsp_get_parameter_info](DSP#fmod_dsp_get_parameter_info)

<br>

|Member|Type|Description|
|----|----|----|
|type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter type ([FMOD_DSP_PARAMETER_TYPE](https://www.fmod.com/docs/2.03/api/plugin-api-dsp.html#fmod_dsp_parameter_type)).|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The parameter name.|
|label|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unit type label.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description of the parameter.|
|int_value|[FmodDspParameterDescValue](structs#fmoddspparameterdescvalue)|The integer value in case of an integer.|
|float_value|[FmodDspParameterDescValue](structs#fmoddspparameterdescvalue)|The floating-point value in case of a float.|
|bool_value|[FmodDspParameterDescValue](structs#fmoddspparameterdescvalue)|The boolean value in case of a boolean.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodDspParameterDescValue

> **:link: External:** False

> **FMOD Struct:** [FMOD_DSP_PARAMETER_DESC_*](https://www.fmod.com/docs/2.03/api/plugin-api-dsp.html#fmod_dsp_parameter_desc_bool)

This struct stores a parameter description.

This struct is referenced by the following structs:

* [FmodDspParameterDesc](structs#fmoddspparameterdesc)

<br>

|Member|Type|Description|
|----|----|----|
|default_val|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The default value.|
|minimum|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The minimum value.|
|maximum|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum value.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodGeometryPolygonAttributes

> **:link: External:** False

This struct stores the attributes for a polygon.

This struct is referenced by the following functions:

* [fmod_geometry_get_polygon_attributes](geometry#fmod_geometry_get_polygon_attributes)

<br>

|Member|Type|Description|
|----|----|----|
|direct_occlusion|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The occlusion factor for the direct path where 0 represents no occlusion and 1 represents full occlusion.|
|reverb_occlusion|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The occlusion factor for the reverb path where 0 represents no occlusion and 1 represents full occlusion.|
|double_sided|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the polygon is double-sided. True: Polygon is double-sided.<br>False: Polygon is single-sided, and the winding of the polygon (which determines the polygon's normal) determines which side of the polygon will cause occlusion.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodGeometryRotation

> **:link: External:** False

This struct stores the 3D orientation of and FMOD object, as a forward and up vector.

This struct is referenced by the following functions:

* [fmod_geometry_get_rotation](geometry#fmod_geometry_get_rotation)

<br>

|Member|Type|Description|
|----|----|----|
|forward|[FmodVector](structs#fmodvector)|The "forward" vector as the first vector that defines orientation in 3D space. This vector must be of unit length and perpendicular to the up vector.|
|up|[FmodVector](structs#fmodvector)|The "up" vector as the second vector that defines orientation in 3D space.This vector must be of unit length and perpendicular to the forward vector.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodReverb3DAttributes

> **:link: External:** False

This struct stores the 3D attributes of a reverb sphere.

See the [3D Reverb](https://www.fmod.com/docs/2.03/api/white-papers-3d-reverb.html) guide for more information.

This struct is referenced by the following functions:

* [fmod_reverb_3d_get_3d_attributes](reverb_3d#fmod_reverb_3d_get_3d_attributes)

<br>

|Member|Type|Description|
|----|----|----|
|position|[FmodVector](structs#fmodvector)|The position in 3D space representing the center of the reverb.|
|min_distance|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The distance from the centerpoint within which the reverb will have full effect.|
|max_distance|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The distance from the centerpoint beyond which the reverb will have no effect.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSoundFormat

> **:link: External:** False

This struct stores format information about a [Sound](https://www.fmod.com/docs/2.03/api/core-api-sound.html).

This struct is referenced by the following functions:

* [fmod_sound_get_format](sound#fmod_sound_get_format)

<br>

|Member|Type|Description|
|----|----|----|
|type|[FMOD_SOUND_TYPE](constants#fmod_sound_type)|The type of sound.|
|format|[FMOD_SOUND_FORMAT](constants#fmod_sound_format)|The format of the sound.|
|channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of channels.|
|bits|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bits per sample, corresponding to `format`.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSoundNumTags

> **:link: External:** False

This struct stores the number of metadata tags of a particular [Sound](https://www.fmod.com/docs/2.03/api/core-api-sound.html).

> [!NOTE]
>
>  'Tags' are metadata stored within a sound file. These can be things like a song's name, composer, etc.

This struct is referenced by the following functions:

* [fmod_sound_get_num_tags](sound#fmod_sound_get_num_tags)

<br>

|Member|Type|Description|
|----|----|----|
|num_tags|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of tags.|
|num_tags_updated|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of tags updated since this function was last called.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSoundTag

> **:link: External:** False

> **FMOD Struct:** [FMOD_TAG](https://www.fmod.com/docs/2.03/api/core-api-sound.html#fmod_tag)

This struct holds tag data / metadata description.

This struct is referenced by the following functions:

* [fmod_sound_get_tag](sound#fmod_sound_get_tag)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The tag name.|
|type|[FMOD_TAGTYPE](constants#fmod_tagtype)|The tag type.|
|update|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|True if this tag has been updated since last being accessed with [fmod_sound_get_tag](sound#fmod_sound_get_tag).|
|data_len|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the binary tag data, in bytes. For example, an [ID3v1](https://en.wikipedia.org/wiki/ID3) tag always consists of 128 bytes. Other tag types store more data and can have a variable size.|
|data_type|[FMOD_TAGDATATYPE](constants#fmod_tagdatatype)|Tge tag data type.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSoundDefaults

> **:link: External:** False

This struct stores a sound's default playback attributes.

This struct is referenced by the following functions:

* [fmod_sound_get_defaults](sound#fmod_sound_get_defaults)

<br>

|Member|Type|Description|
|----|----|----|
|frequency|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The default playback frequency, in Hertz. Default is 48000.|
|priority|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The default priority where 0 is the highest priority. A value in the range [0, 256]. Default is 128.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSoundOpenState

> **:link: External:** False

This struct holds the state a sound is in after being opened with the non blocking flag, or the current state of the streaming buffer.

This struct is referenced by the following functions:

* [fmod_sound_get_open_state](sound#fmod_sound_get_open_state)

<br>

|Member|Type|Description|
|----|----|----|
|open_state|[FMOD_OPENSTATE](constants#fmod_openstate)|The open state of a sound.|
|percent_buffered|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The filled percentage of a stream's file buffer.|
|starving|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The starving state. `true` if a stream has decoded more than the stream file buffer has ready.|
|disk_busy|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the disk is currently being accessed for this sound.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSoundLockChunck

> **:link: External:** False

This struct holds information about a data chunck in an FMOD sound.

This struct is referenced by the following structs:

* [FmodSoundLock](structs#fmodsoundlock)

<br>

|Member|Type|Description|
|----|----|----|
|length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The length of the data chunk, in bytes.|
|patch_address|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The address of the data chunk in FMOD's memory (required in the later call to [fmod_sound_unlock](sound#fmod_sound_unlock)).|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSoundLock

> **:link: External:** False

This struct holds information about a sound lock.

This struct is referenced by the following functions:

* [fmod_sound_lock](sound#fmod_sound_lock)

<br>

|Member|Type|Description|
|----|----|----|
|buffer1|[FmodSoundLockChunck](structs#fmodsoundlockchunck)|The first chunk of the sound's data in FMOD memory that's been locked.|
|buffer2|[FmodSoundLockChunck](structs#fmodsoundlockchunck)|The second chunk of the sound's data in FMOD memory that's been locked. Can be zero-length.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodSyncPoint

> **:link: External:** False

> **FMOD Struct:** [FMOD_SYNCPOINT](https://www.fmod.com/docs/2.03/api/core-api-common.html#fmod_syncpoint)

This struct stores information about a sync point.

This struct is referenced by the following functions:

* [fmod_sound_get_sync_point](sound#fmod_sound_get_sync_point)
* [fmod_sound_delete_sync_point](sound#fmod_sound_delete_sync_point)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the sync point.|
|offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the sync point (expressed in the units as passed to [fmod_sound_get_sync_point](sound#fmod_sound_get_sync_point))|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioMemoryUsage

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_MEMORY_USAGE](https://www.fmod.com/docs/2.03/api/studio-api-common.html#fmod_studio_memory_usage)

This struct stores FMOD Studio memory usage statistics.

> [!NOTE]
>
>  Memory usage `exclusive` and `inclusive` values do not include sample data loaded in memory because sample data is a shared resource. Streaming sample data is not a shared resource and is included in the `exclusive` and `inclusive` values.

This struct is referenced by the following functions:

* [fmod_studio_bus_get_memory_usage](bus#fmod_studio_bus_get_memory_usage)
* [fmod_studio_event_instance_get_memory_usage](event_instance#fmod_studio_event_instance_get_memory_usage)
* [fmod_studio_system_get_memory_usage](studio_system#fmod_studio_system_get_memory_usage)

<br>

|Member|Type|Description|
|----|----|----|
|inclusive|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of memory belonging exclusively to the bus or event plus the inclusive memory sizes of all buses and event instances which route into it.|
|exclusive|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of memory belonging to the bus or event instance.|
|sample_data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of shared sample memory referenced by the bus or event instance, inclusive of all sample memory referenced by all buses and event instances which route into it.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioParameter

> **:link: External:** False

This struct stores an FMOD Studio parameter value.

> [!NOTE]
>
>  [Automatic parameters](https://www.fmod.com/docs/2.03/api/glossary.html#automatic-parameter) always return value as 0 since they can never have their value set from the public API.

> [!NOTE]
>
>  `final_value` is the final value of the parameter after applying adjustments due to automation, modulation, seek speed, and parameter velocity to `value`. This is calculated asynchronously when the Studio system updates.

This struct is referenced by the following functions:

* [fmod_studio_event_instance_get_parameter_by_name](event_instance#fmod_studio_event_instance_get_parameter_by_name)
* [fmod_studio_event_instance_get_parameter_by_id](event_instance#fmod_studio_event_instance_get_parameter_by_id)
* [fmod_studio_system_get_parameter_by_id](studio_system#fmod_studio_system_get_parameter_by_id)
* [fmod_studio_system_get_parameter_by_name](studio_system#fmod_studio_system_get_parameter_by_name)

<br>

|Member|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The parameter value as set from the public API.|
|final_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The final combined parameter value.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioParameterId

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_PARAMETER_ID](https://www.fmod.com/docs/2.03/api/studio-api-common.html#fmod_studio_parameter_id)

This struct holds an event parameter identifier.

This struct is referenced by the following functions:

* [fmod_studio_event_description_get_parameter_description_by_id](event_description#fmod_studio_event_description_get_parameter_description_by_id)
* [fmod_studio_event_description_get_parameter_label_by_id](event_description#fmod_studio_event_description_get_parameter_label_by_id)
* [fmod_studio_event_instance_set_parameter_by_id](event_instance#fmod_studio_event_instance_set_parameter_by_id)
* [fmod_studio_event_instance_set_parameter_by_id_with_label](event_instance#fmod_studio_event_instance_set_parameter_by_id_with_label)
* [fmod_studio_event_instance_get_parameter_by_id](event_instance#fmod_studio_event_instance_get_parameter_by_id)
* [fmod_studio_system_get_parameter_by_id](studio_system#fmod_studio_system_get_parameter_by_id)
* [fmod_studio_system_set_parameter_by_id](studio_system#fmod_studio_system_set_parameter_by_id)
* [fmod_studio_system_set_parameter_by_id_with_label](studio_system#fmod_studio_system_set_parameter_by_id_with_label)
* [fmod_studio_system_get_parameter_description_by_id](studio_system#fmod_studio_system_get_parameter_description_by_id)
* [fmod_studio_system_get_parameter_label_by_id](studio_system#fmod_studio_system_get_parameter_label_by_id)

This struct is referenced by the following structs:

* [FmodStudioParameterDescription](structs#fmodstudioparameterdescription)

<br>

|Member|Type|Description|
|----|----|----|
|data1|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The first half of the ID.|
|data2|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The second half of the ID.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodCommandReplayCurrentCommand

> **:link: External:** False

This struct stores the progress through a command replay.

This struct is referenced by the following functions:

* [fmod_studio_command_replay_get_current_command](command_replay#fmod_studio_command_replay_get_current_command)

<br>

|Member|Type|Description|
|----|----|----|
|command_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current command index.|
|command_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current playback time.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodCommandReplayCommandInfo

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_COMMAND_INFO](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#fmod_studio_command_info)

This struct describes a command replay command.

> [!NOTE]
>
>  The handle values in the `instance_handle` and `output_handle` are from the recorded session and are not valid handles during playback.

This struct is referenced by the following functions:

* [fmod_studio_command_replay_get_command_info](command_replay#fmod_studio_command_replay_get_command_info)

<br>

|Member|Type|Description|
|----|----|----|
|command_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The fully qualified C++ name of the API function for this command.|
|parent_command_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the command that created the instance this command operates on, or -1 if the command does not operate on any instance.|
|frame_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The playback time at which this command will be executed.|
|instance_type|[FMOD_STUDIO_INSTANCETYPE](constants#fmod_studio_instancetype)|The type of object that this command uses as an instance.|
|output_type|[FMOD_STUDIO_INSTANCETYPE](constants#fmod_studio_instancetype)|The type of object that this command outputs.|
|instance_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The original handle value of the instance.|
|output_handle|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The original handle value of the command output.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioEventInstanceVolume

> **:link: External:** False

This struct stores a volume level.

> [!NOTE]
>
>  The final combined value returned in `final_volume` combines the volume set using the public API with the result of any automation or modulation. The final combined volume is calculated asynchronously when the Studio system updates.

This struct is referenced by the following functions:

* [fmod_studio_event_instance_get_volume](event_instance#fmod_studio_event_instance_get_volume)

<br>

|Member|Type|Description|
|----|----|----|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The volume as set from the public API.|
|final_volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The final combined volume.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioListenerAttributes

> **:link: External:** False

This struct stores listener 3D attributes.

This struct is referenced by the following functions:

* [fmod_studio_system_get_listener_attributes](studio_system#fmod_studio_system_get_listener_attributes)

<br>

|Member|Type|Description|
|----|----|----|
|attributes|[Fmod3DAttributes](structs#fmod3dattributes)|The 3D attributes.|
|attenuation|[FmodVector](structs#fmodvector)|The position used for calculating attenuation.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioBufferInfo

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_BUFFER_INFO](https://www.fmod.com/docs/2.03/api/studio-api-system.html#fmod_studio_buffer_info)

This struct stores information for a single buffer in FMOD Studio.

This struct is referenced by the following structs:

* [FmodStudioBufferUsage](structs#fmodstudiobufferusage)

<br>

|Member|Type|Description|
|----|----|----|
|current_usage|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current buffer usage in bytes.|
|peak_usage|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The peak buffer usage in bytes.|
|capacity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The buffer capacity in bytes.|
|stall_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The cumulative number of stalls due to buffer overflow.|
|stall_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The cumulative amount of time stalled due to buffer overflow, in seconds.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioBufferUsage

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_BUFFER_USAGE](https://www.fmod.com/docs/2.03/api/studio-api-system.html#fmod_studio_buffer_usage)

This struct stores information for FMOD Studio buffer usage.

This struct is referenced by the following functions:

* [fmod_studio_system_get_buffer_usage](studio_system#fmod_studio_system_get_buffer_usage)

<br>

|Member|Type|Description|
|----|----|----|
|command_queue|[FmodStudioBufferInfo](structs#fmodstudiobufferinfo)|Information for the Studio Async Command buffer.|
|handle|[FmodStudioBufferInfo](structs#fmodstudiobufferinfo)|Information for the Studio handle table.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioCPUUsage

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_CPU_USAGE](https://www.fmod.com/docs/2.03/api/studio-api-system.html#fmod_studio_cpu_usage)

This struct stores performance information for Studio API functionality.

This struct is referenced by the following functions:

* [fmod_studio_system_get_cpu_usage](studio_system#fmod_studio_system_get_cpu_usage)

<br>

|Member|Type|Description|
|----|----|----|
|core|[FmodCPUUsage](structs#fmodcpuusage)|The CPU usage of FMOD Core.|
|studio|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The CPU usage of FMOD Studio. A struct that contains a single variable `update`. This is the [fmod_studio_system_update](studio_system#fmod_studio_system_update) CPU usage. Percentage of main thread, or main thread if `FMOD_STUDIO_INIT.SYNCHRONOUS_UPDATE` flag is used with [fmod_studio_system_init](studio_system#fmod_studio_system_init).|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioSoundInfo

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_SOUND_INFO](https://www.fmod.com/docs/2.03/api/studio-api-system.html#fmod_studio_sound_info)

This struct describes a sound in the audio table.

This struct is referenced by the following functions:

* [fmod_studio_system_get_sound_info](studio_system#fmod_studio_system_get_sound_info)

<br>

|Member|Type|Description|
|----|----|----|
|ext_info|[FmodSystemCreateSoundExInfo](structs#fmodsystemcreatesoundexinfo)|Extra information required for loading the sound.|
|name_or_data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filename or memory buffer that contains the sound.|
|mode|[FMOD_MODE](constants#fmod_mode)|The mode flags required for loading the sound. Default is `FMOD_MODE.DEFAULT`.|
|sub_sound_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The subsound index for loading the sound.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioStringInfo

> **:link: External:** False

This struct stores a string table entry.

This struct is referenced by the following functions:

* [fmod_studio_bank_get_string_info](bank#fmod_studio_bank_get_string_info)

<br>

|Member|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The [Path](https://www.fmod.com/docs/2.03/api/glossary.html#studio-guids-and-paths) to an object.|
|guid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The [GUID](https://www.fmod.com/docs/2.03/api/glossary.html#studio-guids-and-paths) of an object.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioParameterDescription

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_PARAMETER_DESCRIPTION](https://www.fmod.com/docs/2.03/api/studio-api-common.html#fmod_studio_parameter_description)

This struct describes an event parameter.

This struct is referenced by the following functions:

* [fmod_studio_event_description_get_parameter_description_by_name](event_description#fmod_studio_event_description_get_parameter_description_by_name)
* [fmod_studio_event_description_get_parameter_description_by_id](event_description#fmod_studio_event_description_get_parameter_description_by_id)
* [fmod_studio_event_description_get_parameter_description_by_index](event_description#fmod_studio_event_description_get_parameter_description_by_index)
* [fmod_studio_system_get_parameter_description_by_name](studio_system#fmod_studio_system_get_parameter_description_by_name)
* [fmod_studio_system_get_parameter_description_by_id](studio_system#fmod_studio_system_get_parameter_description_by_id)
* [fmod_studio_system_get_parameter_description_list](studio_system#fmod_studio_system_get_parameter_description_list)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The parameter name.|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|The parameter ID.|
|minimum|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The minimum parameter value.|
|maximum|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum parameter value.|
|default_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The default parameter value.|
|type|[FMOD_STUDIO_PARAMETER_TYPE](constants#fmod_studio_parameter_type)|The parameter type.|
|flags|[FMOD_STUDIO_PARAMETER_FLAGS](constants#fmod_studio_parameter_flags)|The parameter behavior flags.|
|guid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The parameter GUID.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioUserProperty

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_USER_PROPERTY](https://www.fmod.com/docs/2.03/api/studio-api-eventdescription.html#fmod_studio_user_property)

This struct describes a user property object.

This struct is referenced by the following functions:

* [fmod_studio_event_description_get_user_property](event_description#fmod_studio_event_description_get_user_property)
* [fmod_studio_event_description_get_user_property_by_index](event_description#fmod_studio_event_description_get_user_property_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The parameter name.|
|type|[FMOD_STUDIO_USER_PROPERTY_TYPE](constants#fmod_studio_user_property_type)|The user property type.|
|string_value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|String value. Only valid when type is `FMOD_STUDIO_USER_PROPERTY_TYPE.STRING`.|
|int_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Integer (real) value. Only valid when type is `FMOD_STUDIO_USER_PROPERTY_TYPE.INTEGER`.|
|bool_value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Boolean value. Only valid when type is `FMOD_STUDIO_USER_PROPERTY_TYPE.BOOLEAN`.|
|float_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Float (real) value. Only valid when type is `FMOD_STUDIO_USER_PROPERTY_TYPE.FLOAT`.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FmodStudioAdvancedSettings

> **:link: External:** False

> **FMOD Struct:** [FMOD_STUDIO_ADVANCEDSETTINGS](https://www.fmod.com/docs/2.03/api/studio-api-system.html#fmod_studio_advancedsettings)

This struct describes a Studio advanced settings object.

This struct is referenced by the following functions:

* [fmod_studio_system_set_advanced_settings](studio_system#fmod_studio_system_set_advanced_settings)
* [fmod_studio_system_get_advanced_settings](studio_system#fmod_studio_system_get_advanced_settings)

<br>

|Member|Type|Description|
|----|----|----|
|command_queue_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Command queue size for studio async processing. Default: 32768|
|handle_initial_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Initial size to allocate for handles. Memory for handles will grow as needed in pages. Default: `8192 * 8`|
|studio_update_period|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Update period of Studio when in async mode, in milliseconds. Will be quantized to the nearest multiple of mixer duration. Default: 20|
|idle_sampledata_pool_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Size in bytes of sample data to retain in memory when no longer used, to avoid repeated disk I/O. Use -1 to disable. Default: 262144|
|streaming_schedule_delay|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Specify the schedule delay for streams, in samples. Lower values can reduce latency when scheduling events containing streams but may cause scheduling issues if too small. Default: 8192|
|encryption_key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Specify the key for loading sounds from encrypted banks. (UTF-8 string). Default: `pointer_null`|

<br>