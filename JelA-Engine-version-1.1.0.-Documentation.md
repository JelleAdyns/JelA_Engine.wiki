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
- 3.0 [Added Features](#added-features)
- 4.0 [Deprecated Features](#deprecated-features)

# 1.0 Bug Fixes<a id='bug-fixes'></a>
## Observers<a id='bug-observers'></a>
### 🌟 jela::Observer<a id='bug-observers-observer'></a>
- `jela::Observer` now implements a default rule of 5, meaning the Observer can be moved and copied.
### 🌟 jela::Subject<a id='bug-observers-subject'></a>
- `jela::Subject` now implements a default rule of 5, meaning the Subject can be moved and copied.

## Resources<a id='bug-resources'></a>
### 🌟 Setup<a id='bug-resources-setup'></a>
- The `Resources` folder now gets copied to the location of the .exe file independant of the work environment. (Tested in Visual Studio 2022 and CLion)
### 🌟 jela::ResourcePtr<a id='bug-resources-resourceptr'></a>
- `jela::ResourcePtr` objects can now be stored inside a container without losing their references when the container resizes.


# 2.0 Improvements<a id='improvements'></a>
## Audio<a id='imp-audio'></a>
### 🌟 jela::LogAudio<a id='imp-audio-logaudio'></a>
- `jela::LogAudio` now formats info using the `std::format` library.

## Observers<a id='imp-observers'></a>
### 🌟 void jela::Subject::AddObserver(jela::Observer<Args... >* pObserver)<a id='imp-observers-addobserver'></a>
- Now just prints a message when Observer was already found instead of throwing an exception.
- Now uses `emplace_back()` instead of `push_back()`.

## Resources
### 🌟 jela::ResourceManager
- Storing Resources now uses much less memory.

# 3.0 Added Features<a id='added-features'></a>
## Audio
### 🌟 jela::XAudio 
`jela::XAudio` is a new Audio Service that uses XAudio2. To use this service, you need to register it to the `jela::AudioLocator`:
```C++
jela::AudioLocator::RegisterAudioService(std::make_unique<jela::XAudio>());
```
> [!NOTE]
> `jela::XAudio` only supports .wav files.

## Observers
### 🌟 bool jela::Subject::HasObserver(jela:Observer<Args...>* pObserver)
- Returns whether the Subject already has a pointer to the specified Observer.

## Resources
### 🌟 const tstring& jela::Texture::GetFileName() const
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