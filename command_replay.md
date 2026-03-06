<a id="top"></a>

# **Command Replay**

> **FMOD Object:** [Studio::CommandReplay](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html)

<br />

This module holds the functionality for the FMOD Studio command replay system, which allows API calls in a session to be recorded and later played back for debugging and performance purposes.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_studio_command_replay_set_bank_path](command_replay#fmod_studio_command_replay_set_bank_path)
* [fmod_studio_command_replay_set_create_instance_callback](command_replay#fmod_studio_command_replay_set_create_instance_callback)
* [fmod_studio_command_replay_set_frame_callback](command_replay#fmod_studio_command_replay_set_frame_callback)
* [fmod_studio_command_replay_set_load_bank_callback](command_replay#fmod_studio_command_replay_set_load_bank_callback)
* [fmod_studio_command_replay_start](command_replay#fmod_studio_command_replay_start)
* [fmod_studio_command_replay_stop](command_replay#fmod_studio_command_replay_stop)
* [fmod_studio_command_replay_get_current_command](command_replay#fmod_studio_command_replay_get_current_command)
* [fmod_studio_command_replay_get_playback_state](command_replay#fmod_studio_command_replay_get_playback_state)
* [fmod_studio_command_replay_set_paused](command_replay#fmod_studio_command_replay_set_paused)
* [fmod_studio_command_replay_get_paused](command_replay#fmod_studio_command_replay_get_paused)
* [fmod_studio_command_replay_seek_to_command](command_replay#fmod_studio_command_replay_seek_to_command)
* [fmod_studio_command_replay_seek_to_time](command_replay#fmod_studio_command_replay_seek_to_time)
* [fmod_studio_command_replay_get_command_at_time](command_replay#fmod_studio_command_replay_get_command_at_time)
* [fmod_studio_command_replay_get_command_count](command_replay#fmod_studio_command_replay_get_command_count)
* [fmod_studio_command_replay_get_command_info](command_replay#fmod_studio_command_replay_get_command_info)
* [fmod_studio_command_replay_get_command_string](command_replay#fmod_studio_command_replay_get_command_string)
* [fmod_studio_command_replay_get_length](command_replay#fmod_studio_command_replay_get_length)
* [fmod_studio_command_replay_get_system_object](command_replay#fmod_studio_command_replay_get_system_object)
* [fmod_studio_command_replay_is_valid](command_replay#fmod_studio_command_replay_is_valid)
* [fmod_studio_command_replay_set_user_data](command_replay#fmod_studio_command_replay_set_user_data)
* [fmod_studio_command_replay_get_user_data](command_replay#fmod_studio_command_replay_get_user_data)
* [fmod_studio_command_replay_release](command_replay#fmod_studio_command_replay_release)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_set_bank_path

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::setBankPath](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_setbankpath)

<br />

This function sets a path substition that will be used when loading banks with this replay.

[fmod_studio_system_load_bank_file](studio_system#fmod_studio_system_load_bank_file) commands in the replay are redirected to load banks from the specified directory, instead of using the directory recorded in the captured commands.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_set_bank_path(command_replay_ref, path)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to use when loading banks.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_set_create_instance_callback

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::setCreateInstanceCallback](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_setcreateinstancecallback)

<br />

This function enables the create event instance callback, received in the Async Social event.

The create instance callback is invoked each time a [fmod_studio_event_description_create_instance](event_description#fmod_studio_event_description_create_instance) command is processed.

The callback can either create a new event instance based on the callback parameters or skip creating the instance. If the instance is not created then subsequent commands for the event instance will be ignored in the replay.

If this callback is not set then the system will always create an event instance.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_set_create_instance_callback(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

The Social Async event executed for the create event instance callback

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"fmod_studio_command_replay_set_create_instance_callback"`|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the Command Replay triggering this event|
|event_description_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the event description associated with the newly created instance|
|event_instance_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the created instance|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_set_frame_callback

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::setFrameCallback](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_setframecallback)

<br />

This function enables a callback that is issued each time the replay reaches a new frame. This is received in the Async Social event.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_set_frame_callback(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

The Social Async event executed for the create event instance callback

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"fmod_studio_command_replay_set_frame_callback"`|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the Command Replay triggering this event|
|command_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Current playback command index|
|current_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Current playback time|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_set_load_bank_callback

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::setLoadBankCallback](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_setloadbankcallback)

<br />

This function enables the bank loading callback, received in the Async Social event.

The load bank callback is invoked whenever any of the Studio load bank functions are reached.

This callback is required to be implemented to successfully replay [fmod_studio_system_load_bank_memory](studio_system#fmod_studio_system_load_bank_memory) and [fmod_studio_system_load_bank_custom](studio_system#fmod_studio_system_load_bank_custom) commands.

The callback is responsible for loading the bank based on the callback parameters. If the bank is not loaded subsequent commands which reference objects in the bank will fail.

If this callback is not set then the system will attempt to load banks from file according to recorded [fmod_studio_system_load_bank_file](studio_system#fmod_studio_system_load_bank_file) commands and skip other load commands.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_set_load_bank_callback(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

The Social Async event executed for the create event instance callback

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"fmod_studio_command_replay_set_load_bank_callback"`|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle of the Command Replay triggering this event|
|command_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The command that involved this callback|
|bank_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The bank loaded by this function|
|bank_guid|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The GUID of the bank that needs to be loaded|
|bank_filename|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The filename of the bank that needs to be loaded|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_start

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::start](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_start)

<br />

This function begins playback.

If the replay is already running then calling this function will restart replay from the beginning.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_start(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_stop

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::stop](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_stop)

<br />

This function stops playback.

If the `FMOD_STUDIO_COMMANDREPLAY.SKIP_CLEANUP` flag has been used then the system state is left as it was at the end of the playback, otherwise all resources that were created as part of the replay will be cleaned up.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_stop(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_get_current_command

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getCurrentCommand](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getcurrentcommand)

<br />

This function retrieves the progress through the command replay.

If this function is called before [fmod_studio_command_replay_start](command_replay#fmod_studio_command_replay_start) then both `commandindex` and `currenttime` (in the returned struct) will be returned as 0. If this function is called after [fmod_studio_command_replay_stop](command_replay#fmod_studio_command_replay_stop) then the index and time of the last command which was replayed will be returned.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_current_command(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> [FmodCommandReplayCurrentCommand](structs#fmodcommandreplaycurrentcommand)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_get_playback_state

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getPlaybackState](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getplaybackstate)

<br />

This function retrieves the playback state of the given CommandReplay.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_playback_state(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> [FMOD_STUDIO_PLAYBACK_STATE](constants#fmod_studio_playback_state)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_set_paused

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::setPaused](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_setpaused)

<br />

This function sets the paused state of the given CommandReplay.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_set_paused(command_replay_ref, pause)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|
|pause|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to pause, `false` to unpause.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_get_paused

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getPaused](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getpaused)

<br />

This function retrieves the paused state of the given CommandReplay (`true` if paused, `false` if not).

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_paused(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_seek_to_command

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::seekToCommand](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_seektocommand)

<br />

This function seeks the playback position to a command.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_seek_to_command(command_replay_ref, command_index)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|
|command_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The command index to seek to.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_seek_to_time

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::seekToTime](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_seektotime)

<br />

This function moves the playback position to the the first command at or after `time`. If no command exists at or after `time`, then `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned (in the next [fmod_last_result](misc#fmod_last_result) call).

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_seek_to_time(command_replay_ref, time)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|
|time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time to seek to.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_get_command_at_time

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getCommandAtTime](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getcommandattime)

<br />

This function retrieves the command index corresponding to the given playback time.

This will return an index for the first command at or after `time`. If `time` is greater than the total playback time then `FMOD_RESULT.ERR_EVENT_NOTFOUND` is returned (in the next [fmod_last_result](misc#fmod_last_result) call).

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_command_at_time(command_replay_ref, time)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|
|time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time used to find a command index.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_get_command_count

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getCommandCount](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getcommandcount)

<br />

This function retrieves the number of commands in the replay.

May be used in conjunction with [fmod_studio_command_replay_get_command_info](command_replay#fmod_studio_command_replay_get_command_info) to enumerate the commands in the replay.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_command_count(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_get_command_info

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getCommandInfo](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getcommandinfo)

<br />

This function retrieves command information.

May be used in conjunction with [fmod_studio_command_replay_get_command_count](command_replay#fmod_studio_command_replay_get_command_count) to enumerate the commands in the replay.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_command_info(command_replay_ref, command_index)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|
|command_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the command.|

<br>

 <br>

<br>

**Returns:**

> [FmodCommandReplayCommandInfo](structs#fmodcommandreplaycommandinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_get_command_string

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getCommandString](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getcommandstring)

<br />

This function returns the string representation of a command.

If the string representation of the command is too long to fit in the buffer it will be truncated and this function will return `FMOD_RESULT.ERR_TRUNCATED` (in the next [fmod_last_result](misc#fmod_last_result) call).

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_command_string(command_replay_ref, command_index)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|
|command_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the command.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_get_length

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getLength](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getlength)

<br />

This function retrieves the total playback time.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_length(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_get_system_object

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getSystem](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getsystem)

<br />

This function retrieves the Studio System object associated with this replay object.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_system_object(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_is_valid

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::isValid](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_isvalid)

<br />

This function checks that the CommandReplay reference is valid.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_is_valid(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_set_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::setUserData](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_setuserdata)

<br />

This function sets user data.

This allows a real value to be attached to this object. See [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data) for an example of how to get and set user data.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_set_user_data(command_replay_ref, data)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|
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

# fmod_studio_command_replay_get_user_data

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::getUserData](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_getuserdata)

<br />

This function retrieves user data attached to this object (a real value, passed into [fmod_studio_command_replay_set_user_data](command_replay#fmod_studio_command_replay_set_user_data)).

The function returns `NaN` if there is no user data attached to the bank.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_get_user_data(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_studio_command_replay_release

> **:link: External:** False

> **FMOD Function:** [Studio::CommandReplay::release](https://www.fmod.com/docs/2.03/api/studio-api-commandreplay.html#studio_commandreplay_release)

<br />

This function releases the command replay.

<br>

**Syntax:**

> ```gml
> fmod_studio_command_replay_release(command_replay_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|command_replay_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a CommandReplay.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>