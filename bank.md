<a id="top"></a>

# **Bank**

> **FMOD Object:** [Studio::Bank](https://www.fmod.com/docs/2.03/api/studio-api-bank.html)

<br />

This module holds the functionality for FMOD Studio banks, which contain the metadata and audio sample data required for runtime mixing and playback. Audio sample data may be packed into the same bank as the events which reference it, or it may be packed into separate banks.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_studio_bank_get_loading_state](bank#fmod_studio_bank_get_loading_state)
* [fmod_studio_bank_load_sample_data](bank#fmod_studio_bank_load_sample_data)
* [fmod_studio_bank_unload_sample_data](bank#fmod_studio_bank_unload_sample_data)
* [fmod_studio_bank_get_sample_loading_state](bank#fmod_studio_bank_get_sample_loading_state)
* [fmod_studio_bank_unload](bank#fmod_studio_bank_unload)
* [fmod_studio_bank_get_bus_count](bank#fmod_studio_bank_get_bus_count)
* [fmod_studio_bank_get_bus_list](bank#fmod_studio_bank_get_bus_list)
* [fmod_studio_bank_get_event_count](bank#fmod_studio_bank_get_event_count)
* [fmod_studio_bank_get_event_description_list](bank#fmod_studio_bank_get_event_description_list)
* [fmod_studio_bank_get_string_count](bank#fmod_studio_bank_get_string_count)
* [fmod_studio_bank_get_string_info](bank#fmod_studio_bank_get_string_info)
* [fmod_studio_bank_get_vca_count](bank#fmod_studio_bank_get_vca_count)
* [fmod_studio_bank_get_vca_list](bank#fmod_studio_bank_get_vca_list)
* [fmod_studio_bank_get_id](bank#fmod_studio_bank_get_id)
* [fmod_studio_bank_get_path](bank#fmod_studio_bank_get_path)
* [fmod_studio_bank_is_valid](bank#fmod_studio_bank_is_valid)
* [fmod_studio_bank_set_user_data](bank#fmod_studio_bank_set_user_data)
* [fmod_studio_bank_get_user_data](bank#fmod_studio_bank_get_user_data)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_loading_state

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getLoadingState](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getloadingstate)

<br />

This function is used to check the loading state of a bank which has been loaded asynchronously using the `FMOD_STUDIO_LOAD_BANK.NONBLOCKING` flag, or is pending unload following a call to [fmod_studio_bank_unload](bank#fmod_studio_bank_unload).

If an asynchronous load failed due to a file error, state will contain `FMOD_STUDIO_LOADING_STATE.ERROR` and the return code from the next [fmod_last_result](misc#fmod_last_result) call will be the error code of the bank load function.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_loading_state(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [FMOD_STUDIO_LOADING_STATE](constants#fmod_studio_loading_state)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_load_sample_data

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::loadSampleData](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_loadsampledata)

<br />

This function loads non-streaming sample data for all events in the bank.

Use this function to preload sample data ahead of time so that the events in the bank can play immediately when started.

This function is equivalent to calling [fmod_studio_event_description_load_sample_data](event_description#fmod_studio_event_description_load_sample_data) for all events in the bank, including referenced events.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_load_sample_data(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_unload_sample_data

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::unloadSampleData](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_unloadsampledata)

<br />

This function unloads non-streaming sample data for all events in the bank.

Sample data loading is reference counted and the sample data will remain loaded until unload requests corresponding to all load requests are made, or until the bank is unloaded. For more details [see Sample Data Loading](https://www.fmod.com/docs/2.03/api/studio-guide.html#sample-data-loading).

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_unload_sample_data(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_sample_loading_state

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getSampleLoadingState](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getsampleloadingstate)

<br />

This function retrieves the loading state of the samples in the bank.

May be used for tracking the status of the [fmod_studio_bank_load_sample_data](bank#fmod_studio_bank_load_sample_data) operation.

If [fmod_studio_bank_load_sample_data](bank#fmod_studio_bank_load_sample_data) has not been called for the bank then this function will return `FMOD_STUDIO_LOADING_STATE.UNLOADED` even though sample data may have been loaded by other API calls.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_sample_loading_state(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [FMOD_STUDIO_LOADING_STATE](constants#fmod_studio_loading_state)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_unload

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::unload](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_unload)

<br />

This function unloads the bank.

This will destroy all objects created from the bank, unload all sample data inside the bank, and invalidate all API handles referring to the bank.

If the bank was loaded from user-managed memory, e.g. by [fmod_studio_system_load_bank_memory](studio_system#fmod_studio_system_load_bank_memory) with the `FMOD_STUDIO_LOAD_MEMORY_MODE.MEMORY_POINT` mode, then the memory must not be freed until the unload has completed. Poll the loading state using [fmod_studio_bank_get_loading_state](bank#fmod_studio_bank_get_loading_state) or use the `FMOD_STUDIO_SYSTEM_CALLBACK.BANK_UNLOAD` system callback (see [fmod_studio_system_set_callback](studio_system#fmod_studio_system_set_callback)) to determine when it is safe to free the memory.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_unload(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_bus_count

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getBusCount](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getbuscount)

<br />

This function retrieves the number of buses in the bank.

May be used in conjunction with [fmod_studio_bank_get_bus_list](bank#fmod_studio_bank_get_bus_list) to enumerate the buses in the bank.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_bus_count(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_bus_list

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getBusList](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getbuslist)

<br />

This function retrieves an array containing the buses in the bank.

May be used in conjunction with [fmod_studio_bank_get_bus_count](bank#fmod_studio_bank_get_bus_count) to enumerate the buses in the bank.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_bus_list(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_event_count

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getEventCount](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_geteventcount)

<br />

This function retrieves the number of event descriptions in the bank.

May be used in conjunction with [fmod_studio_bank_get_event_description_list](bank#fmod_studio_bank_get_event_description_list) to enumerate the events in the bank.

This function counts the events which were added to the bank by the sound designer. The bank may contain additional events which are referenced by event instruments but were not added to the bank, and those referenced events are not counted.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_event_count(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_event_description_list

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getEventList](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_geteventlist)

<br />

This function retrieves an array containing the event descriptions in the bank.

May be used in conjunction with [fmod_studio_bank_get_event_count](bank#fmod_studio_bank_get_event_count) to enumerate the events in the bank.

This function retrieves the events which were added to the bank by the sound designer. The bank may contain additional events which are referenced by event instruments but were not added to the bank, and those referenced events are not retrieved.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_event_description_list(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_string_count

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getStringCount](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getstringcount)

<br />

This function retrieves the number of string table entries in the bank.

May be used in conjunction with [fmod_studio_bank_get_string_info](bank#fmod_studio_bank_get_string_info) to enumerate the string table in a bank.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_string_count(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_string_info

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getStringInfo](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getstringinfo)

<br />

This function retrieves a string table entry.

May be used in conjunction with [fmod_studio_bank_get_string_count](bank#fmod_studio_bank_get_string_count) to enumerate the string table in a bank.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_string_info(bank_ref, string_index)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|
|string_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|String table entry index.|

<br>

 <br>

<br>

**Returns:**

> [FmodStudioStringInfo](structs#fmodstudiostringinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_vca_count

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getVCACount](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getvcacount)

<br />

This function retrieves the number of VCAs in the bank.

May be used in conjunction with [fmod_studio_bank_get_vca_list](bank#fmod_studio_bank_get_vca_list) to enumerate the VCAs in a bank.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_vca_count(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_vca_list

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getVCAList](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getvcalist)

<br />

This function retrieves an array containing the VCAs in the bank.

May be used in conjunction with [fmod_studio_bank_get_vca_count](bank#fmod_studio_bank_get_vca_count) to enumerate the VCAs in a bank.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_vca_list(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_id

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getID](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getid)

<br />

This function retrieves the GUID of the given bank.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_id(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_get_path

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getPath](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getpath)

<br />

This function retrieves the path of the given bank.

The strings bank must be loaded prior to calling this function, otherwise `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned in the next [fmod_last_result](misc#fmod_last_result) call.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_path(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_is_valid

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::isValid](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_isvalid)

<br />

This function checks whether the given Bank reference is valid, returning `true` or `false`.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_is_valid(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_bank_set_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::setUserData](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_setuserdata)

<br />

This function allows a real value to be attached to this object. See [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data) for an example of how to get and set user data.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_set_user_data(bank_ref, data)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|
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

# fmod_studio_bank_get_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::Bank::getUserData](https://www.fmod.com/docs/2.03/api/studio-api-bank.html#studio_bank_getuserdata)

<br />

This function allows arbitrary user data to be retrieved from this object. See [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data) for an example of how to get and set user data.

The function returns `NaN` if there is no user data attached to the bank.

<br>

**Syntax:**

> ```gml
> fmod_studio_bank_get_user_data(bank_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a bank.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>