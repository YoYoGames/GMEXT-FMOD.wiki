<a id="top"></a>

# **Sound Group**

> **FMOD Object:** [SoundGroup](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html)

<br />

This module holds functionality related to Sound Groups.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_sound_group_set_max_audible](sound_group#fmod_sound_group_set_max_audible)
* [fmod_sound_group_get_max_audible](sound_group#fmod_sound_group_get_max_audible)
* [fmod_sound_group_set_max_audible_behavior](sound_group#fmod_sound_group_set_max_audible_behavior)
* [fmod_sound_group_get_max_audible_behavior](sound_group#fmod_sound_group_get_max_audible_behavior)
* [fmod_sound_group_set_mute_fade_speed](sound_group#fmod_sound_group_set_mute_fade_speed)
* [fmod_sound_group_get_mute_fade_speed](sound_group#fmod_sound_group_get_mute_fade_speed)
* [fmod_sound_group_set_volume](sound_group#fmod_sound_group_set_volume)
* [fmod_sound_group_get_volume](sound_group#fmod_sound_group_get_volume)
* [fmod_sound_group_get_num_sounds](sound_group#fmod_sound_group_get_num_sounds)
* [fmod_sound_group_get_sound](sound_group#fmod_sound_group_get_sound)
* [fmod_sound_group_get_num_playing](sound_group#fmod_sound_group_get_num_playing)
* [fmod_sound_group_stop](sound_group#fmod_sound_group_stop)
* [fmod_sound_group_get_name](sound_group#fmod_sound_group_get_name)
* [fmod_sound_group_release](sound_group#fmod_sound_group_release)
* [fmod_sound_group_get_system_object](sound_group#fmod_sound_group_get_system_object)
* [fmod_sound_group_set_user_data](sound_group#fmod_sound_group_set_user_data)
* [fmod_sound_group_get_user_data](sound_group#fmod_sound_group_get_user_data)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_set_max_audible

> **:link: External:** False

> **FMOD Function:** [SoundGroup::setMaxAudible](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_setmaxaudible)

<br />

This function sets the maximum number of playbacks to be audible at once in a sound group.

If playing instances of sounds in this group equal or exceed number specified here, attempts to play more of the sounds will be met with `FMOD_RESULT.ERR_MAXAUDIBLE` by default.
Use [fmod_sound_group_set_max_audible_behavior](sound_group#fmod_sound_group_set_max_audible_behavior) to change the way the sound playback behaves when too many sounds are playing. Muting, failing and stealing behaviors can be specified. See [FMOD_SOUNDGROUP_BEHAVIOR](constants#fmod_soundgroup_behavior).

[fmod_sound_group_get_num_playing](sound_group#fmod_sound_group_get_num_playing) can be used to determine how many instances of the sounds in the SoundGroup are currently playing.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_set_max_audible(sound_group_ref, max_audible)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|
|max_audible|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of playbacks to be audible at once. -1 denotes unlimited (default).|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_max_audible

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getMaxAudible](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getmaxaudible)

<br />

This function retrieves the maximum number of playbacks to be audible at once in a sound group.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_max_audible(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_set_max_audible_behavior

> **:link: External:** False

> **FMOD Function:** [SoundGroup::setMaxAudibleBehavior](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_setmaxaudiblebehavior)

<br />

This function changes the way the sound playback behaves when too many sounds are playing in a soundgroup.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_set_max_audible_behavior(sound_group_ref, behavior)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|
|behavior|[FMOD_SOUNDGROUP_BEHAVIOR](constants#fmod_soundgroup_behavior)|The [SoundGroup](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html)'s max playbacks behavior. The default is `FMOD_SOUNDGROUP_BEHAVIOR.FAIL`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_max_audible_behavior

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getMaxAudibleBehavior](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getmaxaudiblebehavior)

<br />

This function retrieves the current max audible behavior.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_max_audible_behavior(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [FMOD_SOUNDGROUP_BEHAVIOR](constants#fmod_soundgroup_behavior)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_set_mute_fade_speed

> **:link: External:** False

> **FMOD Function:** [SoundGroup::setMuteFadeSpeed](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_setmutefadespeed)

<br />

This function sets a mute fade time.

If a mode besides `FMOD_SOUNDGROUP_BEHAVIOR.MUTE` is used, the fade speed is ignored.

When more sounds are playing in a SoundGroup than are specified with [fmod_sound_group_set_max_audible](sound_group#fmod_sound_group_set_max_audible), the least important [Sound](https://www.fmod.com/docs/2.03/api/core-api-sound.html) (i.e. lowest priority / lowest audible volume due to 3D position, volume, etc.) will fade to silence if `FMOD_SOUNDGROUP_BEHAVIOR.MUTE` is used, and any previous sounds that were silent because of this rule will fade in if they are more important.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_set_mute_fade_speed(sound_group_ref, speed)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|
|speed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The fade time, in seconds. 0 means no fading (default).|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_mute_fade_speed

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getMuteFadeSpeed](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getmutefadespeed)

<br />

This function retrieves the current mute fade time, in seconds.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_mute_fade_speed(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_set_volume

> **:link: External:** False

> **FMOD Function:** [SoundGroup::setVolume](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_setvolume)

<br />

This function sets the volume of the sound group.

> [!NOTE]
>
>  This scales the volume of all [Channels](https://www.fmod.com/docs/2.03/api/core-api-channel.html) playing [Sounds](https://www.fmod.com/docs/2.03/api/core-api-sound.html) in this [SoundGroup](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html).

<br>

**Syntax:**

> ```gml
> fmod_sound_group_set_volume(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_volume

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getVolume](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getvolume)

<br />

This function retrieves the volume level of the sound group.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_volume(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_num_sounds

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getNumSounds](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getnumsounds)

<br />

This function retrieves the current number of [Sounds](https://www.fmod.com/docs/2.03/api/core-api-sound.html) in this SoundGroup.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_num_sounds(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_sound

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getSound](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getsound)

<br />

This function retrieves a sound.

> [!NOTE]
>
>  Use [fmod_sound_group_get_num_sounds](sound_group#fmod_sound_group_get_num_sounds) in conjunction with this function to enumerate all sounds in a [SoundGroup](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html).

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_sound(sound_group_ref, sound_index)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|
|sound_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the sound in the given SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_num_playing

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getNumPlaying](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getnumplaying)

<br />

This function retrieves the number of currently playing [Channels](https://www.fmod.com/docs/2.03/api/core-api-channel.html) for the [SoundGroup](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html).

The function returns the number of [Channels](https://www.fmod.com/docs/2.03/api/core-api-channel.html) playing. If the [SoundGroup](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html) only has one [Sound](https://www.fmod.com/docs/2.03/api/core-api-sound.html), and that Sound is playing twice, the figure returned will be two.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_num_playing(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_stop

> **:link: External:** False

> **FMOD Function:** [SoundGroup::stop](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_stop)

<br />

This function stops all sounds within this sound group.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_stop(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_name

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getName](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getname)

<br />

This function retrieves the name of the sound group.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_name(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_release

> **:link: External:** False

> **FMOD Function:** [SoundGroup::release](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_release)

<br />

This function releases a soundgroup object and returns all sounds back to the master sound group.

> [!IMPORTANT]
>
>  You cannot release the master [SoundGroup](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html).

<br>

**Syntax:**

> ```gml
> fmod_sound_group_release(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_system_object

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getSystemObject](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getsystemobject)

<br />

This function retrieves the parent System object.

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_system_object(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_set_user_data

> **:link: External:** False

> **FMOD Function:** [SoundGroup::setUserData](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_setuserdata)

<br />

This function sets a floating-point user value associated with this object.

> [!NOTE]
>
>  While FMOD supports arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to set a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_sound_group_set_user_data(sound_group_ref, data)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value to set on the object.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_sound_group_get_user_data

> **:link: External:** False

> **FMOD Function:** [SoundGroup::getUserData](https://www.fmod.com/docs/2.03/api/core-api-soundgroup.html#soundgroup_getuserdata)

<br />

This function retrieves a user value associated with this object, as set with an earlier call to [fmod_sound_group_set_user_data](sound_group#fmod_sound_group_set_user_data).

> [!NOTE]
>
>  While FMOD allows arbitrary [User Data](https://www.fmod.com/docs/2.03/api/glossary.html#user-data), this function only allows you to get a real value (a double-precision floating-point value).

<br>

**Syntax:**

> ```gml
> fmod_sound_group_get_user_data(sound_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|sound_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a SoundGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>