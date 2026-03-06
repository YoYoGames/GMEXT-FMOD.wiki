<a id="top"></a>

# **FMOD Studio System**

> **FMOD Object:** [Studio::System](https://www.fmod.com/docs/2.03/api/studio-api-system.html)

<br />

This module holds functionality related to the FMOD Studio system object.

Create an FMOD Studio system object with [fmod_studio_system_create](studio_system#fmod_studio_system_create).

> [!NOTE]
>
>  Initializing the FMOD Studio System object will also initialize the core System object.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_studio_system_create](studio_system#fmod_studio_system_create)
* [fmod_studio_system_init](studio_system#fmod_studio_system_init)
* [fmod_studio_system_release](studio_system#fmod_studio_system_release)
* [fmod_studio_system_update](studio_system#fmod_studio_system_update)
* [fmod_studio_system_flush_commands](studio_system#fmod_studio_system_flush_commands)
* [fmod_studio_system_flush_sample_loading](studio_system#fmod_studio_system_flush_sample_loading)
* [fmod_studio_system_load_bank_custom](studio_system#fmod_studio_system_load_bank_custom)
* [fmod_studio_system_load_bank_file](studio_system#fmod_studio_system_load_bank_file)
* [fmod_studio_system_load_bank_memory](studio_system#fmod_studio_system_load_bank_memory)
* [fmod_studio_system_unload_all](studio_system#fmod_studio_system_unload_all)
* [fmod_studio_system_get_bank](studio_system#fmod_studio_system_get_bank)
* [fmod_studio_system_get_bank_by_id](studio_system#fmod_studio_system_get_bank_by_id)
* [fmod_studio_system_get_bank_count](studio_system#fmod_studio_system_get_bank_count)
* [fmod_studio_system_get_bank_list](studio_system#fmod_studio_system_get_bank_list)
* [fmod_studio_system_set_listener_attributes](studio_system#fmod_studio_system_set_listener_attributes)
* [fmod_studio_system_get_listener_attributes](studio_system#fmod_studio_system_get_listener_attributes)
* [fmod_studio_system_set_listener_weight](studio_system#fmod_studio_system_set_listener_weight)
* [fmod_studio_system_get_listener_weight](studio_system#fmod_studio_system_get_listener_weight)
* [fmod_studio_system_set_num_listeners](studio_system#fmod_studio_system_set_num_listeners)
* [fmod_studio_system_get_num_listeners](studio_system#fmod_studio_system_get_num_listeners)
* [fmod_studio_system_get_bus](studio_system#fmod_studio_system_get_bus)
* [fmod_studio_system_get_bus_by_id](studio_system#fmod_studio_system_get_bus_by_id)
* [fmod_studio_system_get_event](studio_system#fmod_studio_system_get_event)
* [fmod_studio_system_get_event_by_id](studio_system#fmod_studio_system_get_event_by_id)
* [fmod_studio_system_get_parameter_by_id](studio_system#fmod_studio_system_get_parameter_by_id)
* [fmod_studio_system_set_parameter_by_id](studio_system#fmod_studio_system_set_parameter_by_id)
* [fmod_studio_system_set_parameter_by_id_with_label](studio_system#fmod_studio_system_set_parameter_by_id_with_label)
* [fmod_studio_system_get_parameter_by_name](studio_system#fmod_studio_system_get_parameter_by_name)
* [fmod_studio_system_set_parameter_by_name](studio_system#fmod_studio_system_set_parameter_by_name)
* [fmod_studio_system_set_parameter_by_name_with_label](studio_system#fmod_studio_system_set_parameter_by_name_with_label)
* [fmod_studio_system_get_parameter_description_by_name](studio_system#fmod_studio_system_get_parameter_description_by_name)
* [fmod_studio_system_get_parameter_description_by_id](studio_system#fmod_studio_system_get_parameter_description_by_id)
* [fmod_studio_system_get_parameter_description_count](studio_system#fmod_studio_system_get_parameter_description_count)
* [fmod_studio_system_get_parameter_description_list](studio_system#fmod_studio_system_get_parameter_description_list)
* [fmod_studio_system_get_parameter_label_by_name](studio_system#fmod_studio_system_get_parameter_label_by_name)
* [fmod_studio_system_get_parameter_label_by_id](studio_system#fmod_studio_system_get_parameter_label_by_id)
* [fmod_studio_system_get_vca](studio_system#fmod_studio_system_get_vca)
* [fmod_studio_system_get_vca_by_id](studio_system#fmod_studio_system_get_vca_by_id)
* [fmod_studio_system_set_advanced_settings](studio_system#fmod_studio_system_set_advanced_settings)
* [fmod_studio_system_get_advanced_settings](studio_system#fmod_studio_system_get_advanced_settings)
* [fmod_studio_system_start_command_capture](studio_system#fmod_studio_system_start_command_capture)
* [fmod_studio_system_stop_command_capture](studio_system#fmod_studio_system_stop_command_capture)
* [fmod_studio_system_load_command_replay](studio_system#fmod_studio_system_load_command_replay)
* [fmod_studio_system_get_buffer_usage](studio_system#fmod_studio_system_get_buffer_usage)
* [fmod_studio_system_reset_buffer_usage](studio_system#fmod_studio_system_reset_buffer_usage)
* [fmod_studio_system_get_cpu_usage](studio_system#fmod_studio_system_get_cpu_usage)
* [fmod_studio_system_get_memory_usage](studio_system#fmod_studio_system_get_memory_usage)
* [fmod_studio_system_set_callback](studio_system#fmod_studio_system_set_callback)
* [fmod_studio_system_set_user_data](studio_system#fmod_studio_system_set_user_data)
* [fmod_studio_system_get_user_data](studio_system#fmod_studio_system_get_user_data)
* [fmod_studio_system_get_sound_info](studio_system#fmod_studio_system_get_sound_info)
* [fmod_studio_system_get_core_system](studio_system#fmod_studio_system_get_core_system)
* [fmod_studio_system_lookup_id](studio_system#fmod_studio_system_lookup_id)
* [fmod_studio_system_lookup_path](studio_system#fmod_studio_system_lookup_path)
* [fmod_studio_system_is_valid](studio_system#fmod_studio_system_is_valid)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_create

> **:link: External:** False

> **FMOD Function:** [Studio::System::create](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_create)

<br />

This is the FMOD Studio System creation function.

Call [fmod_studio_system_release](studio_system#fmod_studio_system_release) to free the Studio System.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_create()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_init

> **:link: External:** False

> **FMOD Function:** [Studio::System::initialize](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_initialize)

<br />

This function initializes the Studio System.

The core system used by the studio system is initialized at the same time as the studio system.

The `flags` parameter is passed to [fmod_system_init](system#fmod_system_init) to initialize the core.

See [Getting Started](https://github.com/YoYoGames/GMEXT-FMOD/wiki/GettingStarted) for examples on initialising and updating FMOD systems.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_init(max_channels, studio_flags, core_flags)
> ```

|Argument|Type|Description|
|----|----|----|
|max_channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of [Channels](https://www.fmod.com/docs/2.03/api/core-api-channel.html), including both virtual and real, to be used in FMOD.|
|studio_flags|[FMOD_STUDIO_INIT](constants#fmod_studio_init)|Studio system initialization flags.|
|core_flags|[FMOD_INIT](constants#fmod_init)|Core system initialization flags.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_release

> **:link: External:** False

> **FMOD Function:** [Studio::System::release](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_release)

<br />

This function shuts down and frees the Studio System object.

This will free the memory used by the Studio System object and everything created under it.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_release()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_update

> **:link: External:** False

> **FMOD Function:** [Studio::System::update](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_update)

<br />

This function updates the FMOD Studio System.

See [Getting Started](https://github.com/YoYoGames/GMEXT-FMOD/wiki/GettingStarted) for examples on initialising and updating FMOD systems.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_update()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_flush_commands

> **:link: External:** False

> **FMOD Function:** [Studio::System::flushCommands](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_flushcommands)

<br />

This function blocks the calling thread until all pending commands have been executed and all non-blocking bank loads have been completed.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_flush_commands()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_flush_sample_loading

> **:link: External:** False

> **FMOD Function:** [Studio::System::flushSampleLoading](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_flushsampleloading)

<br />

This function blocks until all sample loading and unloading has completed.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_flush_sample_loading()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_load_bank_custom

> **:link: External:** False

> **FMOD Function:** [Studio::System::loadBankCustom](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_loadbankcustom)

<br />

This function loads the metadata of a Studio bank and returns a handle to the Bank.

Sample data must be loaded separately; see [Sample Data Loading](https://www.fmod.com/docs/2.03/api/studio-guide.html#sample-data-loading) for details.

If you use `FMOD_STUDIO_LOAD_BANK.NONBLOCKING`, this function will return a Bank handle which will be usable once it has been loaded asynchronously. This is indicated by the [fmod_last_result](misc#fmod_last_result) value after a function call that uses the Bank handle.

If a bank has been split, separating out assets and optionally streams from the metadata bank, all parts must be loaded before any APIs that use the data are called. It is recommended you load each part one after another (order is not important), then proceed with dependent API calls such as [fmod_studio_bank_load_sample_data](bank#fmod_studio_bank_load_sample_data) or [fmod_studio_system_get_event](studio_system#fmod_studio_system_get_event).

<br>

**Syntax:**

> ```gml
> fmod_studio_system_load_bank_custom(flags)
> ```

|Argument|Type|Description|
|----|----|----|
|flags|[FMOD_STUDIO_LOAD_BANK](constants#fmod_studio_load_bank)|Flags to control bank loading.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_load_bank_file

> **:link: External:** False

> **FMOD Function:** [Studio::System::loadBankFile](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_loadbankfile)

<br />

This function loads the metadata of a Studio bank from file, returning a handle to the Bank.

Sample data must be loaded separately; see [Sample Data Loading](https://www.fmod.com/docs/2.03/api/studio-guide.html#sample-data-loading) for details.

If you use `FMOD_STUDIO_LOAD_BANK.NONBLOCKING`, this function will return a Bank handle which will be usable once it has been loaded asynchronously. This is indicated by the [fmod_last_result](misc#fmod_last_result) value after a function call that uses the Bank handle.

If a bank has been split, separating out assets and optionally streams from the metadata bank, all parts must be loaded before any APIs that use the data are called. It is recommended you load each part one after another (order is not important), then proceed with dependent API calls such as [fmod_studio_bank_load_sample_data](bank#fmod_studio_bank_load_sample_data) or [fmod_studio_system_get_event](studio_system#fmod_studio_system_get_event).

<br>

**Syntax:**

> ```gml
> fmod_studio_system_load_bank_file(filename, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the file on the disk.|
|flags|[FMOD_STUDIO_LOAD_BANK](constants#fmod_studio_load_bank)|Flags to control bank loading.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_load_bank_memory

> **:link: External:** False

> **FMOD Function:** [Studio::System::loadBankMemory](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_loadbankmemory)

<br />

This function loads the metadata of a Studio bank from memory, returning a handle to the Bank object.

Sample data must be loaded separately; see [Sample Data Loading](https://www.fmod.com/docs/2.03/api/studio-guide.html#sample-data-loading) for details.

When mode is `FMOD_STUDIO_LOAD_MEMORY_MODE.MEMORY`, FMOD will allocate an internal buffer and copy the data from the passed in buffer before using it. When used in this mode there are no alignment restrictions on buffer and the memory pointed to by buffer may be cleaned up at any time after this function returns.

When mode is `FMOD_STUDIO_LOAD_MEMORY_MODE.MEMORY_POINT`, FMOD will use the passed memory buffer directly. When using this mode the buffer must be aligned to [FMOD_STUDIO_LOAD_MEMORY_ALIGNMENT](constants#fmod_studio_load_memory_alignment) and the memory must persist until the bank has been fully unloaded, which can be some time after calling [fmod_studio_bank_unload](bank#fmod_studio_bank_unload) to unload the bank. You can ensure the memory is not being freed prematurely by only freeing it after receiving the `FMOD_STUDIO_SYSTEM_CALLBACK.BANK_UNLOAD` callback (enabled in [fmod_studio_system_set_callback](studio_system#fmod_studio_system_set_callback)).

If you use `FMOD_STUDIO_LOAD_BANK.NONBLOCKING`, this function will return a Bank handle which will be usable once it has been loaded asynchronously. This is indicated by the [fmod_last_result](misc#fmod_last_result) value after a function call that uses the Bank handle.

If a bank has been split, separating out assets and optionally streams from the metadata bank, all parts must be loaded before any APIs that use the data are called. It is recommended you load each part one after another (order is not important), then proceed with dependent API calls such as [fmod_studio_bank_load_sample_data](bank#fmod_studio_bank_load_sample_data) or [fmod_studio_system_get_event](studio_system#fmod_studio_system_get_event).

<br>

**Syntax:**

> ```gml
> fmod_studio_system_load_bank_memory(buff_data, length, mode, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|buff_data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Memory buffer.|
|length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Length of the memory buffer.|
|mode|[FMOD_STUDIO_LOAD_MEMORY_MODE](constants#fmod_studio_load_memory_mode)|Loading mode to use.|
|flags|[FMOD_STUDIO_LOAD_BANK](constants#fmod_studio_load_bank)|Flags to control bank loading.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_unload_all

> **:link: External:** False

> **FMOD Function:** [Studio::System::unloadAll](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_unloadall)

<br />

This function unloads all currently loaded banks.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_unload_all()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_bank

> **:link: External:** False

> **FMOD Function:** [Studio::System::getBank](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getbank)

<br />

This function retrieves a loaded bank.

`path` may be a path, such as `bank:/Weapons` or an ID string such as `{793cddb6-7fa1-4e06-b805-4c74c0fd625b}`.

Note that path lookups will only succeed if the [strings bank](https://www.fmod.com/docs/2.03/api/glossary.html#studio-strings-bank) has been loaded.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_bank(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The bank [path](https://www.fmod.com/docs/2.03/api/glossary.html#studio-guids-and-paths) or the [ID string](https://www.fmod.com/docs/2.03/api/glossary.html#studio-guids-and-paths) that identifies the bank. (UTF-8 string)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_bank_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::System::getBankByID](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getbankbyid)

<br />

This function retrieves a loaded bank by its GUID.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_bank_by_id(guid_str)
> ```

|Argument|Type|Description|
|----|----|----|
|guid_str|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Bank [GUID](https://www.fmod.com/docs/2.03/api/glossary.html#studio-guids-and-paths).|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_bank_count

> **:link: External:** False

> **FMOD Function:** [Studio::System::getBankCount](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getbankcount)

<br />

This function retrieves the number of loaded banks.

May be used in conjunction with [fmod_studio_system_get_bank_list](studio_system#fmod_studio_system_get_bank_list) to enumerate the loaded banks.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_bank_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_bank_list

> **:link: External:** False

> **FMOD Function:** [Studio::System::getBankList](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getbanklist)

<br />

This function retrieves an array containing the loaded banks.

May be used in conjunction with [fmod_studio_system_get_bank_count](studio_system#fmod_studio_system_get_bank_count) to enumerate the loaded banks.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_bank_list()
> ```

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_listener_attributes

> **:link: External:** False

> **FMOD Function:** [Studio::System::setListenerAttributes](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setlistenerattributes)

<br />

This function sets the 3D attributes of the listener.

If you don't pass a value for `attenuation`, the listener only uses the position in `attributes`.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_listener_attributes(listener_index, attributes, attenuation=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|listener_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of listener to set 3D attributes on. Listeners are indexed from 0, to [FMOD_MAX_LISTENERS](constants#fmod_max_listeners) - 1, in a multi-listener environment.|
|attributes|[Fmod3DAttributes](structs#fmod3dattributes)|3D attributes.|
|attenuation|[FmodVector](structs#fmodvector)|Position used for calculating attenuation.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_listener_attributes

> **:link: External:** False

> **FMOD Function:** [Studio::System::getListenerAttributes](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getlistenerattributes)

<br />

This function retrieves listener 3D attributes, containing a struct for the attributes, and a struct for the attenuation position.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_listener_attributes(listener_index)
> ```

|Argument|Type|Description|
|----|----|----|
|listener_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of listener to set 3D attributes on. Listeners are indexed from 0, to [FMOD_MAX_LISTENERS](constants#fmod_max_listeners) - 1, in a multi-listener environment.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioListenerAttributes](structs#fmodstudiolistenerattributes)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_listener_weight

> **:link: External:** False

> **FMOD Function:** [Studio::System::setListenerWeight](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setlistenerweight)

<br />

This function sets the listener weighting.

Listener weighting is a factor which determines how much the listener influences the mix. It is taken into account for 3D panning, doppler, and the automatic distance event parameter. A listener with a weight of 0 has no effect on the mix.

Listener weighting can be used to fade in and out multiple listeners. For example to do a crossfade, an additional listener can be created with a weighting of 0 that ramps up to 1 while the old listener weight is ramped down to 0. After the crossfade is finished the number of listeners can be reduced to 1 again.

The sum of all the listener weights should add up to at least 1. It is a user error to set all listener weights to 0.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_listener_weight(listener_index, weight)
> ```

|Argument|Type|Description|
|----|----|----|
|listener_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Listener index.|
|weight|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Weighting value, Range: [0, 1], Default: 1|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_listener_weight

> **:link: External:** False

> **FMOD Function:** [Studio::System::getListenerWeight](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getlistenerweight)

<br />

This function retrieves the weighting value of the listener.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_listener_weight(listener_index)
> ```

|Argument|Type|Description|
|----|----|----|
|listener_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Listener index.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_num_listeners

> **:link: External:** False

> **FMOD Function:** [Studio::System::setNumListeners](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setnumlisteners)

<br />

This function sets the number of listeners in the 3D sound scene.

If the number of listeners is set to more than 1 then FMOD uses a 'closest sound to the listener' method to determine what should be heard.

See the [Studio 3D Events](https://www.fmod.com/docs/2.03/api/white-papers-studio-3d-events.html#multiple-listeners) white paper for more information.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_num_listeners(num)
> ```

|Argument|Type|Description|
|----|----|----|
|num|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of listeners, Range: [1, [FMOD_MAX_LISTENERS](constants#fmod_max_listeners)], Default: 1|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_num_listeners

> **:link: External:** False

> **FMOD Function:** [Studio::System::getNumListeners](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getnumlisteners)

<br />

This function retrieves the number of listeners.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_num_listeners()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_bus

> **:link: External:** False

> **FMOD Function:** [Studio::System::getBus](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getbus)

<br />

This function allows you to retrieve a handle for any bus in the global mixer.

`path` may be a path, such as `bus:/SFX/Ambience` or an ID string such as `{793cddb6-7fa1-4e06-b805-4c74c0fd625b}`.

Note that path lookups will only succeed if the [strings bank](https://www.fmod.com/docs/2.03/api/glossary.html#studio-strings-bank) has been loaded.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_bus(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The bank [path](https://www.fmod.com/docs/2.03/api/glossary.html#studio-guids-and-paths) or the [ID string](https://www.fmod.com/docs/2.03/api/glossary.html#studio-guids-and-paths) that identifies the bus. (UTF-8 string)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_bus_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::System::getBusByID](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getbusbyid)

<br />

This function allows you to retrieve a handle for any bus in the global mixer using its GUID.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_bus_by_id(guid)
> ```

|Argument|Type|Description|
|----|----|----|
|guid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Bus GUID.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_event

> **:link: External:** False

> **FMOD Function:** [Studio::System::getEvent](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getevent)

<br />

This function allows you to retrieve a handle to any loaded event description.

`path` may be a path, such as `event:/UI/Cancel` or an ID string such as `{793cddb6-7fa1-4e06-b805-4c74c0fd625b}`.

Note that path lookups will only succeed if the [strings bank](https://www.fmod.com/docs/2.03/api/glossary.html#studio-strings-bank) has been loaded.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_event(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The [path or the ID string](https://www.fmod.com/docs/2.03/api/glossary.html#studio-guids-and-paths) that identifies the event or snapshot. (UTF-8 string)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_event_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::System::getEventByID](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_geteventbyid)

<br />

This function allows you to retrieve a handle to any loaded event description by its GUID.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_event_by_id(guid_str)
> ```

|Argument|Type|Description|
|----|----|----|
|guid_str|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Event or snapshot GUID.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_parameter_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::System::getParameterByID](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getparameterbyid)

<br />

This function retrieves a global parameter value struct by its unique identifier.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_parameter_by_id(parameter_id)
> ```

|Argument|Type|Description|
|----|----|----|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|Parameter identifier.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioParameter](structs#fmodstudioparameter)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_parameter_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::System::setParameterByID](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setparameterbyid)

<br />

This function sets a global parameter value by unique identifier.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_parameter_by_id(parameter_id, value, ignore_seek_speed=false)
> ```

|Argument|Type|Description|
|----|----|----|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|Parameter identifier.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Value for given identifier.|
|ignore_seek_speed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies whether to ignore the parameter's seek speed and set the value immediately.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_parameter_by_id_with_label

> **:link: External:** False

> **FMOD Function:** [Studio::System::setParameterByIDWithLabel](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setparameterbyidwithlabel)

<br />

This function sets a global parameter value by unique identifier, looking up the value label.

If the specified label is not found, `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next [fmod_last_result](misc#fmod_last_result) call. This lookup is case sensitive.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_parameter_by_id_with_label(parameter_id, label, ignore_seek_speed=false)
> ```

|Argument|Type|Description|
|----|----|----|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|Parameter identifier.|
|label|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Labeled value for given identifier.|
|ignore_seek_speed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies whether to ignore the parameter's seek speed and set the value immediately.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_parameter_by_name

> **:link: External:** False

> **FMOD Function:** [Studio::System::getParameterByName](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getparameterbyname)

<br />

This function retrieves a global parameter value struct by name.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_parameter_by_name(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name (case-insensitive). (UTF-8 string)|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioParameter](structs#fmodstudioparameter)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_parameter_by_name

> **:link: External:** False

> **FMOD Function:** [Studio::System::setParameterByName](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setparameterbyname)

<br />

This function sets a global parameter value by name.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_parameter_by_name(name, value, ignore_seek_speed=false)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name (case-insensitive). (UTF-8 string)|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Value for given name.|
|ignore_seek_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies whether to ignore the parameter's seek speed and set the value immediately.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_parameter_by_name_with_label

> **:link: External:** False

> **FMOD Function:** [Studio::System::setParameterByNameWithLabel](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setparameterbynamewithlabel)

<br />

This function sets a global parameter value by name, looking up the value label.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_parameter_by_name_with_label(name, label, ignore_seek_speed=false)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name (case-insensitive). (UTF-8 string)|
|label|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Labeled value for given name.|
|ignore_seek_speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Specifies whether to ignore the parameter's seek speed and set the value immediately.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_parameter_description_by_name

> **:link: External:** False

> **FMOD Function:** [Studio::System::getParameterDescriptionByName](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getparameterdescriptionbyname)

<br />

This function retrieves a global parameter by name or path.

`name` can be the short name (such as 'Wind') or the full path (such as 'parameter:/Ambience/Wind'). Path lookups will only succeed if the strings bank has been loaded.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_parameter_description_by_name(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name. (UTF-8 string)|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioParameterDescription](structs#fmodstudioparameterdescription)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_parameter_description_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::System::getParameterDescriptionByID](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getparameterdescriptionbyid)

<br />

This function retrieves a global parameter by ID.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_parameter_description_by_id(parameter_id)
> ```

|Argument|Type|Description|
|----|----|----|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|Parameter ID.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioParameterDescription](structs#fmodstudioparameterdescription)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_parameter_description_count

> **:link: External:** False

> **FMOD Function:** [Studio::System::getParameterDescriptionCount](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getparameterdescriptioncount)

<br />

This function retrieves the number of global parameters.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_parameter_description_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_parameter_description_list

> **:link: External:** False

> **FMOD Function:** [Studio::System::getParameterDescriptionList](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getparameterdescriptionlist)

<br />

This function retrieves an array of global parameters.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_parameter_description_list()
> ```

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [FmodStudioParameterDescription](structs#fmodstudioparameterdescription)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_parameter_label_by_name

> **:link: External:** False

> **FMOD Function:** [Studio::System::getParameterLabelByName](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getparameterlabelbyname)

<br />

This function retrieves a global parameter label by name or path.

`name` can be the short name (such as 'Wind') or the full path (such as 'parameter:/Ambience/Wind'). Path lookups will only succeed if the strings bank has been loaded.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_parameter_label_by_name(name, labelindex)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Parameter name. (UTF-8 string)|
|labelindex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Label index to retrieve.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_parameter_label_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::System::getParameterLabelByID](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getparameterlabelbyid)

<br />

This function retrieves a global parameter label by ID.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_parameter_label_by_id(parameter_id, label_index)
> ```

|Argument|Type|Description|
|----|----|----|
|parameter_id|[FmodStudioParameterId](structs#fmodstudioparameterid)|Parameter ID.|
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

# fmod_studio_system_get_vca

> **:link: External:** False

> **FMOD Function:** [Studio::System::getVCA](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getvca)

<br />

This function allows you to retrieve a handle for any VCA in the global mixer.

`path` may be a path, such as `vca:/MyVCA`, or an ID string, such as `{d9982c58-a056-4e6c-b8e3-883854b4bffb}`.

Note that path lookups will only succeed if the [strings bank](https://www.fmod.com/docs/2.03/api/glossary.html#studio-strings-bank) has been loaded.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_vca(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path or the ID string that identifies the VCA. (UTF-8 string)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_vca_by_id

> **:link: External:** False

> **FMOD Function:** [Studio::System::getVCAByID](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getvcabyid)

<br />

This function allows you to retrieve a handle for any VCA in the global mixer by its GUID.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_vca_by_id(guid_str)
> ```

|Argument|Type|Description|
|----|----|----|
|guid_str|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|VCA GUID.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_advanced_settings

> **:link: External:** False

> **FMOD Function:** [Studio::System::setAdvancedSettings](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setadvancedsettings)

<br />

This function sets advanced settings. This must be called prior to Studio initialization.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_advanced_settings(settings)
> ```

|Argument|Type|Description|
|----|----|----|
|settings|[FmodStudioAdvancedSettings](structs#fmodstudioadvancedsettings)||

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
var _adv_settings = new FmodStudioAdvancedSettings();
_adv_settings.studio_update_period = 40;
_adv_settings.streaming_schedule_delay = -1;
fmod_studio_system_set_advanced_settings(_adv_settings);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_advanced_settings

> **:link: External:** False

> **FMOD Function:** [Studio::System::getAdvancedSettings](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getadvancedsettings)

<br />

This function retrieves advanced settings.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_advanced_settings()
> ```

<br>

 <br>

<br>

**Returns:**

> [FmodStudioAdvancedSettings](structs#fmodstudioadvancedsettings)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_start_command_capture

> **:link: External:** False

> **FMOD Function:** [Studio::System::startCommandCapture](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_startcommandcapture)

<br />

This function starts recording Studio commands to a file.

The commands generated by the FMOD Studio API can be captured and later replayed for debug and profiling purposes.

Unless the `FMOD_STUDIO_COMMANDCAPTURE.SKIP_INITIAL_STATE` flag is specified, the command capture will first record the set of all banks and event instances that currently exist.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_start_command_capture(filename, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to which the recorded commands are written. (UTF-8 string)|
|flags|[FMOD_STUDIO_COMMANDCAPTURE](constants#fmod_studio_commandcapture)|Flags that control command capturing.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_stop_command_capture

> **:link: External:** False

> **FMOD Function:** [Studio::System::stopCommandCapture](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_stopcommandcapture)

<br />

This function stops recording Studio commands.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_stop_command_capture()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_load_command_replay

> **:link: External:** False

> **FMOD Function:** [Studio::System::loadCommandReplay](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_loadcommandreplay)

<br />

This function loads a command replay and returns its handle.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_load_command_replay(filename, flags)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file from which to load the command replay. (UTF-8 string)|
|flags|[FMOD_STUDIO_COMMANDCAPTURE](constants#fmod_studio_commandcapture)|Flags that control command capturing.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_buffer_usage

> **:link: External:** False

> **FMOD Function:** [Studio::System::getBufferUsage](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getbufferusage)

<br />

This function retrieves buffer usage information in a struct.

Stall count and time values are cumulative. They can be reset by calling [fmod_studio_system_reset_buffer_usage](studio_system#fmod_studio_system_reset_buffer_usage).

Stalls due to the studio command queue overflowing can be avoided by setting a larger command queue size with [fmod_studio_system_set_advanced_settings](studio_system#fmod_studio_system_set_advanced_settings).

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_buffer_usage()
> ```

<br>

 <br>

<br>

**Returns:**

> [FmodStudioBufferUsage](structs#fmodstudiobufferusage)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_reset_buffer_usage

> **:link: External:** False

> **FMOD Function:** [Studio::System::resetBufferUsage](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_resetbufferusage)

<br />

This function resets the memory buffer usage statistics tracked by the FMOD Studio System.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_reset_buffer_usage()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_cpu_usage

> **:link: External:** False

> **FMOD Function:** [Studio::System::getCPUUsage](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getcpuusage)

<br />

This function retrieves the amount of CPU used for different parts of the Studio engine.

For readability, the percentage values are smoothed to provide a more stable output.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_cpu_usage()
> ```

<br>

 <br>

<br>

**Returns:**

> [FmodStudioCPUUsage](structs#fmodstudiocpuusage)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_memory_usage

> **:link: External:** False

> **FMOD Function:** [Studio::System::getMemoryUsage](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getmemoryusage)

<br />

This function retrieves memory usage statistics.

The memory usage `sample_data` value for the system is the total size of non-streaming sample data currently loaded.

Memory usage statistics are only available in logging builds, in release builds the returned struct will contain zero for all values after calling this function.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_memory_usage()
> ```

<br>

 <br>

<br>

**Returns:**

> [FmodStudioMemoryUsage](structs#fmodstudiomemoryusage)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_callback

> **:link: External:** False

> **FMOD Function:** [Studio::System::setCallback](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setcallback)

<br />

This function enables a callback for the FMOD Studio System. The callbacks will be received in the Async Social event.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_callback(type)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[FMOD_STUDIO_SYSTEM_CALLBACK](constants#fmod_studio_system_callback)||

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"fmod_studio_system_set_callback"`|
|kind|[FMOD_STUDIO_SYSTEM_CALLBACK](constants#fmod_studio_system_callback)|The callback type|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle of the bank. Only valid when kind=`FMOD_STUDIO_SYSTEM_CALLBACK.BANK_UNLOAD`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_set_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::System::setUserData](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_setuserdata)

<br />

This function allows you to attach a real value to this object.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_set_user_data(data)
> ```

|Argument|Type|Description|
|----|----|----|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The real value to attach.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::System::getUserData](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getuserdata)

<br />

This function retrieves the real value attached to this object. Returns `NaN` if no value is attached.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_user_data()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_sound_info

> **:link: External:** False

> **FMOD Function:** [Studio::System::getSoundInfo](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getsoundinfo)

<br />

This function retrieves information for loading a sound from the audio table.

The returned struct contains information to be passed to [fmod_system_create_sound](system#fmod_system_create_sound) (which will create a parent sound), along with a subsound index to be passed to [fmod_sound_get_sub_sound](sound#fmod_sound_get_sub_sound) once the parent sound is loaded.

The user is expected to call [fmod_system_create_sound](system#fmod_system_create_sound) with the given information. It is up to the user to combine in any desired loading flags, such as `FMOD_MODE.CREATESTREAM`, `FMOD_MODE.CREATECOMPRESSEDSAMPLE` or `FMOD_MODE.NONBLOCKING` with the flags in `mode` (in the returned struct).

When the banks have been loaded via [fmod_studio_system_load_bank_memory](studio_system#fmod_studio_system_load_bank_memory), the mode will be returned as `FMOD_MODE.OPENMEMORY_POINT`. This won't work with the default `FMOD_MODE.CREATESAMPLE` mode. For memory banks, you should add in the `FMOD_MODE.CREATECOMPRESSEDSAMPLE` or FMOD_CREATESTREAM flag, or remove `FMOD_MODE.OPENMEMORY_POINT` and add `FMOD_MODE.OPENMEMORY` to decompress the sample into a new allocation.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_sound_info(key)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key that identifies the sound. (UTF-8 string)|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioSoundInfo](structs#fmodstudiosoundinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_get_core_system

> **:link: External:** False

> **FMOD Function:** [Studio::System::getCoreSystem](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_getcoresystem)

<br />

This function retrieves the Core System.

The Core System object can be retrieved before initializing the Studio System object to call additional core configuration functions.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_get_core_system()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_lookup_id

> **:link: External:** False

> **FMOD Function:** [Studio::System::lookupID](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_lookupid)

<br />

This function retrieves the GUID for a bank, event, snapshot, bus or VCA.

The [strings bank](https://www.fmod.com/docs/2.03/api/glossary.html#studio-strings-bank) must be loaded prior to calling this function, otherwise `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next [fmod_last_result](misc#fmod_last_result) call.

The path can be copied to the system clipboard from FMOD Studio using the "Copy Path" context menu command.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_lookup_id(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Path. (UTF-8 string)|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_lookup_path

> **:link: External:** False

> **FMOD Function:** [Studio::System::lookupPath](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_lookuppath)

<br />

This function retrieves the path for a bank, event, snapshot, bus or VCA.

The [strings bank](https://www.fmod.com/docs/2.03/api/glossary.html#studio-strings-bank) must be loaded prior to calling this function, otherwise `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next [fmod_last_result](misc#fmod_last_result) call.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_lookup_path(str_guid)
> ```

|Argument|Type|Description|
|----|----|----|
|str_guid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|GUID.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_system_is_valid

> **:link: External:** False

> **FMOD Function:** [Studio::System::isValid](https://www.fmod.com/docs/2.03/api/studio-api-system.html#studio_system_isvalid)

<br />

This function checks that the System reference is valid and has been initialized.

<br>

**Syntax:**

> ```gml
> fmod_studio_system_is_valid()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>