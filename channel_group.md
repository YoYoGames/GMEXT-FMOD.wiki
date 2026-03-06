<a id="top"></a>

# **Channel Group**

> **FMOD Object:** [ChannelGroup](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html)

<br />

This module contains functionality related to Channel Groups, which are submixes in the mixing hierarchy akin to buses that can contain both Channel and ChannelGroup objects.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [fmod_channel_group_get_num_channels](channel_group#fmod_channel_group_get_num_channels)
* [fmod_channel_group_get_channel](channel_group#fmod_channel_group_get_channel)
* [fmod_channel_group_add_group](channel_group#fmod_channel_group_add_group)
* [fmod_channel_group_get_num_groups](channel_group#fmod_channel_group_get_num_groups)
* [fmod_channel_group_get_group](channel_group#fmod_channel_group_get_group)
* [fmod_channel_group_get_parent_group](channel_group#fmod_channel_group_get_parent_group)
* [fmod_channel_set_channel_group](channel_group#fmod_channel_set_channel_group)
* [fmod_channel_get_channel_group](channel_group#fmod_channel_get_channel_group)
* [fmod_channel_group_get_name](channel_group#fmod_channel_group_get_name)
* [fmod_channel_group_release](channel_group#fmod_channel_group_release)
* [fmod_channel_group_get_system_object](channel_group#fmod_channel_group_get_system_object)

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

# fmod_channel_group_get_num_channels

> **:link: External:** False

> **FMOD Function:** [ChannelGroup::getNumChannels](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html#channelgroup_getnumchannels)

<br />

This function retrieves the number of Channels that feed into this group.

<br>

**Syntax:**

> ```gml
> fmod_channel_group_get_num_channels(channel_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a ChannelGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_group_get_channel

> **:link: External:** False

> **FMOD Function:** [ChannelGroup::getChannel](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html#channelgroup_getchannel)

<br />

This function retrieves the Channel at the specified index in the list of Channel inputs.

The function returns a reference to the Channel.

<br>

**Syntax:**

> ```gml
> fmod_channel_group_get_channel(channel_group_ref, index)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a ChannelGroup.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the list of [Channel](https://www.fmod.com/docs/2.03/api/core-api-channel.html) inputs.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_group_add_group

> **:link: External:** False

> **FMOD Function:** [ChannelGroup::addGroup](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html#channelgroup_addgroup)

<br />

This function adds a ChannelGroup as an input to this group.

The function returns a reference to the [DSPConnection](https://www.fmod.com/docs/2.03/api/core-api-dspconnection.html) created between the head DSP of `child_channel_group_ref` and the tail DSP of `channel_group_ref`.

<br>

**Syntax:**

> ```gml
> fmod_channel_group_add_group(channel_group_ref, child_channel_group_ref, propagate_dsp_clock)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a ChannelGroup.|
|child_channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ChannelGroup to add.|
|propagate_dsp_clock|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to recursively propagate this object's clock values to `child_channel_group_ref`.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_group_get_num_groups

> **:link: External:** False

> **FMOD Function:** [ChannelGroup::getNumGroups](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html#channelgroup_getnumgroups)

<br />

This function retrieves the number of ChannelGroups that feed into to this group.

<br>

**Syntax:**

> ```gml
> fmod_channel_group_get_num_groups(channel_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a ChannelGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_group_get_group

> **:link: External:** False

> **FMOD Function:** [ChannelGroup::getGroup](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html#channelgroup_getgroup)

<br />

This function retrieves the ChannelGroup at the specified index in the list of group inputs.

<br>

**Syntax:**

> ```gml
> fmod_channel_group_get_group(channel_group_ref, group_index)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a ChannelGroup.|
|group_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset into the list of group inputs. A value in the range [0, [fmod_channel_group_get_num_groups](channel_group#fmod_channel_group_get_num_groups)].|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_group_get_parent_group

> **:link: External:** False

> **FMOD Function:** [ChannelGroup::getParentGroup](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html#channelgroup_getparentgroup)

<br />

This function retrieves the ChannelGroup this object outputs to.

<br>

**Syntax:**

> ```gml
> fmod_channel_group_get_parent_group(channel_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a ChannelGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_group_get_name

> **:link: External:** False

> **FMOD Function:** [ChannelGroup::getName](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html#channelgroup_getname)

<br />

This function retrieves the name set when the group was created.

<br>

**Syntax:**

> ```gml
> fmod_channel_group_get_name(channel_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a ChannelGroup.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_group_release

> **:link: External:** False

> **FMOD Function:** [ChannelGroup::release](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html#channelgroup_release)

<br />

This function frees the memory for the group.

> [!NOTE]
>
>  Any [Channels](https://www.fmod.com/docs/2.03/api/core-api-channel.html) or [ChannelGroups](https://www.fmod.com/docs/2.03/api/core-api-channelgroup.html) feeding into this group are moved to the master ChannelGroup.

<br>

**Syntax:**

> ```gml
> fmod_channel_group_release(channel_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a ChannelGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fmod_channel_group_get_system_object

> **:link: External:** False

> **FMOD Function:** [ChannelControl::getSystemObject](https://www.fmod.com/docs/2.03/api/core-api-channelcontrol.html#channelcontrol_getsystemobject)

<br />

This function retrieves the [System](https://www.fmod.com/docs/2.03/api/core-api-system.html) that created this object.

<br>

**Syntax:**

> ```gml
> fmod_channel_group_get_system_object(channel_group_ref)
> ```

|Argument|Type|Description|
|----|----|----|
|channel_group_ref|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A reference to a ChannelGroup.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>