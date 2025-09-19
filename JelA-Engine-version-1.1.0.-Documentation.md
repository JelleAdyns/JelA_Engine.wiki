# Table of Contents
- 1.0 [Bug Fixes](#bug-fixes)
	- [Observers](#bug-observers)
		- [jela::Observer](#bug-observers-observer)
		- [jela::Subject](#bug-observers-subject)
	- [Resources](#bug-resources)
		- [setup](#bug-resources-setup)
		- [jela::ResourcePtr](#bug-resources-resourceptr)
- 2.0 [Improvements](#improvements)
	- [Audio](#imp-audio)
		- [jela::LogAudio](#imp-audio-logaudio)
	- [Observers](#imp-observers)
		- [void jela::Subject::AddObserver(jela::Observer<Args... >* pObserver)](#imp-observers-addobserver)
	- [Resources](#imp-resources)
		- [jela::ResourceManager](#imp-resources-resourcemanager)
- 3.0 [Added Features](#added-features)
	- [Audio](#add-audio)
		- [jela::SoundInstanceID](#add-audio-soundinstanceid)
			- [std::optional<uint8_t> jela::SoundInstanceID::GetID() const](#add-audio-getid)
			- [void jela::SoundInstanceID::Init(uint8_t index)](#add-audio-init)
			- [void jela::SoundInstanceID::SaveSubject(jela::Subject<uint8_t, std::vector<jela::SoundInstanceID*>&>* pSubject)](#add-audio-savesubject)
		- [jela::XAudio](#add-audio-xaudio)
			- [void jela::XAudio::AddSound(const tstring& filename, jela::SoundID id)](#add-audio-addsound)
			- [void jela::XAudio::RemoveSound(jela::SoundID id)](#add-audio-removesound)
			- [void jela::XAudio::PlaySoundClip(jela::SoundID id, bool repeat, uint8_t volume = 100, float frequency = 1.f) const](#add-audio-playsoundclip)
			- [void jela::XAudio::PlaySoundInstance(jela::SoundID id, bool repeat, jela::SoundInstanceID& instanceId, uint8_t volume = 100, float frequency = 1.f) const](#add-audio-playsoundinstance)
			- [uint8_t jela::XAudio::GetMasterVolume() const](#add-audio-getmastervolume)
			- [void jela::XAudio::SetMasterVolume(uint8_t newVolume)](#add-audio-setmastervolume)
			- [void jela::XAudio::IncrementMasterVolume()](#add-audio-incrementmastervolume)
			- [void jela::XAudio::DecrementMasterVolume()](#add-audio-decrementmastervolume)
			- [void jela::XAudio::ToggleMute()](#add-audio-togglemute)
			- [void jela::XAudio::PauseSound(jela::SoundID id) const](#add-audio-pausesound)
			- [void jela::XAudio::PauseSound(jela::SoundID id, const jela::SoundInstanceID& instanceId) const](#add-audio-pausesoundinst)
			- [void jela::XAudio::PauseAllSounds() const](#add-audio-pauseallsounds)
			- [void jela::XAudio::ResumeSound(jela::SoundID id) const](#add-audio-resumesound)
			- [void jela::XAudio::ResumeSound(jela::SoundID id, const jela::SoundInstanceID& instanceId) const](#add-audio-resumesoundinst)
			- [void jela::XAudio::ResumeAllSounds() const](#add-audio-resumeallsounds)
			- [void jela::XAudio::StopSound(jela::SoundID id) const](#add-audio-stopsound)
			- [void jela::XAudio::StopSound(jela::SoundID id, const jela::SoundInstanceID& instanceId) const](#add-audio-stopsoundinst)
			- [void jela::XAudio::StopAllSounds() const](#add-audio-stopallsounds)
			- [static void jela::XAudio::SetNrOfChannelsPerFormat(uint16_t amount)](#add-audio-setnrofchannels)

	- [Observers](#add-observers)
		- [bool jela::Subject::HasObserver(jela:Observer<Args...>* pObserver)](#add-observers-hasobserver)
	- [Resources](#add-resources)
		- [const tstring& jela::Texture::GetFileName() const](#add-resources-getfilename)
- 4.0 [Deprecated Features](#deprecated-features)

# 1.0 Bug Fixes<a id='bug-fixes'></a>
## Observers<a id='bug-observers'></a>
- ### 🌟 jela::Observer<a id='bug-observers-observer'></a>
	- `jela::Observer` now implements a default rule of 5, meaning the Observer can be moved and copied.
- ### 🌟 jela::Subject<a id='bug-observers-subject'></a>
	- `jela::Subject` now implements a default rule of 5, meaning the Subject can be moved and copied.

## Resources<a id='bug-resources'></a>
- ### 🌟 Setup<a id='bug-resources-setup'></a>
	- The `Resources` folder now gets copied to the location of the .exe file independant of the work environment. (Tested in Visual Studio 2022 and CLion)
- ### 🌟 jela::ResourcePtr<a id='bug-resources-resourceptr'></a>
	- `jela::ResourcePtr` objects can now be stored inside a container without losing their references when the container resizes. Implements the Observer interface.


# 2.0 Improvements<a id='improvements'></a>
## Audio<a id='imp-audio'></a>
- ### 🌟 jela::LogAudio<a id='imp-audio-logaudio'></a>
	- `jela::LogAudio` now formats info using the `std::format` library.

## Observers<a id='imp-observers'></a>
- ### 🌟 void jela::Subject::AddObserver(jela::Observer<Args... >* pObserver)<a id='imp-observers-addobserver'></a>
	- Now just prints a message when Observer was already found instead of throwing an exception.
	- Now uses `emplace_back()` instead of `push_back()`.

## Resources<a id='imp-resources'></a>
- ### 🌟 jela::ResourceManager<a id='imp-resources-resourcemanager'></a>
	- Storing Resources now uses much less memory.

# 3.0 Added Features<a id='added-features'></a>
## Audio<a id='add-audio'></a>
- ### 🌟 jela::SoundInstanceID <a id='add-audio-soundinstanceid'></a>
	Represents an ID refering to a specific audio channel to be able to stop or pause a specific instance of a playing sound. Meant specifically for internal use. Implements the Observer interface. See [`jela::PlaySoundInstance()`](#add-audio-playsoundinstance) to learn how to use a `jela::SoundInstanceID` object.
	- ### 🌟 std::optional<uint8_t> jela::SoundInstanceID::GetID() const<a id='add-audio-getid'></a>
	Returns a copy of the current ID the object represents. Will be `std::nullopt` if the sound that the ID was referring has stopped.
	- ### 🌟 void jela::SoundInstanceID::Init(uint8_t index)<a id='add-audio-init'></a>
	INTERNAL USE ONLY.
	Sets the ID if no ID was present. Is used for when you start playing a sound on a new channel internally.
	- ### 🌟 void jela::SoundInstanceID::SaveSubject(jela::Subject<uint8_t, std::vector<jela::SoundInstanceID*>&>* pSubject)<a id='add-audio-savesubject'></a>
	INTERNAL USE ONLY.
	Saves a pointer to the Subject that updates the SoundInstanceID Observer internally, to handle internal references.
- ### 🌟 jela::XAudio <a id='add-audio-xaudio'></a>
	`jela::XAudio` is a new Audio Service that uses XAudio2. To use this service, you need to register it to the `jela::AudioLocator`:
	```C++
	jela::AudioLocator::RegisterAudioService(std::make_unique<jela::XAudio>());
	```
	- ### 🌟 void jela::XAudio::AddSound(const tstring& filename, jela::SoundID id)<a id='add-audio-addsound'></a>
	- ### 🌟 void jela::XAudio::RemoveSound(jela::SoundID id)<a id='add-audio-removesound'></a>
	- ### 🌟 void jela::XAudio::PlaySoundClip(jela::SoundID id, bool repeat, uint8_t volume = 100, float frequency = 1.f) const<a id='add-audio-playsoundclip'></a>
	- ### 🌟 void jela::XAudio::PlaySoundInstance(jela::SoundID id, bool repeat, jela::SoundInstanceID& instanceId, uint8_t volume = 100, float frequency = 1.f) const<a id='add-audio-playsoundinstance'></a>
	- ### 🌟 uint8_t jela::XAudio::GetMasterVolume() const<a id='add-audio-getmastervolume'></a>
	- ### 🌟 void jela::XAudio::SetMasterVolume(uint8_t newVolume)<a id='add-audio-setmastervolume'></a>
	- ### 🌟 void jela::XAudio::IncrementMasterVolume()<a id='add-audio-incrementmastervolume'></a>
	- ### 🌟 void jela::XAudio::DecrementMasterVolume()<a id='add-audio-decrementmastervolume'></a>
	- ### 🌟 void jela::XAudio::ToggleMute()<a id='add-audio-togglemute'></a>
	- ### 🌟 void jela::XAudio::PauseSound(jela::SoundID id) const<a id='add-audio-pausesound'></a>
	- ### 🌟 void jela::XAudio::PauseSound(jela::SoundID id, const jela::SoundInstanceID& instanceId) const<a id='add-audio-pausesoundinst'></a>
	- ### 🌟 void jela::XAudio::PauseAllSounds() const<a id='add-audio-pauseallsounds'></a>
	- ### 🌟 void jela::XAudio::ResumeSound(jela::SoundID id) const<a id='add-audio-resumesound'></a>
	- ### 🌟 void jela::XAudio::ResumeSound(jela::SoundID id, const jela::SoundInstanceID& instanceId) const<a id='add-audio-resumesoundinst'></a>
	- ### 🌟 void jela::XAudio::ResumeAllSounds() const<a id='add-audio-resumeallsounds'></a>
	- ### 🌟 void jela::XAudio::StopSound(jela::SoundID id) const<a id='add-audio-stopsound'></a>
	- ### 🌟 void jela::XAudio::StopSound(jela::SoundID id, const jela::SoundInstanceID& instanceId) const<a id='add-audio-stopsoundinst'></a>
	- ### 🌟 void jela::XAudio::StopAllSounds() const<a id='add-audio-stopallsounds'></a>
	- ### 🌟 static void jela::XAudio::SetNrOfChannelsPerFormat(uint16_t amount)<a id='add-audio-setnrofchannels'></a>

> [!NOTE]
> `jela::XAudio` only supports .wav files.

## Observers<a id='add-observers'></a>
- ### 🌟 bool jela::Subject::HasObserver(jela:Observer<Args...>* pObserver)<a id='add-observers-hasobserver'></a>
	- Returns whether the Subject already has a pointer to the specified Observer.

## Resources<a id='add-resources'></a>
- ### 🌟 const tstring& jela::Texture::GetFileName() const<a id='add-resources-getfilename'></a>
	- Returns the name of the file that created the Texture.

# 4.0 Deprecated Features<a id='deprecated-features'></a>
- Consider the `jela::Audio` Service deprecated. It will still be available for backwards compatibility and for .mp3 playback. `jela::Audio` has been superseded by `jela::XAudio`.
> [!TIP]
> If you want to upgrade from `1.0.0` to `1.1.0` and don't want to use the deprected Audio Service, you can simply replace it by the `jela::XAudio` Service:
> ```C++
> // Old
> jela::AudioLocator::RegisterAudioService(std::make_unique<jela::Audio>());
> // New
> jela::AudioLocator::RegisterAudioService(std::make_unique<jela::XAudio>());
> ```