# Table of Contents
- 1.0 [Setup](#setup)
- 2.0 [Mathematical Coordinatesystem](#mathematical-coordinatesystem)
- 3.0 [Character Sets (Unicode)](#character-sets)
- 4.0 [Main.cpp](#main-cpp)
- 5.0 [Game class](#game-class)
	- [void Game::Initialize()](#initialize)
	- [void Game::Cleanup()](#cleanup)
	- [void Game::Tick()](#tick)
	- [void Game::Draw() const](#draw)
	- [void Game::KeyDown(int virtualKeycode)](#keydown)
	- [void Game::KeyDownThisFrame(int virtualKeycode)](#keydownthisframe)
	- [void Game::KeyUp(int virtualKeycode)](#keyup)
	- [void Game::HandleControllerInput()](#handlecontrollerinput)
	- [void Game::MouseDown(jela::MouseButtons buttonDownThisFrame, float x, float y, jela::MouseButtons allDownButtons)](#mousedown)
	- [void Game::MouseUp(jela::MouseButtons buttonDownThisFrame, float x, float y, jela::MouseButtons allDownButtons)](#mouseup)
	- [void Game::MouseDoubleClick(jela::MouseButtons buttonDownThisFrame, float x, float y, jela::MouseButtons allDownButtons)](#mousedoubleclick)
	- [void Game::MouseMove(float x, float y, jela::MouseButtons allDownButtons)](#mousemove)
	- [void Game::MouseWheelTurn(float x, float y, int turnDistance, jela::MouseButtons allDownButtons)](#mousewheelturn)

- 6.0 [Data Types](#data-types)
	- [struct jela::Point2f](#point2f)
		- [bool jela::Point2f::operator==(const jela::Point2f& rhs) const](#point2f-operator-equalequal)
		- [bool jela::Point2f::operator!=(const jela::Point2f& rhs) const](#point2f-operator-notequal)
	- [struct jela::Rectf](#rectf)
	- [struct jela::Ellipsef](#ellipsef)
	- [struct jela::Circlef](#circlef)
	- [struct jela::Vector2f](#vector2f)
		- [static float jela::Vector2f::Dot(const jela::Vector2f& first, const jela::Vector2f& second)](#dot)
		- [static float jela::Vector2f::Cross(const jela::Vector2f& first, const jela::Vector2f& second)](#cross)
		- [static float jela::Vector2f::AngleBetween(const jela::Vector2f& first, const jela::Vector2f& second)](#anglebetween)
		- [static jela::Vector2f jela::Vector2f::Reflect(const jela::Vector2f& vector, const jela::Vector2f& surfaceNormal)](#reflect)
		- [tstring jela::Vector2f::ToString(uint8_t decimalPrecision = 1) const](#tostring)
		- [float jela::Vector2f::Length() const](#length)
		- [float jela::Vector2f::SquaredLength() const](#squaredlength)
		- [jela::Vector2f jela::Vector2f::Normalized() const](#normalized)
		- [jela::Vector2f& jela::Vector2f::Normalize()](#normalize)
		- [jela::Vector2f jela::Vector2f::Orthogonal() const](#orthogonal)
		- [jela::Vector2f jela::Vector2f::operator-() const](#vector2f-operator-unary-minus)
		- [jela::Vector2f jela::Vector2f::operator+() const](#vector2f-operator-unary-plus)
		- [jela::Vector2f jela::Vector2f::operator-(const jela::Vector2f& rhs) const](#vector2f-operator-minus)
		- [jela::Vector2f jela::Vector2f::operator+(const jela::Vector2f& rhs) const](#vector2f-operator-plus)
		- [jela::Vector2f& jela::Vector2f::operator-=(const jela::Vector2f& rhs)](#vector2f-operator-minusequals)
		- [jela::Vector2f& jela::Vector2f::operator+=(const jela::Vector2f& rhs)](#vector2f-operator-plusequals)
		- [jela::Vector2f jela::Vector2f::operator*(jela::cArithmetic auto rhs) const](#vector2f-operator-mul)
		- [jela::Vector2f jela::Vector2f::operator/(jela::cArithmetic auto rhs) const](#vector2f-operator-div)
		- [jela::Vector2f& jela::Vector2f::operator*=(jela::cArithmetic auto rhs)](#vector2f-operator-mulequals)
		- [jela::Vector2f& jela::Vector2f::operator/=(jela::cArithmetic auto rhs)](#vector2f-operator-divequals)
		- [bool jela::Vector2f::operator==(const jela::Vector2f& rhs) const](#vector2f-operator-equalequal)
		- [bool jela::Vector2f::operator!=(const jela::Vector2f& rhs) const](#vector2f-operator-notequal)

	- [class jela::Geometry](#geometry)
		- [virtual void jela::Geometry::Move(float x, float y)](#geometry-move)
		- [const jela::Vector2f& jela::Geometry::GetTranslation() const](#geometry-gettranslation)
		
	- [class jela::Polygon](#polygon)
		- [bool jela::Polygon::Recreate(const std::vector\<jela::Point2f\>& points, bool closeSegment = true)](#polygon-recreate)
		- [virtual void jela::Polygon::ResetPosition()](#polygon-resetposition)
		- [virtual void jela::Polygon::Move(float x, float y)](#polygon-move)
		- [std::vector\<jela::Point2f\> jela::Polygon::GetOriginalPoints() const](#polygon-getoriginalpoints)
		- [const std::vector\<jela::Point2f\>& jela::Polygon::GetPoints() const](#polygon-getpoints)
		- [bool jela::Polygon::IsPointInside(const jela::Point2f& point) const](#polygon-ispointinside)

	- [class jela::Arc](#arc)
		- [bool jela::Arc::Recreate(float radiusX, float radiusY, float startAngle, float angle, bool closeSegment)](#arc-recreate)
		- [bool jela::Arc::RecreateByRadius(float radiusX, float radiusY, bool closeSegment)](#arc-recreatebyradius)
		- [bool jela::Arc::RecreateByAngle(float startAngle, float angle, bool closeSegment)](#arc-recreatebyangle)
		- [bool jela::Arc::Recreate(const jela::Point2f& point1, const jela::Point2f& point2, bool clockwise, bool closeSegment)](#arc-recreatebypoints)
		- [void jela::Arc::SetPosition(float centerX, float centerY)](#arc-setposition)
		- [jela::Point2f jela::Arc::GetPosition() const](#arc-getposition)
		- [const jela::Vector2f& jela::Arc::GetRadius() const](#arc-getradius)
		- [float jela::Arc::GetStartAngle() const](#arc-getstartangle)
		- [float jela::Arc::GetAngle() const](#arc-getangle)

	- [Operator Overloads](#datatypes-operator-overloads)
		- [jela::Vector2f jela::operator*(jela::cArithmetic auto lhs, jela::Vector2f rhs)](#datatypes-operator-mul)
		- [tostream& jela::operator<<(tostream& lhs, const jela::Vector2f& rhs)](#datatypes-operator-insert)
		- [jela::Point2f& jela::operator+=(jela::Point2f& lhs, const jela::Vector2f& rhs)](#datatypes-operator-plusequals)
		- [jela::Point2f jela::operator+(const jela::Point2f& lhs, const jela::Vector2f& rhs)](#datatypes-operator-plus)
		- [jela::Point2f& jela::operator-=(jela::Point2f& lhs, const jela::Vector2f& rhs)](#datatypes-operator-minusequals)
		- [jela::Point2f jela::operator-(const jela::Point2f& lhs, const jela::Vector2f& rhs)](#datatypes-operator-pointminusvec)
		- [jela::Vector2f jela::operator-(const jela::Point2f& lhs, const jela::Point2f& rhs)](#datatypes-operator-pointminuspoint)

- 7.0 [Rendering](#rendering)
	- 7.1 [Colors](#colors) 
		- [COLORREF & RGB()](#colorref)
		- [void jela::Engine::SetColor(COLORREF newColor, float opacity = 1.f)](#setcolor)
		- [void jela::Engine::SetBackGroundColor(COLORREF newColor)](#setbackgroundcolor)

	- 7.2 [Drawing](#drawing)
		- [void jela::Engine::DrawLine(const jela::Point2f& firstPoint, const jela::Point2f& secondPoint, float lineThickness = 1.f) const](#drawline)
		- [void jela::Engine::DrawVector(const jela::Point2f& origin, const jela::Vector2f& vector, float headLineLength = 30.f, float lineThickness = 1.f) const](#drawvector)
		- [void jela::Engine::DrawRectangle(const jela::Rectf& rect, float lineThickness = 1.f) const](#drawrectangle)
		- [void jela::Engine::FillRectangle(const jela::Rectf& rect) const](#fillrectangle)
		- [void jela::Engine::DrawRoundedRect(const jela::Rectf& rect, float radiusX, float radiusY, float lineThickness = 1.f) const](#drawroundedrect)
		- [void jela::Engine::FillRoundedRect(const jela::Rectf& rect, float radiusX, float radiusY) const](#fillroundedrect)
		- [void jela::Engine::DrawString(const tstring& textToDisplay, const jela::Rectf& destRect, bool showRect = false) const](#drawstring)
		- [void jela::Engine::DrawTexture(const jela::Texture* const texture, const jela::Rectf& destRect, const jela::Rectf& srcRect = {}, float opacity = 1.f) const](#drawtexture)
		- [void jela::Engine::DrawPolygon(const jela::Polygon& polygon, float lineThickness = 1.f)](#drawpolygon)
		- [void jela::Engine::FillPolygon(const jela::Polygon& polygon)](#fillpolygon)
		- [void jela::Engine::DrawArc(const jela::Arc& arc, float lineThickness = 1.f)](#drawarc)
		- [void jela::Engine::FillArc(const jela::Arc& arc)](#fillarc)
		- [void jela::Engine::DrawEllipse(const jela::Ellipsef& ellipse, float lineThickness = 1.f) const](#drawellipse)
		- [void jela::Engine::FillEllipse(const jela::Ellipsef& ellipse) const](#fillellipse)
		- [void jela::Engine::DrawCircle(const jela::Circlef& circle, float lineThickness = 1.f) const](#drawcircle)
		- [void jela::Engine::FillCircle(const jela::Circlef& circle) const](#fillcircle)

	- 7.3 [Transformations](#transformations)
		- [void jela::Engine::PushTransform()](#pushtransform)
		- [void jela::Engine::PopTransform()](#poptransform)
		- [void jela::Engine::Translate(const jela::Vector2f& translation)](#translate)
		- [void jela::Engine::Rotate(float angle, const jela::Point2f& pivotPoint)](#rotate)
		- [void jela::Engine::Scale(float xScale, float yScale, const jela::Point2f& PointToScaleFrom)](#scale)
		- [Usage Example](#transformations-usage-example)

- 8.0 [Resources](#resources)
	- 8.1 [Textures](#textures)
		- [class jela::Texture](#texture)
			- [float jela::Texture::GetWidth() const](#texture-getwidth)
			- [float jela::Texture::GetHeight() const](#texture-getheight)

	- 8.2 [Fonts](#fonts)
		- [class jela::Font](#font)
			- [std::wstring jela::Texture::GetFontName() const](#font-getfontname)

		- [class jela::TextFormat](#textformat)
			- [Enum Class jela::TextFormat::Horallignment](#horallignment)
			- [Enum Class jela::TextFormat::Vertallignment](#vertAllignment)
			- [float jela::TextFormat::GetFontSize() const](#getfontsize)

		- [void jela::Engine::SetFont(const jela::Font* const pFont)](#setfont)
		- [void jela::Engine::SetTextFormat(jela::TextFormat* const pTextFormat)](#settextformat)
		- [const jela::Font* const jela::Engine::GetCurrentFont() const](#engine-getcurrentfont)

	- 8.3 [Application Icon](#application-icon)
	- 8.4 [Resource Manager](#resource-manager)
		- [struct jela::ResourcePtr](#resourceptr)
		- [class jela::ResourceManager](#resourcemanager)
			- [void jela::ResourceManager::GetTexture(const tstring& file, jela::ResourcePtr\<jela::Texture\>& pointerToAssignTo)](#gettexture)
			- [void jela::ResourceManager::RemoveTexture(const tstring& file)](#removetexture)
			- [void jela::ResourceManager::RemoveAllTextures()](#removealltextures)
			- [void jela::ResourceManager::GetFont(const tstring& fontName, jela::ResourcePtr\<jela::Font\>& pointerToAssignTo, bool fromFile = false)](#getfont)
			- [void jela::ResourceManager::RemoveFont(const tstring& fontName)](#removefont)
			- [void jela::ResourceManager::RemoveAllFonts()](#removeallfonts)
			- [const tstring& jela::ResourceManager::GetDataPath() const](#getdatapath)
			- [const jela::Font* const jela::ResourceManager::GetCurrentFont() const](#getcurrentfont)
			- [const jela::TextFormat* const jela::ResourceManager::GetCurrentTextFormat() const](#getcurrenttextformat)
			- [void jela::ResourceManager::SetDataPath(const tstring& newPath)](#setdatapath)
			- [void jela::ResourceManager::SetCurrentFont(const jela::Font* const pFont)](#setcurrentfont)
			- [void jela::ResourceManager::SetCurrentTextFormat(jela::TextFormat* const pTextFormat)](#setcurrenttextformat)

		- [jela::Engine::ResourceMngr()](#resourcemngr)

- 9.0 [Audio](#audio)
	- 9.1 [Audio Locator](#audio-locator)
		- [class jela::AudioLocator](#audiolocator)
			- [static jela::AudioService& jela::AudioLocator::GetAudioService()](#getaudioservice)
			- [static void jela::AudioLocator::RegisterAudioService(std::unique_ptr\<jela::AudioService\>&& audioService)](#registeraudioservice)

	- 9.2 [Audio Services](#audio-services)
		- [jela::SoundID](#soundid)
		- [class jela::AudioService](#audioservice)
		- [class jela::Audio](#audio-service)
			- [virtual void jela::Audio::AddSound(const tstring& filename, jela::SoundID id) override](#addsound)
			- [virtual void jela::Audio::RemoveSound(jela::SoundID id) override](#removesound)
			- [virtual void jela::Audio::PlaySoundClip(jela::SoundID id, bool repeat) const override](#playsoundclip)
			- [virtual uint8_t jela::Audio::GetMasterVolume() const override](#getmastervolume)
			- [virtual void jela::Audio::SetMasterVolume(uint8_t newVolume) override](#setmastervolume)
			- [virtual void jela::Audio::IncrementMasterVolume() override](#incrementmastervolume)
			- [virtual void jela::Audio::DecrementMasterVolume() override](#decrementmastervolume)
			- [virtual void jela::Audio::ToggleMute() override](#togglemute)
			- [virtual void jela::Audio::PauseSound(jela::SoundID id) const override](#pausesound)
			- [virtual void jela::Audio::PauseAllSounds() const override](#pauseallsounds)
			- [virtual void jela::Audio::ResumeSound(jela::SoundID id) const override](#resumesound)
			- [virtual void jela::Audio::ResumeAllSounds() const override](#resumeallsounds)
			- [virtual void jela::Audio::StopSound(jela::SoundID id) const override](#stopsound)
			- [virtual void jela::Audio::StopAllSounds() const override](#stopallsounds)

 		- [class jela::LogAudio](#logaudio-service)
		- [class jela::NullAudio](#nullaudio-service)

- 10.0 [Input](#input)
	- 10.1 [Keyboard and Mouse Input](#keyboard-and-mouse-input)
		- [bool jela::Engine::isKeyPressed(int virtualKeycode) const](#iskeypressed)
		- [bool jela::Engine::isKeyboardActive() const](#iskeyboardactive)
		- [Enum Class jela::MouseButtons](#mousebuttons)
		- [void jela::Engine::ShowMouse(bool show)](#showmouse)

	- 10.2 [Controller Input](#controller-input)
		- [Class jela::Controller](#controller)
			- [Enum Class jela::Controller::Button](#controllerbutton)
			- [static int jela::Controller::AmountOfConnectedControllers()](#amountofcontrollersconnected)
		- [void jela::Engine::AddController()](#addcontroller)
		- [void jela::Engine::PopController()](#popcontroller)
		- [void jela::Engine::PopAllControllers()](#popallcontrollers)
		- [bool jela::Engine::IsAnyControllerButtonPressed() const](#isanycontrollerbuttonpressed)
		- [bool jela::Engine::ButtonDownThisFrame(jela::Controller::Button button, uint8_t controllerIndex) const](#buttondownthisframe)
		- [bool jela::Engine::ButtonUpThisFrame(jela::Controller::Button button, uint8_t controllerIndex) const](#buttonupthisframe)
		- [bool jela::Engine::ButtonPressed(jela::Controller::Button button, uint8_t controllerIndex)  const](#buttonpressed)
		- [void jela::Engine::VibrateController(int strengthPercentage, uint8_t controllerIndex) const](#vibratecontroller)
		- [jela::Vector2f jela::Engine::GetControllerJoystickValue(bool leftJoystick, uint8_t controllerIndex) const](#getcontrollerjoystickvalue)
		- [float jela::Engine::GetControllerTriggerValue(bool leftTrigger, uint8_t controllerIndex) const](#getcontrollertriggervalue)
		- [void jela::Engine::SetJoystickDeadzone(bool left, int percentage, uint8_t controllerIndex)](#setjoystickdeadzone)
		- [void jela::Engine::SetTriggerDeadzone(bool left, int percentage, uint8_t controllerIndex)](#settriggerdeadzone)

- 11.0 [Observers](#observers)
	- [class jela::Observer](#observer)
		- [virtual void jela::Observer::Notify(Args...  args)](#notify)
		- [virtual void jela::Observer::OnSubjectDestroy(jela::Subject<Args...>* pSubject)](#onsubjectdestroy)

	- [class jela::Subject](#subject)
		- [void jela::Subject::AddObserver(jela::Observer\<Args... \>* pObserver)](#addobserver)
		- [void jela::Subject::RemoveObserver(jela::Observer\<Args... \>* pObserver)](#removeobserver)
		- [void jela::Subject::NotifyObservers(Args...  args)](#notifyobservers)

	- [Usage Example](#observers-usage-example)

- 12.0 [Utils](#utils)
	- [enum class jela::utils::Intersections](#Intersections)
	- [float jela::utils::Distance(const jela::Point2f& p1, const jela::Point2f& p2)](#distance)
	- [bool jela::utils::IsPointInRect(const jela::Point2f& p, const jela::Rectf& r)](#ispointinrect)
	- [bool jela::utils::IsPointInCircle(const jela::Point2f& p, const jela::Circlef& c)](#ispointincircle)
	- [bool jela::utils::IsPointInEllipse(const jela::Point2f& p, const jela::Ellipsef& e)](#ispointinellipse)
	- [bool jela::utils::IsOverlapping(const jela::Point2f& point1, const jela::Point2f& point2, const jela::Circlef& c)](#isoverlapping-linecircle)
	- [bool jela::utils::IsOverlapping(const jela::Point2f& point1, const jela::Point2f& point2, const jela::Ellipsef& e)](#isoverlapping-lineellipse)
	- [bool jela::utils::IsOverlapping(const jela::Point2f& point1, const jela::Point2f& point2, const jela::Rectf& r)](#isoverlapping-linerect)
	- [bool jela::utils::IsOverlapping(const jela::Rectf& r1, const jela::Rectf& r2)](#isoverlapping-rectrect)
	- [bool jela::utils::IsOverlapping(const jela::Rectf& r, const jela::Circlef& c)](#isoverlapping-rectcircle)
	- [bool jela::utils::IsOverlapping(const jela::Circlef& c1, const jela::Circlef& c2)](#isoverlapping-circlecircle)
	- [jela::Point2f jela::utils::ClosestPointOnLine(const jela::Point2f& point, const jela::Point2f& linePointA, const jela::Point2f& linePointB)](#closestpointonline)
	- [float jela::utils::DistPointLineSegment(const jela::Point2f& point, const jela::Point2f& linePointA, const jela::Point2f& linePointB)](#distpointlinesegment)
	- [bool jela::utils::IsPointOnLineSegment(const jela::Point2f& point, const jela::Point2f& linePointA, const jela::Point2f& linePointB, float epsilon = FLT_EPSILON)](#ispointonlinesegment)
	- [jela::utils::Intersections jela::utils::IntersectEllipse(const jela::Ellipsef& e, const jela::Vector2f& line, const jela::Point2f& origin, std::pair\<jela::Point2f, jela::Point2f\>& intersections)](#intersectellipse)
	- [jela::utils::Intersections jela::utils::IntersectEllipseLineSegment(const jela::Ellipsef& e, const jela::Point2f& point1, const jela::Point2f& point2, std::pair\<jela::Point2f, jela::Point2f\>& intersections)](#intersectellipselinesegment)
	- [jela::utils::Intersections jela::utils::IntersectCircle(const jela::Circlef& circle, const jela::Vector2f& line, const jela::Point2f& origin, std::pair\<jela::Point2f, jela::Point2f\>& intersections)](#intersectcircle)
	- [jela::utils::Intersections jela::utils::IntersectCircleLineSegment(const jela::Circlef& circle, const jela::Point2f& point1, const jela::Point2f& point2, std::pair\<jela::Point2f, jela::Point2f\>& intersections)](#intersectcirclelinesegments)
	- [bool jela::utils::IntersectLines(const jela::Vector2f& l1, const jela::Point2f& origin1, const jela::Vector2f& l2, const jela::Point2f& origin2)](#intersectlines-vectors)
	- [bool jela::utils::IntersectLineSegments(const jela::Point2f& p1, const jela::Point2f& p2, const jela::Point2f& q1, const jela::Point2f& q2, float& line1Interpolation, float& line2Interpolation)](#intersectlinesegments)
	- [jela::utils::Intersections jela::utils::IntersectRectLine(const jela::Rectf& r, const jela::Point2f& p1, const jela::Point2f& p2, std::pair\<jela::Point2f, jela::Point2f\>& intersections)](#intersectrectline)

- 13.0 [Extra](#extra)
	- [void jela::Engine::UseSystemFramerate(bool enable)](#usesystemframerate)
	- [void jela::Engine::SetTitle(const tstring& newTitle)](#settitle)
	- [void jela::Engine::SetWindowDimensions(int width, int height, bool refreshWindowPos = true)](#setwindowdimensions)
	- [void jela::Engine::SetWindowScale(float scale)](#setwindowscale)
	- [void jela::Engine::SetFrameRate(int FPS)](#setframerate)
	- [jela::Rectf jela::Engine::GetWindowRect() const](#getwindowrect)
	- [float jela::Engine::GetWindowScale() const](#getwindowscale)
	- [float jela::Engine::GetDeltaTime() const](#getdeltatime)
	- [float jela::Engine::GetTotalTime() const](#gettotaltime)

- 14.0 [Known Issues](#known-issues)

# 1.0 Setup<a id='setup'></a>
After dowloading and unzipping the Source Code, you can open the folder with your favorite text editor. This will create the startup CMake project.
Here is it's structure:

``` 
JelA_Enigne root folder:

Root
|
-- CMakeLists.txt
-- CMakeSettings.json
-- .gitattributes
-- .gitignore
-- EnginePropertySheet.props
-- ReadMe.md
-- Engine
|	|
|	-- CMakeLists.txt
|	-- include
|	|	|
|	|	-- *.h
|	-- src
|		|
|		-- *.cpp
-- Game
|	|
|	-- CMakeLists.txt
|	-- Icons.rc
|	-- Main.cpp
|	-- Game.cpp
|	-- Game.h
|
-- Resources
	|
	-- WindowIcon.Ico
```

- Root folder 

	- CmakeLists.txt
	
		Here you can adjust the CPP and configuration properties such as the Unicode character set. (Though, keep in mind the engine is made with C++ 20).
	- CMakeSettings.json
		
		You can adjust this file to your liking (if you know what you're doing).
	- Engine folder
		
		THIS FOLDER SHOULD NOT BE TOUCHED.
	- Game

		- CMakeLists.txt

			Here you will add your source files to the `SOURCES` variable. Feel free to modify this file to your liking, but be sure to read the comments as they explain why each line is there. Here, you can also define `MATHEMATICAL_COORDINATESYSTEM`. More about this down below.

		- Icons.rc

			
			This file handles the reference to the .ico file and should contain following line: 
		    
			`IDI_APP_ICON ICON DISCARDABLE "../Resources/WindowIcon.ico"`.
			
			If you're not using an icon, you have to remove this file from the sources when adding the executable in the CMakeLists.txt file (it's mentioned in the CMakeLists.txt file as well).

> [!IMPORTANT]
> The Engine is developed in C++ 20. Thus, this is the minimum C++ version your project can be set in.

# 2.0 Mathematical Coordinatesystem<a id='mathematical-coordinatesystem'></a>
In the CMakeList.txt file in the Game folder you can define MATHEMATICAL_COORDINATESYSTEM. Upon download, the define is **already specified**. When defined, the Rectf struct turns its 'top' field into 'bottom' and all drawings and coordinate features of the engine are calculated from the bottom-left.

<img width="198" height="166" alt="DefaultCoordinatesytem" src="https://github.com/user-attachments/assets/ef3f2ca9-fa07-4b21-9cd6-500499c48ba3" />
<img width="198" height="166" alt="MathematicalCoordinatesytem" src="https://github.com/user-attachments/assets/b0498393-9383-481d-91c3-a018c8e901d8" />

When defined, the Rectf struct turns its 'top' field into 'bottom' and all drawings and coordinate features are calculated from the bottom-left.

```C++

// Default Coordinatesystem
namespace jela
{
	struct Rectf
	{
		Rectf() = default;
		explicit Rectf(float left, float top, float width, float height);
		explicit Rectf(const Point2f& leftTop, float width, float height);
	
		float left;
		float top;
		float width;
		float height;
	};
}
```
```C++

// Mathematical Coordinatesystem
namespace jela
{
	struct Rectf
	{
		Rectf() = default;
		explicit Rectf(float left, float bottom, float width, float height);
		explicit Rectf(const Point2f& leftBottom, float width, float height);

		float left;
		float bottom;
		float width;
		float height;
	};
}
```
No matter what coordinatesystem you choose, you'll be working in a left-handed coordinatesystem as shown in following image. This is important to know when working with e.g. Cross products.

<img width="469" height="354" alt="Handedness" src="https://github.com/user-attachments/assets/ba76c0e8-b198-479f-b485-97d89b43afce" />


> [!WARNING]
> Choose which Coordinatesystem you want to use BEFORE production starts. Switching the coordinatesystem during development is not recommended.

# 3.0 Character Sets (Unicode)<a id='character-sets'></a>
The engine makes use of Unicode, which uses wide characters  as opposed to the single-byte ASCII characters. It is highly recommended to use the tchar defines and `_T("JelA_Engine")` throughout your project to obtain a higher flexibility. Doing this ensures you can switch character sets during development (although in most cases this doesn't happen).

```C++
#ifdef _UNICODE								
	#define tchar		wchar_t
	#define tstring		std::wstring
	#define tcin		std::wcin
	#define tcout		std::wcout
	#define tstringstream	std::wstringstream
	#define tofstream	std::wofstream
	#define tifstream	std::wifstream
	#define tfstream	std::wfstream
	#define tostream	std::wostream
	#define to_tstring	std::to_wstring

	#define tregex		std::wregex
	#define tcmatch		std::wcmatch
	#define tsmatch		std::wsmatch
	#define tcsub_match	std::wcsub_match
	#define tssub_match	std::wssub_match
#else
	#define tchar		char
	#define tstring		std::string
	#define tcin		std::cin
	#define tcout		std::cout
	#define tstringstream	std::stringstream
	#define tofstream	std::ofstream
	#define tifstream	std::ifstream
	#define tfstream	std::fstream
	#define tostream	std::ostream
	#define to_tstring	std::to_string

	#define tregex		std::regex
	#define tcmatch		std::cmatch
	#define tsmatch		std::smatch
	#define tcsub_match	std::csub_match
	#define tssub_match	std::ssub_match
#endif
```
> [!Important]
> WIN32 highly supports character set flexibility. For it provides a flexible define for almost every function utilising strings or characters.
> For example:
> ```C++
> // debugapi.h
> #ifdef UNICODE
> #define OutputDebugString  OutputDebugStringW
> #else
> #define OutputDebugString  OutputDebugStringA
> #endif // !UNICODE
> ```
> Keep this in mind during development.

> [!TIP]
> If you are not familiar with Unicode or characters sets, I recommend [How Unicode Works](https://deliciousbrains.com/how-unicode-works/) as it explains the difference between single-byte ASCII and Unicode, why we use Unicode and how it works.
> Additionally, [Microsoft - Unicode Programming](https://learn.microsoft.com/en-us/cpp/text/unicode-programming-summary?view=msvc-170) shows how to use Unicode  in C++.
# 4.0 Main.cpp<a id='main-cpp'></a>
When opening the Main.cpp file, you'll notice the external `jela::Engine ENGINE` object. This is the object you will use for the majority of the engines features. Additionally, you can specify the resource path, the windows resolution, the default background color and the game's title in the `jela::Engine::Init()` function. 

```C++
#include "Engine.h"
#include "Game.h"

jela::Engine ENGINE{};

int APIENTRY _tWinMain(_In_ HINSTANCE hInstance,
    _In_opt_ HINSTANCE /*hPrevInstance*/,
    _In_ LPTSTR    /*lpCmdLine*/,
    _In_ int       /*nCmdShow*/)
{  
    bool ok = ENGINE.Init(hInstance, _T("Resources/"), 1200, 720, RGB(0,0,0), _T("Game"));
    int result{};

    if (ok) result = ENGINE.Run(std::make_unique<Game>());
    else { result = -1; }

    ENGINE.Shutdown();

    return result;
}
```
Do keep in mind it is recommended to keep the root resource folder as `Resources/`. If you really want to change this root folder, you will have to adjust the path in the Icons.rc file as well (`IDI_APP_ICON ICON DISCARDABLE "../Resources/WindowIcon.ico"`) since this references the path to the WindowIcon.
 
An alternative recommended approach is to specify a subfolder as the 'root', like this:

`Resources/CustomRootFolder/`

```
Recources
|
-- WindowIcon.ico
|
-- CustomRootFolder/
	|
	-- *.png
	-- *.jpg
	-- *.mp3
	-- *.wav
	-- *.otf
	-- *.ttf
```

# 5.0 Game Class<a id='game-class'></a>
The engine owns and handles an object of the Game class. This class is the start of the update and render loop. You are allowed to extend the class to your liking, but no initial lines of code should be removed.
Let's go over its member functions:

### Management
<a id='initialize'></a>
- ### 🌟 void Game::Initialize()
The Initialize function gets called immediately when `jela::Engine::Run()` starts, but before the window gets shown and before the game loop starts.
Use this function to initialize objects and to set application specific values (FPS, Vsync, window scale, window size , window title, ...).
<a id='cleanup'></a>
- ### 🌟 void Game::Cleanup()
The Cleanup function get called as first when the ENGINE object gets destroyed (so when the application stops).
Use this function to destroy objects that need manual memory management.

---
<a id='tick'></a>
### Game Loop
- ### 🌟 void Game::Tick()

The Tick function gets called every frame, right after the controller input is processed.
Use this function to update your objects. When framerate independant movement is required, use `ENGINE.GetDeltaTime()` to scale speeds and velocities to real time. 
```C++
void Game::Tick()
{
	m_XPosition += m_Speed * ENGINE.GetDeltaTime();
}
```
<a id='draw'></a>
- ### 🌟 void Game::Draw() const
The Draw function gets called every frame, right after the Tick function is called.
Use the provided Draw functions in here to render primitives, textures and strings to a Bitmap rendertarget. This Bitmap then gets rendered to the window rendertarget in the middle of the window (visible when stretching the window).

For every Draw call, you can apply a transformation by using the `jela::Engine::PushTransform()`, `jela::Engine::PopTransform()`, `jela::Engine::Translate()`, `jela::Engine::Rotate()` and `jela::Engine::Scale()` functions.
For every DrawString call, you can specify a Font and TextFormat by using `jela::Engine::SetFont()` and `jela::Engine::SetTextFormat()`. View [Resources](#resources) for more information about this.
	
For more information about rendering, view [Rendering](#rendering).

```C++
void Game::Draw()
{
	jela::Point2f point1 {20.f, 50.f};
	jela::Point2f point2 {20.f, 100.f};
	jela::Point2f point3 {20.f, 100.f};
	float lineThickness{3.f};

	ENGINE.PushTransform();
	{
		ENGINE.Translate(0.f, 20.f); // x, y
		ENGINE.DrawLine(point1, point2, lineThickness);
		
		ENGINE.PushTransform();
		{
			ENGINE.Rotate(30.f, point1); // angle, pivot point
			ENGINE.DrawLine(point1, point3, lineThickness);
		}
		ENGINE.PopTransform();
	}
	ENGINE.PopTransform();

	ENGINE.DrawLine(point1, point3, lineThickness);
}
```
---
### Keyboard Input
<a id='keydown'></a>
- ### 🌟 void Game::KeyDown(int virtualKeycode)
The KeyDown function gets called when a key on the keyboard is held down.
This function has a small delay after the first call has been made. After that, auto-repeat will be activated. (This is the exact same keyboard behaviour you're generally used to.)

>[!TIP]	
> In games you mostly want an immediate response when holding a key down. In this case, use [`jela::Engine::IsKeyPressed()`](#iskeypressed) throughout your code instead.
<a id='keydownthisframe'></a>
- ### 🌟 void Game::KeyDownThisFrame(int virtualKeycode)
The KeyDownThisFrame function gets called once, when a key on the keyboard is held down.
<a id='keyup'></a>
- ### 🌟 void Game::KeyUp(int virtualKeycode)
The KeyUp function gets called once, when a key on the keyboard is released.

> [!NOTE]	
> The Key functions pass a virtual Keycode that represents the key that is pressed. Numbers and letters from '0' to '9' and 'A' to 'Z' are represented by their ASCII values.
> For example: `if(virtualKeycode == _T('B')`. Don't use lower caps, because those have different ASCII values.
> Other keys are checked with their virtual Keycode defines.
> For example: `if(virtualKeycode == VK_MENU)`. VK_MENU represents the 'Alt' key.
>	
> Click here for more information: [Microsoft - Keyboard Input](https://learn.microsoft.com/en-us/windows/win32/learnwin32/keyboard-input).

---
### Controllers
<a id='handlecontrollerinput'></a>
- ### 🌟 void Game::HandleControllerInput()
The HandleControllerInput function doesn't get called if [`jela::Engine::IsKeyboardActive()`](#iskeyboardactive) return `true`. If it returns `false`, HandleControllerInput gets called every frame, right before the Draw and Tick function.
Use the provided Controller functions [`jela::Engine::ButtonDownThisFrame()`](#buttondownthisframe)  and [`jela::Engine::ButtonUpThisFrame()`](#buttonupthisframe) in here to check whether a button on a specific controller is pressed.

```C++
void Game::HandleControllerInput()
{
	if (ENGINE.ButtonDownThisFrame(Controller::Button::A, 0))
		OutputDebugStrong(_T("Button A was down this frame on controller with index 0"));
}
```

For a full explanation on how to use controller features, refer to [Controller Input](#controller-input).

---
### Mouse Input
<a id='mousedown'></a>
- ### 🌟 void Game::MouseDown(jela::MouseButtons buttonDownThisFrame, float x, float y, jela::MouseButtons allDownButtons)
The MouseDown function is called once when the left, right or middle button is down. It passes the current x- and y-coordinates of the cursor originating from the game's origin. The `allDownbuttons` argument contains all the extra buttons that were down upon call.
```C++
void Game::MouseDown(jela::MouseButtons buttonDownThisFrame, float x, float y, jela::MouseButtons allDownButtons)
{
	if(buttonDownThisFrame == jela::MouseButtons::Left && allDownButtons == jela::MouseButtons::Right)
		OutputDebugString(_T("Function called when Left was pressed. Right was down when this happened.\n"));
}
```
For a full explanation on how to use Mouse features, refer to [Keyboard and Mouse Input](#keyboard-and-mouses-input).
<a id='mouseup'></a>
- ### 🌟 void Game::MouseUp(jela::MouseButtons buttonDownThisFrame, float x, float y, jela::MouseButtons allDownButtons)
The MouseUp function is called once when the left, right or middle button is released. It passes the current x- and y-coordinates of the cursor originating from the game's origin. The `allDownbuttons` argument contains all the extra buttons that were down upon call.
```C++
void Game::MouseUp(jela::MouseButtons buttonDownThisFrame, float x, float y, jela::MouseButtons allDownButtons)
{
	if(buttonDownThisFrame == jela::MouseButtons::Left && allDownButtons == jela::MouseButtons::Right)
		OutputDebugString(_T("Function called when Left was released. Right was down when this happened.\n"));
}
```
For a full explanation on how to use Mouse features, refer to [Keyboard and Mouse Input](#keyboard-and-mouses-input).
<a id='mousedoubleclick'></a>
- ### 🌟 void Game::MouseDoubleClick(jela::MouseButtons buttonDownThisFrame, float x, float y, jela::MouseButtons allDownButtons)
The MouseDoubleClick function is called once when the left, right or middle button finished a double-click sequence. It passes the current x- and y-coordinates of the cursor originating from the game's origin. The `allDownbuttons` argument contains all the extra buttons that were down upon call.
```C++
void Game::MouseDoubleClick(jela::MouseButtons buttonDownThisFrame, float x, float y, jela::MouseButtons allDownButtons)
{
	if(buttonDownThisFrame == jela::MouseButtons::Left && allDownButtons == jela::MouseButtons::Right)
		OutputDebugString(_T("Function called when a double-click with the Left button occurred. Right was down when this happened.\n"));
}
```
For a full explanation on how to use Mouse features, refer to [Keyboard and Mouse Input](#keyboard-and-mouses-input).
<a id='mousemove'></a>
- ### 🌟 void Game::MouseMove(float x, float y, jela::MouseButtons allDownButtons)
The MouseMove function is called every time the mouse moves over the window. It passes the current x- and y-coordinates of the cursor originating from the game's origin. The `allDownbuttons` argument contains all the extra buttons that were down upon call.
```C++
void Game::MouseMove(float x, float y, jela::MouseButtons allDownButtons)
{
	if(allDownButtons == jela::MouseButtons::Left && allDownButtons == jela::MouseButtons::Right)
		OutputDebugString(_T("Both Left and Right button were down when the mouse was moved.\n"));
}
```

For a full explanation on how to use Mouse features, refer to [Keyboard and Mouse Input](#keyboard-and-mouses-input).
<a id='mousewheelturn'></a>
- ### 🌟 void Game::MouseWheelTurn(float x, float y, int turnDistance, jela::MouseButtons allDownButtons)
The MouseWheelTurn function is called every time the mouse wheel turns when the cursor is located in the game window. It passes the current x- and y-coordinates of the cursor originating from the game's origin. It also passes the turndistance of the wheel indicating how much the wheel has turned and in which direction. The `allDownbuttons` argument contains all the extra buttons that were down upon call.
```C++
void Game::MouseWheelTurn(float x, float y, int turnDistance, jela::MouseButtons allDownButtons)
{
	if(allDownButtons == jela::MouseButtons::Left && allDownButtons == jela::MouseButtons::Right)
		OutputDebugString((_T("The accumulated turndistance this frame:") + to_tstring(turnDistance)).c_str());
}
```
View [Microsoft - MouseWheelTurn](https://learn.microsoft.com/en-us/windows/win32/inputdev/wm-mousewheel) for more info on turndistance.
For a full explanation on how to use Mouse features, refer to [Keyboard and Mouse Input](#keyboard-and-mouses-input).


> [!NOTE]
> The coordinates passed through the Mouse functions are based on the used coordinatesystem as described in [Mathematical Coordinatesystem](#mathematical-coordinatesystem)
---
> [!CAUTION]
> Don't perform any main game logic or calculations in the Input functions, since these are being handled in the WIN32 message loop, which runs seperately from the main update loop.

# 6.0 Data Types<a id='data-types'></a>
<a id='point2f'></a>
- ### 🌟 struct jela::Point2f
	Constructors:
	```C++
	jela::Point2f();
	explicit jela::Point2f(float x, float y);
	```
	Represents a point owning a x- and y-coordinate.
<a id='point2f-operator-equalequal'></a>
	- ### 🌟 bool jela::Point2f::operator==(const jela::Point2f& rhs) const
	Returns `true` when the x and y components of the right-hand-side Point2f are respectively equal to the left-hand-side Point2f.
	
	Usage:
	```C++
	jela::Point2f point1 {3.f, 4.f};
	jela::Point2f point2 {3.f, 5.f};
	jela::Point2f point3 {3.f, 4.f};
	
	bool p1EqualToP2 = point1 == point2; // false
	bool p1EqualToP3 = point1 == point3; // true
	```
	- ### 🌟 bool jela::Point2f::operator!=(const jela::Point2f& rhs) const<a id='point2f-operator-notequal'></a>
	Returns `true` when the x and y components of the right-hand-side Point2f are not respectively equal to the left-hand-side Point2f.
	
	Usage:
	```C++
	jela::Point2f point1 {3.f, 4.f};
	jela::Point2f point2 {3.f, 5.f};
	jela::Point2f point3 {3.f, 4.f};
	
	bool p1NotEqualToP2 = point1 != point2; // true
	bool p1NotEqualToP3 = point1 != point3; // false
	```
<a id='rectf'></a>
- ### 🌟 struct jela::Rectf
Constructors:
```C++
jela::Rectf();

#ifdef MATHEMATICAL_COORDINATESYSTEM
	explicit jela::Rectf(float left, float bottom, float width, float height);
	explicit jela::Rectf(const jela::Point2f& leftBottom, float width, float height);	
#else
	explicit jela::Rectf(float left, float top, float width, float height);
	explicit jela::Rectf(const jela::Point2f& leftTop, float width, float height);
#endif // MATHEMATICAL_COORDINATESYSTEM
```
Represents a rectangle owning a x- and y-coordinate known as `left` and `top` or `left` and `bottom`, based on the [coordinate system](#mathematical-coordinatesystem), and owning a width and height.

<a id='ellipsef'></a>
- ### 🌟 struct jela::Ellipsef
Constructors:
```C++
jela::Ellipsef() = default;
explicit jela::Ellipsef(float xCenter, float yCenter, float xRadius, float yRadius);
explicit jela::Ellipsef(const jela::Point2f& center, float xRadius, float yRadius);
```
Represents an ellipse based on a center point utilising a x-axis radius and a y-axis radius.

<a id='circlef'></a>
- ### 🌟 struct jela::Circlef
Constructors:
```C++
jela::Circlef() = default;
explicit jela::Circlef(float xCenter, float yCenter, float radius);
explicit jela::Circlef(const jela::Point2f& center, float radius);
```
Represents a circle based on a center point utilising a singular, 360 degrees radius.

---
<a id='vector2f'></a>
- ### 🌟 struct jela::Vector2f
	Constructors:
	```C++
	jela::Vector2f() = default;
	jela::Vector2f(float x, float y);
	jela::Vector2f(const jela::Point2f& endPoint);
	
	// Calculates the vector between the start- and endpoint. Note that the origin information is lost
	jela::Vector2f(const jela::Point2f& startPoint, const jela::Point2f& endPoint); 
	```
	Represents a vector by its x- and y-components.
	- ### 🌟 static float jela::Vector2f::Dot(const jela::Vector2f& first, const jela::Vector2f& second)<a id='dot'></a>
	Returns the result of the Dot product of the two vectors. If the vectors are perpendicular, the result is equal to 0. If the two vectors lay in the same direction, the result is simply the product of their lengths.
	- ### 🌟 static float jela::Vector2f::Cross(const jela::Vector2f& first, const jela::Vector2f& second)<a id='cross'></a>
	Returns the result of the 2D Cross product of the two vectors. The result is equal to the area of the parallellogram formed by the two vectors. The result is also equal to the magnitude of the vector that would result in 3D. If the result is equal to 0, the two vectors are parallel.
	
	![cross-product-area](https://github.com/user-attachments/assets/9fded3df-9698-451d-801d-4f88028fd2fe)  
	The result of a Cross product is signed because of the resulted 3D vectors direction. Since we are using a left handed coordinate, these are the expected signs:
	```
	Default Coordinatesystem:
		Counter Clockwise: -
		Clockwise:  +
	Mathemathical Coordinatesystem:
 		Counter Clockwise: +
 		Clockwise:  -
	```
	
	<img width="469" height="354" alt="Handedness" src="https://github.com/user-attachments/assets/ba76c0e8-b198-479f-b485-97d89b43afce" />
	
	For example, crossing the x-axis with the y-axis results in the positive z-axis. Crossing the y-axis with the x-axis would result in the negative z-axis.
	- ### 🌟 static float jela::Vector2f::AngleBetween(const jela::Vector2f& first, const jela::Vector2f& second)<a id='anglebetween'></a>
	Returns the angle between the two specified vectors. The angle can range from -180 to 180 degrees, positive being counter clockwise and negative being clockwise.

	- ### 🌟 static jela::Vector2f jela::Vector2f::Reflect(const jela::Vector2f& vector, const jela::Vector2f& surfaceNormal)<a id='reflect'></a>
	Returns a reflected version of the specified vector over the surface normal.
	
	```C++
	static const jela::Vector2f vec1{ 200.f, -100.f };
	static const jela::Vector2f normal{ 0.f,100.f };
	static const jela::Vector2f reflect{ jela::Vector2f::Reflect(vec1,normal) };
	static const jela::Point2f origin{ 400.f, 300.f };
	
	static const float arrowheadLineLength{ 30.f };
	static const float lineThickness{ 2.f };

	ENGINE.SetColor(RGB(255, 255, 255)); // White
	ENGINE.DrawVector(origin - vec1, vec1, arrowheadLineLength, lineThickness); // Original vector

	ENGINE.SetColor(RGB(255, 0, 0)); // Red
	ENGINE.DrawVector(origin, normal, arrowheadLineLength, lineThickness); // Normal

	ENGINE.SetColor(RGB(0, 255, 0)); // Green
	ENGINE.DrawVector(origin, reflect, arrowheadLineLength, lineThickness); // Reflected vector

	ENGINE.SetColor(RGB(255, 255, 255)); // White
	ENGINE.DrawLine(0.f, origin.y, ENGINE.GetWindowRect().width, origin.y, lineThickness); // Floor
	```
	<img width="434" height="160" alt="Screenshot 2025-08-15 221621" src="https://github.com/user-attachments/assets/2c7516e2-c87e-48fa-980e-ae7d8732db7e" />

	- ### 🌟 tstring jela::Vector2f::ToString(uint8_t decimalPrecision = 1) const<a id='tostring'></a>
	Formats the data of the vector into a string structure `( x, y )` and returns the string. `decimalPrecision` speciefies how many decimal numbers after the comma should be visible.
	```C++
	static const jela::Vector2f vec1{ 200.f, -100.f };
	static const jela::Point2f origin{ 400.f, 300.f };

	ENGINE.DrawString(vec1.ToString(), origin, 300.f);
	```	
	<img width="112" height="33" alt="Screenshot 2025-08-16 155918" src="https://github.com/user-attachments/assets/e6140740-3f2f-4b33-8f00-bdcd7c1dd5da" />
	
	```C++
	ENGINE.DrawString(vec1.ToString(0), origin, 300.f);
	```	
	<img width="113" height="32" alt="Screenshot 2025-08-16 160056" src="https://github.com/user-attachments/assets/7bb77c71-5aa5-46cf-9c67-8675f3786f99" />
	
	```C++
	ENGINE.DrawString(vec1.ToString(5), origin, 300.f);
	```
	<img width="190" height="36" alt="Screenshot 2025-08-16 160129" src="https://github.com/user-attachments/assets/c40ec3f3-a295-4725-8b38-b511d96c6a09" />
	
	- ### 🌟 float jela::Vector2f::Length() const<a id='length'></a>
	Returns the magnitude of the vector. This function uses `sqrtf()` inside which is a heavy operation. When e.g. comparing magnitudes, it is recommended using [`jela::Vector2f::SquaredLength()`](#squaredlength) instead.

	- ### 🌟 float jela::Vector2f::SquaredLength() const<a id='squaredlength'></a>
	Returns the squared magnitude of the vector. Use this when you want to avoid the heavy `sqrtf()` call for e.g. comparing magnitudes.

	- ### 🌟 jela::Vector2f jela::Vector2f::Normalized() const<a id='normalized'></a>
	Returns a normalized version (magnitude == 1) of the vector. This does not modify the data of the original vector.
	Can be heavy since it calls [`jela::Vector2f::Length()`](#length) to calculate the normalized components.

	- ### 🌟 jela::Vector2f& jela::Vector2f::Normalize()<a id='normalize'></a>
	Normalizes the vector (magnitude == 1) and returns the result. This modifies the data of the vector.
	Can be heavy since it calls [`jela::Vector2f::Length()`](#length) to calculate the normalized components.
	
	- ### 🌟 jela::Vector2f jela::Vector2f::Orthogonal() const<a id='orthogonal'></a>
	Returns an orthogonal version of the vector by creating vector `{-y, x}`.
	```C++
	static const jela::Vector2f vec1{ 200.f, -100.f };
	static const jela::Vector2f orthogonal{ vec1.Orthogonal()};
	static const jela::Point2f origin{ 400.f, 300.f };
	
	static const float arrowheadLineLength{ 30.f };
	static const float lineThickness{ 2.f };

	ENGINE.SetColor(RGB(255, 255, 255)); // White
	ENGINE.DrawVector(origin, vec1, arrowheadLineLength, lineThickness); // Original Vector
	ENGINE.DrawString(vec1.ToString(), origin + vec1, 300.f);

	ENGINE.SetColor(RGB(0, 255, 0)); // Green
	ENGINE.DrawVector(origin, orthogonal, arrowheadLineLength, lineThickness); // Orthogona vector
	ENGINE.DrawString(orthogonal.ToString(), origin + orthogonal, 300.f);
	```
	<img width="374" height="363" alt="Screenshot 2025-08-16 155037" src="https://github.com/user-attachments/assets/7c78f809-6360-4336-a8ba-404786ba3ac0" />

	- ### 🌟 jela::Vector2f jela::Vector2f::operator-() const<a id='vector2f-operator-unary-minus'></a>
	Takes the opposite of the components of the vector and returns a copy.
	```C++
	jela::Vector2f vector1{ 200.f, 300.f};
	jela::Vector2f oppositeVector{ -vector1 }; // (-200.f, -300.f)
	```
	- ### 🌟 jela::Vector2f jela::Vector2f::operator+() const<a id='vector2f-operator-unary-plus'></a>
	Returns a copy of the vector.
	```C++
	jela::Vector2f vector1{ 200.f, 300.f};
	jela::Vector2f vector2{ +vector1 }; // (200.f, 300.f)
	```
	- ### 🌟 jela::Vector2f jela::Vector2f::operator-(const jela::Vector2f& rhs) const<a id='vector2f-operator-minus'></a>
	Subtracts the components of the right-hand-side vector off of the components of the left-hand-side vector, respectively, and returns a copy.
	```C++
	jela::Vector2f vector1{ 200.f, 300.f};
	jela::Vector2f vector2{ 50.f, 50.f};
	jela::Vector2f result{ vector1 - vector2 }; // (150.f, 250.f)
	```
	- ### 🌟 jela::Vector2f jela::Vector2f::operator+(const jela::Vector2f& rhs) const<a id='vector2f-operator-plus'></a>
	Adds the components of the right-hand-side vector to the components of the left-hand-side vector, respectively, and returns a copy.
	```C++
	jela::Vector2f vector1{ 200.f, 300.f};
	jela::Vector2f vector2{ 50.f, 50.f};
	jela::Vector2f result{ vector1 + vector2 }; // (250.f, 350.f)
	```
	- ### 🌟 jela::Vector2f& jela::Vector2f::operator-=(const jela::Vector2f& rhs)<a id='vector2f-operator-minusequals'></a>
	Subtracts the components of the right-hand-side vector off of the components of the left-hand-side vector, respectively, by modifying the left-hand-side vector.
	```C++
	jela::Vector2f vector1{ 200.f, 300.f};
	jela::Vector2f vector2{ 50.f, 50.f};
	vector1 -= vector2; // vector1 => (150.f, 250.f)
	```
	- ### 🌟 jela::Vector2f& jela::Vector2f::operator+=(const jela::Vector2f& rhs)<a id='vector2f-operator-plusequals'></a>
	Adds the components of the right-hand-side vector to the components of the left-hand-side vector, respectively, by modifying the left-hand-side vector.
	```C++
	jela::Vector2f vector1{ 200.f, 300.f};
	jela::Vector2f vector2{ 50.f, 50.f};
	vector1 += vector2; // vector1 => (250.f, 350.f)
	```

	- ### 🌟 jela::Vector2f jela::Vector2f::operator*(jela::cArithmetic auto rhs) const<a id='vector2f-operator-mul'></a>
	Multiplies the components of the vector with the specified Arithmetic argument (int, float, ...) and returns a copy.
	```C++
	jela::Vector2f vector1{ 2.f, 3.f};
	jela::Vector2f result{ vector1 * 4.0 }; // (8.f, 12.f)
	```

	- ### 🌟 jela::Vector2f jela::Vector2f::operator/(jela::cArithmetic auto rhs) const<a id='vector2f-operator-div'></a>
	Divides the components of the vector with the specified Arithmetic argument (int, float, ...) and returns a copy.
	```C++
	jela::Vector2f vector1{ 2.f, 3.f};
	jela::Vector2f result{ vector1 / 4.0 }; // (0.5f, 0.75f)
	```

	- ### 🌟 jela::Vector2f& jela::Vector2f::operator*=(jela::cArithmetic auto rhs)<a id='vector2f-operator-mulequals'></a>
	Multiplies the components of the vector with the specified Arithmetic argument (int, float, ...) by modifying the data of the vector and returns the result.
	```C++
	jela::Vector2f vector1{ 2.f, 3.f};
	vector1 *= 3; // vector1 => (6.f, 9.f)
	```

	- ### 🌟 jela::Vector2f& jela::Vector2f::operator/=(jela::cArithmetic auto rhs)<a id='vector2f-operator-divequals'></a>
	Divides the components of the vector with the specified Arithmetic argument (int, float, ...) by modifying the data of the vector and returns the result.
	```C++
	jela::Vector2f vector1{ 2.f, 3.f};
	vector1 /= 4; // vector1 => (0.5f, 0.75f)
	```

	- ### 🌟 bool jela::Vector2f::operator==(const jela::Vector2f& rhs) const<a id='vector2f-operator-equalequal'></a>
	Returns `true` when the x and y components of the right-hand-side vector are respectively equal to the left-hand-side vector.
	
	```C++
	jela::Vector2f vec1 {3.f, 4.f};
	jela::Vector2f vec2 {3.f, 5.f};
	jela::Vector2f vec3 {3.f, 4.f};
	
	bool v1EqualToV2 = vec1 == vec2; // false
	bool v1EqualToV3 = vec1 == vec3; // true
	```

	- ### 🌟 bool jela::Vector2f::operator!=(const jela::Vector2f& rhs) const<a id='vector2f-operator-notequal'></a>
	Returns `true` when the x and y components of the right-hand-side vector are not respectively equal to the left-hand-side vector.
	
	```C++
	jela::Vector2f vec1 {3.f, 4.f};
	jela::Vector2f vec2 {3.f, 5.f};
	jela::Vector2f vec3 {3.f, 4.f};
	
	bool v1NotEqualToV2 = vec1 != vec2; // true
	bool v1NotEqualToV3 = vec1 != vec3; // false
	```
---
- ### 🌟 class jela::Geometry<a id='geometry'></a>
	Represents a form of geometry like polygons affected by a certain translation. This class is used as the abstract base class for the provided [`jela::Polygon`](#polygon) and [`jela::Arc`](#arc) classes. In general cases, you're not supposed to inherit from this, but for creative purposes, I chose to leave this class visible to the public.
	- ### 🌟 virtual void jela::Geometry::Move(float x, float y)<a id='geometry-move'></a>
	```C++
	// All overloads
	virtual void jela::Geometry::Move(float x, float y);
	virtual void jela::Geometry::Move(const jela::Vector2f& translation);
	```
	Adds the specified translation to the total translation.
	- ### 🌟 const jela::Vector2f& jela::Geometry::GetTranslation() const<a id='geometry-gettranslation'></a>
	Returns the total translation by which the Geometry has moved.
---
- ### 🌟 class jela::Polygon<a id='polygon'></a>
	Constructors:
	```C++
	jela::Polygon(const std::vector<jela::Point2f>& points, bool closeSegment = true);
	```
	Represents a polygon made from points. Provide a vector of points to create a Polygon. `closeSegment` determines whether the last Point should connect to the first Point. Polygon is derived from [`jela::Geometry`](#geometry).
	Creating a Geometry object (Polygon) is a heavy operation. Don't create your objects in your hot code path.
	Upon creation, there's no added translation to the points.
	- ### 🌟 bool jela::Polygon::Recreate(const std::vector\<jela::Point2f\>& points, bool closeSegment = true)<a id='polygon-recreate'></a>
	Recreates the entire base Geometry object, based on a new specified vector of points and returns whether creation was succesful. `closeSegment` determines whether the last Point should connect to the first Point. 
	The Polygon keeps its previous translation. Use [`jela::Polygon::ResetPosition()`](#polygon-resetposition) to reset the translation.
	Recreating the object is a heavy operation. Don't use this in your hot code path.

	- ### 🌟 virtual void jela::Polygon::ResetPosition()<a id='polygon-resetposition'></a>
	Resets the translation of the object. Points will have there original position upon creation.

	- ### 🌟 virtual void jela::Polygon::Move(float x, float y)<a id='polygon-move'></a>
	```C++
	// All overloads
	virtual void jela::Polygon::Move(float x, float y);
	virtual void jela::Polygon::Move(const jela::Vector2f& translation);
	```
	Translates the object by adding the specified translation to the total translation and to the points of the polygon.
	- ### 🌟 std::vector\<jela::Point2f\> jela::Polygon::GetOriginalPoints() const<a id='polygon-getoriginalpoints'></a>
	Returns a vector of points without the translation. This function creates and returns a **copy** of a vector of points.
	- ### 🌟 const std::vector\<jela::Point2f\>& jela::Polygon::GetPoints() const<a id='polygon-getpoints'></a>
	Returns a const reference vector of the translated points of the polygon.
	- ### 🌟 bool jela::Polygon::IsPointInside(const jela::Point2f& point) const<a id='polygon-ispointinside'></a>
	Returns whether the specified point lies inside the polygon.
---
- ### 🌟 class jela::Arc<a id='arc'></a>
	Constructors:
	```C++
	jela::Arc(float centerX, float centerY, float radiusX, float radiusY, float startAngle, float angle, bool closeSegment);
	jela::Arc(const jela::Point2f& center, float radiusX, float radiusY, float startAngle, float angle, bool closeSegment);
	jela::Arc(const jela::Point2f& point1, const jela::Point2f& point2, bool clockwise, bool closeSegment);
	```
	Represents an arc formed around a centerpoint utilizing a x and y radius. In genereal, you'll need to provide a startangle and the angle that the arc will be visible in. Or create an arc by specifying the 2 end points and which way it should rotate. `closeSegment` determines whether the start- and endpoint should be connected to the center. Arc is derived from [`jela::Geometry`](#geometry).
	Creating a Geometry object (Arc) is a heavy operation. Don't create your objects in your hot code path.
	- ### 🌟 bool jela::Arc::Recreate(float radiusX, float radiusY, float startAngle, float angle, bool closeSegment)<a id='arc-recreate'></a>
	Recreates the entire base Geometry object, based on new specified radii and angles and returns whether creation was succesful. `closeSegment` determines whether the start- and endpoint should be connected to the center.
	The Arc keeps its previous center point (or translation). Use [`jela::Arc::SetPosition()`](#arc-setposition) to reset the translation.
	Recreating the object is a heavy operation. Don't use this in your hot code path.

	- ### 🌟 bool jela::Arc::RecreateByRadius(float radiusX, float radiusY, bool closeSegment)<a id='arc-recreatebyradius'></a>
	Recreates the entire base Geometry object, based on new specified radii and returns whether creation was succesful. `closeSegment` determines whether the start- and endpoint should be connected to the center.
	The Arc keeps its previous center point (or translation). Use [`jela::Arc::SetPosition()`](#arc-setposition) to reset the translation.
	Recreating the object is a heavy operation. Don't use this in your hot code path.
	- ### 🌟 bool jela::Arc::RecreateByAngle(float startAngle, float angle, bool closeSegment)<a id='arc-recreatebyangle'></a>
	Recreates the entire base Geometry object, based on new specified angles and returns whether creation was succesful. `closeSegment` determines whether the start- and endpoint should be connected to the center.
	The Arc keeps its previous center point (or translation). Use [`jela::Arc::SetPosition()`](#arc-setposition) to reset the translation.
	Recreating the object is a heavy operation. Don't use this in your hot code path.
	- ### 🌟 bool jela::Arc::Recreate(const jela::Point2f& point1, const jela::Point2f& point2, bool clockwise, bool closeSegment)<a id='arc-recreatebypoints'></a>
	Recreates the entire base Geometry object, by connecting the specified start- and endpoint and returns whether creation was succesful. `clockwise` determines whether the arc should turn clockwise or counter clockwise from the first point to the second point. `closeSegment` determines whether the start- and endpoint should be connected to the center.
	The Arc keeps its previous center point (or translation). Use [`jela::Arc::SetPosition()`](#arc-setposition) to reset the translation.
	Recreating the object is a heavy operation. Don't use this in your hot code path.
	```C++
	m_Arc.Recreate(m_Point1, m_Point2, true, false); // Don't use in hot code path.

	ENGINE.DrawArc(m_Arc);
	ENGINE.FillEllipse(m_Point1, 3.f, 3.f);
	ENGINE.FillEllipse(m_Point2, 3.f, 3.f);
	```
	<img width="112" height="127" alt="Screenshot 2025-08-17 220106" src="https://github.com/user-attachments/assets/fe403efc-65b6-470e-bd58-8ca654beffb6" />

	```C++
	m_Arc.Recreate(m_Point1, m_Point2, false, false); // Don't use in hot code path.

	ENGINE.DrawArc(m_Arc);
	ENGINE.FillEllipse(m_Point1, 3.f, 3.f);
	ENGINE.FillEllipse(m_Point2, 3.f, 3.f);
	```
	<img width="106" height="126" alt="Screenshot 2025-08-17 220402" src="https://github.com/user-attachments/assets/03ad871b-51b8-4722-a7c2-acdd4244cee2" />

	- ### 🌟 void jela::Arc::SetPosition(float centerX, float centerY)<a id='arc-setposition'></a>
	```C++
	// All overloads
	void jela::Arc::SetPosition(const jela::Point2f& center);
	void jela::Arc::SetPosition(float centerX, float centerY);
	```
	Sets the center point the arc is rotating around, which is equal to the Geometry's translation.
	- ### 🌟 jela::Point2f jela::Arc::GetPosition() const<a id='arc-getposition'></a>
	Returns the center point the arc is rotating around, which is equal to the Geometry's translation.
	- ### 🌟 const jela::Vector2f& jela::Arc::GetRadius() const<a id='arc-getradius'></a>
	Returns the x and y radius, wrapped in a `jela::Vector2f` object.
	- ### 🌟 float jela::Arc::GetStartAngle() const<a id='arc-getstartangle'></a>
	Returns the angle where the arc starts at. A positive angle is counter clockwise.
	- ### 🌟 float jela::Arc::GetAngle() const<a id='arc-getangle'></a>
	Returns the angle the arc is visible for. A positive angle is counter clockwise.
---
- ### 🌟 Operator Overloads<a id='datatypes-operator-overloads'></a>
	Below you can find some operator overloads combining different data types:
	- ### 🌟 jela::Vector2f jela::operator*(jela::cArithmetic auto lhs, jela::Vector2f rhs)<a id='datatypes-operator-mul'></a>
	Multiplies the components of the right-hand-side vector with the specified Arithmetic argument (int, float, ...) and returns a copy.
	```C++
	jela::Vector2f vector1{ 2.f, 3.f };
	jela::Vector2f result{ 4.0 * vector1 }; // (8.f, 12.f)
	```
	- ### 🌟 tostream& jela::operator<<(tostream& lhs, const jela::Vector2f& rhs)<a id='datatypes-operator-insert'></a>
	Inserts the vector as a string to the output stream and returns that output strream.
	```C++
	jela::Vector2f vector1{1,f, 1.f};

	tstringstream outputStream{};
	outputStream << _T("Vector 1 => ") << v1;
	
	OutputDebugString(outputStream.str().c_str()); // Vector 1 => ( 1.0, 1.0 )
	```
	Of course, if you want a specific decimal precision, you can still use to provided jela::Vector2f::ToString() function.
	```C++
	jela::Vector2f vector1{1,f, 1.f};

	tstringstream outputStream{};
	outputStream << _T("Vector 1 => ") << v1.ToString(3);
	
	OutputDebugString(outputStream.str().c_str()); // Vector 1 => ( 1.000, 1.000 )
	```

	- ### 🌟 jela::Point2f& jela::operator+=(jela::Point2f& lhs, const jela::Vector2f& rhs)<a id='datatypes-operator-plusequals'></a>
	Adds the components of the right-hand-side vector to the components of the left-hand-side point, respectively, by modifying the left-hand-side point.
	```C++
	jela::Point2f point{ 200.f, 300.f};
	jela::Vector2f vector{ 50.f, 50.f};
	point += vector; // point => (250.f, 350.f)
	```
	- ### 🌟 jela::Point2f jela::operator+(const jela::Point2f& lhs, const jela::Vector2f& rhs)<a id='datatypes-operator-plus'></a>
	Adds the components of the right-hand-side vector to the components of the left-hand-side point, respectively, and returns a new point.
	```C++
	jela::Point2f point{ 200.f, 300.f};
	jela::Vector2f vector{ 50.f, 50.f};
	jela::Point2f result{ point + vector }; // (250.f, 350.f)
	```
	- ### 🌟 jela::Point2f& jela::operator-=(jela::Point2f& lhs, const jela::Vector2f& rhs)<a id='datatypes-operator-minusequals'></a>
	Subtracts the components of the right-hand-side vector off of the components of the left-hand-side point, respectively, by modifying the left-hand-side point.
	```C++
	jela::Point2f point{ 200.f, 300.f};
	jela::Vector2f vector{ 50.f, 50.f};
	point -= vector; // point => (150.f, 250.f)
	```
	- ### 🌟 jela::Point2f jela::operator-(const jela::Point2f& lhs, const jela::Vector2f& rhs)<a id='datatypes-operator-pointminusvec'></a>
	Subtracts the components of the right-hand-side vector off of the components of the left-hand-side point, respectively, and returns a new point.
	```C++
	jela::Point2f point{ 200.f, 300.f};
	jela::Vector2f vector{ 50.f, 50.f};
	jela::Point2f result{ point - vector }; // (150.f, 250.f)
	```
	- ### 🌟 jela::Vector2f jela::operator-(const jela::Point2f& lhs, const jela::Point2f& rhs)<a id='datatypes-operator-pointminuspoint'></a>
	Calculates the vector from the right-hand-side point to the left-hand-side point and returns a new point.
	```C++
	jela::Point2f leftPoint{ 200.f, 100.f };
	jela::Point2f rightPoint{ 400.f, 200.f };

	jela::Vector2f vecBetweenPoints{ leftPoint - rightPoint };

	const float pointRadius{ 3.f };
	const float arrowheadLineLength{ 30.f };
	const float lineThickness{ 2.f };

	ENGINE.SetColor(RGB(0, 255, 0)); // Green
	ENGINE.DrawVector(rightPoint, vecBetweenPoints, arrowheadLineLength, lineThickness);
	ENGINE.DrawString(vecBetweenPoints.ToString(), leftPoint.x + 30, leftPoint.y, 300.f);

	ENGINE.SetColor(RGB(255, 255, 255)); // White
	ENGINE.FillEllipse(leftPoint, pointRadius, pointRadius);
	ENGINE.FillEllipse(rightPoint, pointRadius, pointRadius);

	```
	<img width="245" height="142" alt="Screenshot 2025-08-17 153936" src="https://github.com/user-attachments/assets/b9c3693c-8327-4838-9d94-8b1e8ee1ce35" />

# 7.0 Rendering<a id='rendering'></a>
## 7.1 Colors<a id='colors'></a>
<a id='colorref'></a>
- ### 🌟 COLORREF & RGB()
`COLORREF` is a WIN32 typedefine for `WORD`. It stores R, G, and B values from 0 to 255 inside this `WORD` by bitshifting the channels by a multiple of 8 bits.
`RGB()` is a define that creates a `COLORREF` by specifying the R, G and B values.
For example:
```C++
COLORREF color = RGB(255, 0, 0); // red (r = 255, g = 0, b = 0)
```
To retrieve a specific channel value, use the respective 'GetXValue' defines.
```C++
int r = GetRValue(color);
int g = GetGValue(color);
int b = GetBValue(color);
```
<a id='setcolor'></a>
- ### 🌟 void jela::Engine::SetColor(COLORREF newColor, float opacity = 1.f)
Sets the color and opacity that the drawable primitives ([Drawing](#drawing)) and strings will use. Opacity ranges from 0 to 1. A value of 0 is completely transparent and 1 is completely opaque.

Use this function right before making a Draw-call.
For example:
```C++
float lineThickness{2.f};
ENGINE.SetColor(RGB(255, 255, 255));
ENGINE.DrawLine(jela::Point2f{0.f, 30.f}, 60.f, 0.f, lineThickness);
ENGINE.SetColor(RGB(255, 0, 0));
ENGINE.DrawLine(jela::Point2f{}, 60.f, 30.f, lineThickness);
ENGINE.DrawRectangle(jela::Point2f{}, 60.f, 30.f, lineThickness);
```
<img width="97" height="61" alt="Screenshot 2025-07-29 170922" src="https://github.com/user-attachments/assets/e332bf00-a788-4403-a8cd-2b2852c5668b" />

<a id='setbackgroundcolor'></a>
- ### 🌟 void jela::Engine::SetBackGroundColor(COLORREF newColor)
Sets the background color to the specified color. This function is allowed to be called from anywhere. In general cases, you will use it in the [`Game::Initialize()`](#initialize) function.

> [!NOTE]
> It is not necessary to call the function at the beginning of [`Game::Draw()`](#draw) to clear the screen. This already happens internally.

## 7.2 Drawing<a id='drawing'></a>

> [!WARNING]
> - All of the following functions should be used in [`Game::Draw()`](#draw).
> - All example drawings  are drawn in a project that uses [MATHEMATICAL_COORDINATESYSTEM](#mathematical-coordinatesystem).

<a id='drawline'></a>
- ### 🌟 void jela::Engine::DrawLine(const jela::Point2f& firstPoint, const jela::Point2f& secondPoint, float lineThickness = 1.f) const
```C++
// All overloads
void DrawLine(const jela::Point2f& firstPoint, const jela::Point2f& secondPoint, float lineThickness = 1.f) const;
void DrawLine(float firstX, float firstY, const jela::Point2f& secondPoint, float lineThickness = 1.f) const;
void DrawLine(const jela::Point2f& firstPoint, float secondX, float secondY, float lineThickness = 1.f) const;
void DrawLine(float firstX, float firstY, float secondX, float secondY, float lineThickness = 1.f) const;
```
Draws a line from point 1 to point 2 on to the screen. The standard line thickness is equal to 1.

Example:
```C++
ENGINE.DrawLine(jela::Point2f{ 20.f,20.f }, jela::Point2f{ 80.f,40.f }, 3.f);
```
<img width="127" height="86" alt="Screenshot 2025-07-27 164302" src="https://github.com/user-attachments/assets/909ce954-90b0-4f15-aeda-1278dfc5a844" />

<a id='drawvector'></a>
- ### 🌟 void jela::Engine::DrawVector(const jela::Point2f& origin, const jela::Vector2f& vector, float headLineLength = 30.f, float lineThickness = 1.f) const
```C++
// All overloads 
void DrawVector(const jela::Point2f& origin, const jela::Vector2f& vector, float headLineLength = 30.f, float lineThickness = 1.f) const;
void DrawVector(const jela::Point2f& origin, float vectorX, float vectorY, float headLineLength = 30.f, float lineThickness = 1.f) const;
void DrawVector(float originX, float originY, const jela::Vector2f& vector, float headLineLength = 30.f, float lineThickness = 1.f) const;
void DrawVector(float originX, float originY, float vectorX, float vectorY, float headLineLength = 30.f, float lineThickness = 1.f) const;
```

Draws an arrow based on a `jela::Vector2f` to the screen startinf from the specified origin. `headlineLength` controls the length of the lines that make up the head of an arrow and it has a default value of 30.f. The standard line thickness is equal to 1.

Example:
```C++
ENGINE.DrawVector({}, jela::Vector2f{ 80.f,20.f }, 20.f, 3.f);
```
<img width="130" height="73" alt="Screenshot 2025-07-27 165451" src="https://github.com/user-attachments/assets/e3d76b59-da10-48f4-8862-659bd3b4c82f" />


<a id='drawrectangle'></a>
- ### 🌟 void jela::Engine::DrawRectangle(const jela::Rectf& rect, float lineThickness = 1.f) const
```C++
// All overloads
void DrawRectangle(const jela::Rectf& rect, float lineThickness = 1.f) const;

#ifdef MATHEMATICAL_COORDINATESYSTEM
	void DrawRectangle(const jela::Point2f& leftBottom, float width, float height, float lineThickness = 1.f) const;
	void DrawRectangle(float left, float bottom, float width, float height, float lineThickness = 1.f) const;
#else
	void DrawRectangle(const jela::Point2f& leftTop, float width, float height, float lineThickness = 1.f) const;
	void DrawRectangle(float left, float top, float width, float height, float lineThickness = 1.f) const;
#endif // MATHEMATICAL_COORDINATESYSTEM
```
Draws a rectangle to the screen. The standard line thickness is equal to 1.

Example:
```C++
ENGINE.DrawRectangle(jela::Point2f{10.f, 5.f}, 80.f, 20.f, 2.f);
```
<img width="129" height="72" alt="Screenshot 2025-07-27 170238" src="https://github.com/user-attachments/assets/9d56ea76-4305-4fbf-90a1-376cd49bbe79" />

<a id='fillrectangle'></a>
- ### 🌟 void jela::Engine::FillRectangle(const jela::Rectf& rect) const
```C++
// All overloads
void FillRectangle(const jela::Rectf& rect) const;

#ifdef MATHEMATICAL_COORDINATESYSTEM
	void FillRectangle(const jela::Point2f& leftBottom, float width, float height) const;
	void FillRectangle(float left, float bottom, float width, float height) const;
#else
	void FillRectangle(const jela::Point2f& leftTop, float width, float height) const;
	void FillRectangle(float left, float top, float width, float height) const;
#endif // MATHEMATICAL_COORDINATESYSTEM
```
Draws a filled rectangle to the screen.

Example:
```C++
ENGINE.DrawRectangle(jela::Point2f{10.f, 5.f}, 80.f, 20.f);
```
<img width="130" height="73" alt="Screenshot 2025-07-27 170434" src="https://github.com/user-attachments/assets/5b8b1860-7fd6-4687-9a82-c05d5a990238" />


<a id='drawroundedrect'></a>
- ### 🌟 void jela::Engine::DrawRoundedRect(const jela::Rectf& rect, float radiusX, float radiusY, float lineThickness = 1.f) const
```C++
// All overloads
void DrawRoundedRect(const jela::Rectf& rect, float radiusX, float radiusY, float lineThickness = 1.f) const;

#ifdef MATHEMATICAL_COORDINATESYSTEM
	void DrawRoundedRect(const jela::Point2f& leftBottom, float width, float height, float radiusX, float radiusY, float lineThickness = 1.f) const;
	void DrawRoundedRect(float left, float bottom, float width, float height, float radiusX, float radiusY, float lineThickness = 1.f) const;
#else
	void DrawRoundedRect(const jela::Point2f& leftTop, float width, float height, float radiusX, float radiusY, float lineThickness = 1.f) const;
	void DrawRoundedRect(float left, float top, float width, float height, float radiusX, float radiusY, float lineThickness = 1.f) const;
#endif // MATHEMATICAL_COORDINATESYSTEM
```
Draws a rectangle with rounded corners to the screen. The `radiusX` and `radiusY` values specify the radii of the corners. They automatically get converted to their absolute values. The standard line thickness is equal to 1.

Example:
```C++
ENGINE.DrawRoundedRect(jela::Rectf{ 10.f, 5.f, 80.f, 20.f }, 10.f, 10.f, 2.f);
```
<img width="120" height="74" alt="Screenshot 2025-07-27 172502" src="https://github.com/user-attachments/assets/f33aad8f-9620-45d1-a84a-5dd5b97ab6f9" />

<a id='fillroundedrect'></a>
- ### 🌟 void jela::Engine::FillRoundedRect(const jela::Rectf& rect, float radiusX, float radiusY) const
```C++
// All overloads
void FillRoundedRect(const jela::Rectf& rect, float radiusX, float radiusY) const;

#ifdef MATHEMATICAL_COORDINATESYSTEM
	void FillRoundedRect(const jela::Point2f& leftBottom, float width, float height, float radiusX, float radiusY) const;
	void FillRoundedRect(float left, float bottom, float width, float height, float radiusX, float radiusY) const;
#else
	void FillRoundedRect(const jela::Point2f& leftTop, float width, float height, float radiusX, float radiusY) const;
	void FillRoundedRect(float left, float top, float width, float height, float radiusX, float radiusY) const;
#endif // MATHEMATICAL_COORDINATESYSTEM
```
Draws a filled rectangle with rounded corners to the screen. The `radiusX` and `radiusY` values specify the radii of the corners. They automatically get converted to their absolute values. The standard line thickness is equal to 1.

Example:
```C++
ENGINE.FillRoundedRect(jela::Rectf{ 10.f, 5.f, 80.f, 20.f }, 10.f, 10.f);
```
<img width="131" height="68" alt="Screenshot 2025-07-27 172729" src="https://github.com/user-attachments/assets/7de81fca-d494-439d-acaa-cf179964205b" />

<a id='drawstring'></a>
- ### 🌟 void jela::Engine::DrawString(const tstring& textToDisplay, const jela::Rectf& destRect, bool showRect = false) const
```C++
// Overloads using height
void DrawString(const tstring& textToDisplay, const jela::Rectf& destRect, bool showRect = false) const;

#ifdef MATHEMATICAL_COORDINATESYSTEM
	void DrawString(const tstring& textToDisplay, const jela::Point2f& leftBottom, float width, float height, bool showRect = false) const;
	void DrawString(const tstring& textToDisplay, float left, float bottom, float width, float height, bool showRect = false) const;
#else
	void DrawString(const tstring& textToDisplay, const jela::Point2f& leftTop, float width, float height, bool showRect = false)const;
	void DrawString(const tstring& textToDisplay, float left, float top, float width, float height, bool showRect = false)const;
#endif // MATHEMATICAL_COORDINATESYSTEM

```
Renders a text string into the specified rectangle. To render the string, it uses the internal `jela::Font`, which you can set right before you want to render the string. More about this in [Fonts](#fonts). 

The following overloads have a small difference in behaviour:
```C++
// Overloads without specifying height
#ifdef MATHEMATICAL_COORDINATESYSTEM
	void DrawString(const tstring& textToDisplay, const jela::Point2f& leftBottom, float width, bool showRect = false) const;
	void DrawString(const tstring& textToDisplay, float left, float bottom, float width, bool showRect = false) const;
#else
	void DrawString(const tstring& textToDisplay, const jela::Point2f& leftTop, float width, bool showRect = false) const;
	void DrawString(const tstring& textToDisplay, float left, float top, float width, bool showRect = false) const;
#endif // MATHEMATICAL_COORDINATESYSTEM
```
When using these, the system uses the size of the font as the height of the destination rectangle. Handy for quick placement at a certain position.

You're able to show the rectangle in which the text is rendered. This is handy for debugging purposes.

> [!IMPORTANT]
> - By default, the string is rendered in the top-left corner of the rectangle. To adjust this, you'll need to set the Text Format by using [`jela::Engine::SetTextFormat()`](#settextformat).
> - When the width of the destination rectangle is not large enough, the words that are out of bounds will be rendered on the next line.

Example:
```C++
ENGINE.DrawString(_T("JelA Engine!"), jela::Rectf{10.f, 5.f, 80.f, 50.f}, true);
```
<img width="127" height="88" alt="Screenshot 2025-07-27 181646" src="https://github.com/user-attachments/assets/05bda446-40ad-4bd7-8d39-6357a0274492" />

```C++
ENGINE.DrawString(_T("JelA Engine!"), jela::Point2f{10.f, 5.f}, 80.f, true);
```
<img width="131" height="75" alt="Screenshot 2025-07-27 181846" src="https://github.com/user-attachments/assets/c41ade7f-b6b5-42a8-9cc0-0861f42138e8" />

<a id='drawtexture'></a>
- ### 🌟 void jela::Engine::DrawTexture(const Texture* const texture, const jela::Rectf& destRect, const jela::Rectf& srcRect = {}, float opacity = 1.f) const
```C++
// All overloads
void DrawTexture(const Texture* const texture, const jela::Rectf& destRect, const jela::Rectf& srcRect = {}, float opacity = 1.f)const;

#ifdef MATHEMATICAL_COORDINATESYSTEM
	void DrawTexture(const Texture* const texture, float destLeft, float destBottom, const jela::Rectf& srcRect = {}, float opacity = 1.f) const;
	void DrawTexture(const Texture* const texture, const jela::Point2f& destLeftBottom = {}, const jela::Rectf& srcRect = {}, float opacity = 1.f) const;
#else
	void DrawTexture(const Texture* const texture, float destLeft, float destTop, const jela::Rectf& srcRect = {}, float opacity = 1.f) const;
	void DrawTexture(const Texture* const texture, const jela::Point2f& destLeftTop = {}, const jela::Rectf& srcRect = {}, float opacity = 1.f) const;
#endif // MATHEMATICAL_COORDINATESYSTEM
```
Draws a `jela::Texture` to the screen into the specified destination rectangle. The texture will fill up the entirety of the destination rectangle. If no destination rectangle is specified, the texture will be rendered using its width and height. 

To render a snippit of a texture, you can specify the source rectangle. The source rectangle's position is relative to the top-left corner of the texture. The snippit will then be projected to the destination rectangle. Use this for e.g. animations from spritesheets. 

You can draw the texture with a certain opacity. 1 is completely opaque, while 0 is completely transparent.

Example:

<img width="96" height="108" alt="Wesley" src="https://github.com/user-attachments/assets/c24ee56a-6698-4c8c-ac32-68864ae22a3c" />

```C++
 ENGINE.DrawTexture(m_Texture.pObject, 50, 0);
```
<img width="197" height="141" alt="Screenshot 2025-07-27 214608" src="https://github.com/user-attachments/assets/38ac1b05-d784-44a0-b23f-0f68f0021362" />

```C++
jela::Rectf destination{ 50,0, 30,30 };
ENGINE.DrawRectangle(destination);
ENGINE.DrawTexture(m_Texture.pObject, destination, jela::Rectf{0,0, 10,20}, 0.8f);
```
<img width="151" height="94" alt="Screenshot 2025-07-27 215040" src="https://github.com/user-attachments/assets/596523af-b09f-44d0-ad72-9d9ec4b6e05c" />

<a id='drawpolygon'></a>
- ### 🌟 void jela::Engine::DrawPolygon(const jela::Polygon& polygon, float lineThickness = 1.f)
Draws a `jela::Polygon` object to the screen. The standard line thickness is equal to 1.
To learn all about polygons, view [jela::Polygon](#polygon).

> [!IMPORTANT]
> A `jela::Polygon` object should not be created in the hot code path, since it creates and releases various Direct2D objects during its creation. Instead, cache it as a field.

Example:
```C++
ENGINE.DrawPolygon(m_Polygon, 3.f);
```
<img width="393" height="247" alt="Screenshot 2025-07-27 220002" src="https://github.com/user-attachments/assets/9dda4c04-40c7-4dd4-90cd-1427a77e5e3b" />

<a id='fillpolygon'></a>
- ### 🌟 void jela::Engine::FillPolygon(const jela::Polygon& polygon)
Draws a filled `jela::Polygon` object to the screen.
To learn all about polygons, view [jela::Polygon](#polygon).

> [!IMPORTANT]
> A `jela::Polygon` object should not be created in the hot code path, since it creates and releases various Direct2D objects during its creation. Instead, cache it as a field.

Example:
```C++
ENGINE.FillPolygon(m_Polygon);
```
<img width="387" height="244" alt="Screenshot 2025-07-27 220810" src="https://github.com/user-attachments/assets/520cea5e-7047-4065-be00-83250e8666de" />

<a id='drawarc'></a>
- ### 🌟 void jela::Engine::DrawArc(const jela::Arc& arc, float lineThickness = 1.f)
Draws a `jela::Arc` object to the screen. The standard line thickness is equal to 1.
To learn all about Arc, view [jela::Arc](#arc).

> [!IMPORTANT]
> A `jela::Arc` object should not be created in the hot code path, since it creates and releases various Direct2D objects during its creation. Instead, cache it as a field.

Example:
```C++
// Center: 40x, 40y
// Radii: 32x, 48y
// Start Angle: 0
// Angle: 135
// Close Segment: false
ENGINE.DrawArc(m_Arc, 2.f);
```
<img width="179" height="129" alt="Screenshot 2025-07-27 221527" src="https://github.com/user-attachments/assets/153031d8-a62e-4a2c-bca8-6dc7d5e50980" />

```C++
// Center: 40x, 40y
// Radii: 32x, 48y
// Start Angle: 30
// Angle: 135
// Close Segment: true
ENGINE.DrawArc(m_Arc, 2.f);
```
<img width="150" height="133" alt="Screenshot 2025-07-27 222042" src="https://github.com/user-attachments/assets/8ce0c3f4-9632-46a1-b97f-56f3af975ad9" />

<a id='fillarc'></a>
- ### 🌟 void jela::Engine::FillArc(const jela::Arc& arc);
Draws a filled `jela::Arc` object to the screen.
To learn all about Arc, view [jela::Arc](#arc).

> [!IMPORTANT]
> A `jela::Arc` object should not be created in the hot code path, since it creates and releases various Direct2D objects during its creation. Instead, cache it as a field.

Example:
```C++
// Center: 40x, 40y
// Radii: 32x, 48y
// Start Angle: 0
// Angle: 135
// Close Segment: false
ENGINE.FillArc(m_Arc);
```
<img width="152" height="123" alt="Screenshot 2025-07-27 221913" src="https://github.com/user-attachments/assets/b2ab383e-4f29-49a3-b756-cbda6dc0e70c" />

```C++
// Center: 40x, 40y
// Radii: 32x, 48y
// Start Angle: 30
// Angle: 135
// Close Segment: true
ENGINE.FillArc(m_Arc);
```
<img width="163" height="122" alt="Screenshot 2025-07-27 222139" src="https://github.com/user-attachments/assets/684ae8e1-43af-4f5f-b1d3-d25ce35c082f" />

<a id='drawellipse'></a>
- ### 🌟 void jela::Engine::DrawEllipse(const jela::Ellipsef& ellipse, float lineThickness = 1.f) const
```C++
// All overloads
void DrawEllipse(const jela::Point2f& center, float radiusX, float radiusY, float lineThickness = 1.f) const;
void DrawEllipse(const jela::Ellipsef& ellipse, float lineThickness = 1.f) const;
void DrawEllipse(float centerX, float centerY, float radiusX, float radiusY, float lineThickness = 1.f) const;
```
Draws an ellipse to the screen. The radii automatically get converted to their absolute values. The standard line thickness is equal to 1.

Example:
```C++
ENGINE.DrawEllipse(jela::Point2f{ 30.f, 30.f }, 10, 15);
```
<img width="98" height="76" alt="Screenshot 2025-07-27 223448" src="https://github.com/user-attachments/assets/5bb72c07-dac4-4d26-b0e8-628426264181" />

<a id='fillellipse'></a>
- ### 🌟 void jela::Engine::FillEllipse(const jela::Ellipsef& ellipse) const
```C++
// All overloads
void FillEllipse(const jela::Point2f& center, float radiusX, float radiusY) const;
void FillEllipse(const jela::Ellipsef& ellipse) const;
void FillEllipse(float centerX, float centerY, float radiusX, float radiusY) const;
```
Draws a filled ellipse to the screen. The radii automatically get converted to their absolute values.
The standard line thickness is equal to 1.

Example:
```C++
ENGINE.FillEllipse(jela::Point2f{ 30.f, 30.f }, 10, 15);
```
<img width="100" height="86" alt="Screenshot 2025-07-27 223705" src="https://github.com/user-attachments/assets/b03a5ae1-b52d-44b9-b724-7443e73bca92" />

<a id='drawcircle'></a>
- ### 🌟 void jela::Engine::DrawCircle(const jela::Circlef& circle, float lineThickness = 1.f) const
Draws a circle to the screen. The standard line thickness is equal to 1.

Example:
```C++
ENGINE.DrawCircle(jela::Circlef{ 30.f, 30.f, 15 }, 4.f);
```
<img width="114" height="79" alt="Screenshot 2025-07-27 223945" src="https://github.com/user-attachments/assets/a981f548-b9ff-44fd-8e58-95fe541b8e9e" />

<a id='fillcircle'></a>
- ### 🌟 void jela::Engine::FillCircle(const jela::Circlef& circle) const
Draws a filled circle to the screen.

Example:
```C++
ENGINE.FillCircle(jela::Circlef{ 30.f, 30.f, 15 });
```
<img width="112" height="83" alt="Screenshot 2025-07-27 224047" src="https://github.com/user-attachments/assets/70d8d44f-b212-44cb-a1d2-910712066c62" />

## 7.3 Transformations<a id='transformations'></a>
<a id='pushtransform'></a>
- ### 🌟 void jela::Engine::PushTransform()
Starts a new transformation by pushing a new matrix to the stack. All transformation functions that are called after PushTransform, will be part of one matrix. To end a transformation, call [`jela::Engine::PopTransform()`](#poptransform).
After every PushTransform, a PopTransform should be called. 

By pushing different Transforms, you can nest transformations as seen in [Usage Example](#transformations-usage-example). 
<a id='poptransform'></a>
- ### 🌟 void jela::Engine::PopTransform()
Ends a transformation by popping the last added transformation matrix of the stack. To start a transformation, call [`jela::Engine::PushTransform()`](#pushtransform). After every PushTransform, a PopTransform should be called. 

<a id='translate'></a>
- ### 🌟 void jela::Engine::Translate(const jela::Vector2f& translation)
```C++
// All overloads
void Translate(float xTranslation, float yTranslation);
void Translate(const jela::Vector2f& translation);
```
Translates a drawable object by the specified translation along the axis of the chosen [coordinatesystem](#mathematical-coordinatesystem). Call this right before you want to draw your object.

In order for a transformation like `jela::Engine::Translate()` to apply, it should be called after [`jela::Engine::PushTransform()`](#pushtransform) and before [`jela::Engine::PopTransform()`](#poptransform).

<a id='rotate'></a>
- ### 🌟 void jela::Engine::Rotate(float angle, const jela::Point2f& pivotPoint)
```C++
//All overloads
void Rotate(float angle, float xPivotPoint, float yPivotPoint);
void Rotate(float angle, const jela::Point2f& pivotPoint);
```
Rotates a drawable object by the specified angle in a counter-clockwise manner around the specified pivot point. Use a negative angle to rotate clockwise. Call this function right before you want to draw your object.

In order for a transformation like `jela::Engine::Rotate()` to apply, it should be called after [`jela::Engine::PushTransform()`](#pushtransform) and before [`jela::Engine::PopTransform()`](#poptransform).

<a id='scale'></a>
- ### 🌟 void jela::Engine::Scale(float xScale, float yScale, const jela::Point2f& PointToScaleFrom)
```C++
//All overloads
void Scale(float xScale, float yScale, float xPointToScaleFrom, float yPointToScaleFrom);
void Scale(float scale, float xPointToScaleFrom, float yPointToScaleFrom);
void Scale(float xScale, float yScale, const jela::Point2f& PointToScaleFrom);
void Scale(float scale, const jela::Point2f& PointToScaleFrom);
void Scale(float xScale, float yScale);
void Scale(float scale);
```
Scales a drawable object by the specified scale relative to the specified point. When only one scale is asked, the scale will be applied in both the x and y direction. Call this function right before you want to draw your object.

In order for a transformation like `jela::Engine::Scale()` to apply, it should be called after [`jela::Engine::PushTransform()`](#pushtransform) and before [`jela::Engine::PopTransform()`](#poptransform).


<a id='transformations-usage-example'></a>
- ### 🌟 Usage Example
Here's an example of using nested transformations and order of transformations. 

```C++
void Game::Draw()
{
	jela::Point2f point1{ 20.f, 50.f };
	jela::Point2f point2{ 20.f, 100.f };
	jela::Point2f rectPosition{ 40.f, 40.f };
	jela::Rectf rectangle{ rectPosition, 100.f, 20.f };
	jela::Ellipsef ellipse{20,30,10,15};
	float lineThickness{ 3.f };

	ENGINE.PushTransform();
	{
		ENGINE.Translate(40.f, 20.f); // x, y

		ENGINE.SetColor(RGB(255, 0, 0)); // red
		ENGINE.DrawLine(point1, point2, lineThickness);
		ENGINE.DrawRectangle(rectangle, lineThickness);
		ENGINE.DrawEllipse(ellipse, lineThickness);
	
		ENGINE.PushTransform();
		{
			ENGINE.Rotate(-30.f, rectPosition); // angle, pivot point
			
			ENGINE.SetColor(RGB(0, 255, 0)); // green
			ENGINE.DrawLine(point1, point2, lineThickness);
			ENGINE.DrawRectangle(rectangle, lineThickness);
	
			ENGINE.Translate(40.f, 60.f); // x, y
	
			ENGINE.DrawEllipse(ellipse, lineThickness);
		}
		ENGINE.PopTransform();
	
		ENGINE.Scale(2, rectPosition);

		ENGINE.SetColor(RGB(255, 0, 255)); // magenta
		ENGINE.DrawLine(point1, point2, lineThickness);
		ENGINE.DrawRectangle(rectangle, lineThickness);
		ENGINE.DrawEllipse(ellipse, lineThickness);

	}
	ENGINE.PopTransform();
	
	ENGINE.SetColor(RGB(255, 255, 0)); // yellow
	ENGINE.DrawLine(point1, point2, lineThickness);
	ENGINE.DrawRectangle(rectangle, lineThickness);
	ENGINE.DrawEllipse(ellipse, lineThickness);

}
```
<img width="267" height="171" alt="Screenshot 2025-07-28 222223" src="https://github.com/user-attachments/assets/76734f17-a5d3-475e-9c8c-31ab2b97ba5c" />
<img width="284" height="184" alt="Screenshot 2025-07-28 222237" src="https://github.com/user-attachments/assets/051676b8-616d-4b0e-996a-8d36e8a0a880" />
<img width="275" height="185" alt="Screenshot 2025-07-28 222246" src="https://github.com/user-attachments/assets/6b56edcc-6211-4730-b603-88e72f74d133" />
<img width="302" height="191" alt="Screenshot 2025-07-28 222322" src="https://github.com/user-attachments/assets/4d7ba669-be29-4193-86a8-0958d96d66a2" />
<img width="305" height="205" alt="Screenshot 2025-07-28 222337" src="https://github.com/user-attachments/assets/80b00a26-ceb3-42fa-b8ce-3e1063e7f3c6" />


> [!IMPORTANT]
> The deepest nested Transform will be the first Transform that is applied to the Draw call that follows.
> Here's what happens when we switch `ENGINE.Translate(40.f, 20.f);` and `ENGINE.Rotate(30.f, rectPosition);`:
>
> <img width="292" height="197" alt="Screenshot 2025-07-28 222443" src="https://github.com/user-attachments/assets/4e365cf4-a534-49d5-a298-e71791f78787" />


# 8.0 Resources<a id='resources'></a>
## 8.1 Textures<a id='textures'></a>
- ### 🌟 class jela::Texture<a id='texture'></a>
	Constructors:
	```C++
	explicit jela::Texture::Texture(const tstring& filename);
	```
	Represents an image by parsing a file (PNG's or JPG's).
	When using the constructor, it will look for the texture file in the program's specied Resources folder (see [`Main.cpp`](#main-cpp)) and parse it.
	Textures should not be created in the hot code path. Use [`jela::ResourceManager::GetTexture()`](#gettexture) instead.
	- ### 🌟 float jela::Texture::GetWidth() const<a id='texture-getwidth'></a>
	Returns the total width (amount of pixels) of the texture.
	- ### 🌟 float jela::Texture::GetHeight() const<a id='texture-getheight'></a>
	Returns the total height (amount of pixels) of the texture.

## 8.2 Fonts<a id='fonts'></a>
- ### 🌟 class jela::Font<a id='font'></a>
	Constructors:
	```C++
	explicit jela::Font::Font(const tstring& fontname, bool fromFile = false);
	```
	Represents an image by parsing a file (OTF's or TTF's).
	Using the contructor, if `fromfile` is `false`, it will look for the specified font in the installed fonts on your device, e.g. Verdana (you can find them in the `C:\Windows\Fonts` directory). If `true`, it will look for the font file in the program's specified Resources folder (see [`Main.cpp`](#main-cpp)) and parse it.
	Fonts should not be created in the hot code path. Use [`jela::ResourceManager::GetFont()`](#getfont) instead.
	- ### 🌟 std::wstring jela::Texture::GetFontName() const<a id='font-getfontname'></a>
	Returns the name of the font file as a wide-character string.
	
- ### 🌟 class jela::TextFormat<a id='textformat'></a>
	Constructors:
	```C++
	explicit jela::TextFormat::TextFormat(float fontSize, bool bold, bool italic, jela::TextFormat::HorAllignment horAllign, jela::TextFormat::VertAllignment vertAllign);
	```
	Represents the format in which a string needs the be rendered.
	`fontSize` specifies height, in pixels, of a standards character glyph. You can specify if a string needs to be rendered bold and/or italic. You can also specify it's horizontal and vertical allignment relative to the rectangel which the string is rendered in (see [`DrawString()`](#drawstring)).
	TextFormats should not be created in the hot code path.
	- ### 🌟 Enum Class jela::TextFormat::Horallignment<a id='horallignment'></a>
	Represents the horizontal allignment for the text format when drawing a string. `Left`, `Center` and `Right` will render the string respectively. `Justified` will try to spread the words accross the horizontal axis. 
	```C++
	enum class HorAllignment
	{
		Left,
		Center,
		Right,
		Justified
        };
	```
	- ### 🌟 Enum Class jela::TextFormat::Vertallignment<a id='vertAllignment'></a>
	Represents the Vertical allignment for the text format when drawing a string. `Top`, `Center` and `Bottom` will render the string respectively.
	```C++
	enum class VertAllignment
	{
		Top,
		Center,
		Bottom,
	};
	```
	- ### 🌟 float jela::TextFormat::GetFontSize() const<a id='getfontsize'></a>
	Returns the font size used in the text format, which is equal to the height, in pixels, of a standard character glyph.

- ### 🌟 void jela::Engine::SetFont(const jela::Font* const pFont)<a id='setfont'></a>
Sets the Font that will be used by [`jela::Engine::DrawString()`](#drawstring). If the font is not set, the default font is Verdana.
Use this function in [`Game::Draw()`](#draw), right before you want to draw a string.
For example:
```C++
ENGINE.SetFont(m_Font1.pObject);
ENGINE.DrawString(_T("Drawing with Font 1."), jela::Rectf{0.f,0.f,500.f,200.f});
// ...
ENGINE.SetFont(m_Font2.pObject);
ENGINE.DrawString(_T("Drawing with Font 2."), jela::Rectf{500.f,0.f,500.f,200.f});
```
- ### 🌟 void jela::Engine::SetTextFormat(jela::TextFormat* const pTextFormat)<a id='settextformat'></a>
Sets the TextFormat that the that will be used by the Font used in [`jela::Engine::DrawString()`](#drawstring).
Use this function in [`Game::Draw()`](#draw), right before you want to draw a string.
For example:
```C++
ENGINE.SetTextFormat(m_pTextFormat);

ENGINE.SetFont(m_Font1.pObject);
ENGINE.DrawString(_T("Drawing with Font 1 using the sepcified Text Format."), jela::Rectf{0.f,0.f,500.f,200.f});
// ...
ENGINE.SetFont(m_Font2.pObject);
ENGINE.DrawString(_T("Drawing with Font 2 using the same Text Format as above."), jela::Rectf{500.f,0.f,500.f,200.f});
```
- ### 🌟 const jela::Font* const jela::Engine::GetCurrentFont() const<a id='engine-getcurrentfont'></a>
Returns the currently used font for DrawString.

## 8.3 Application Icon<a id='application-icon'></a>
In the `Resources` folder you'll find the `WindowIcon.ico` file. You can replace this by any .ico file you want. The program will look for the .icon file in the directory specified in the Icons.rc file in the `Game` folder. Keep this in mind.
The Icon will appear like so:

<img width="104" height="54" alt="Screenshot 2025-08-23 110854" src="https://github.com/user-attachments/assets/c8d9b250-0485-4b2f-8aa5-9a370bad5b9e" /> <img width="130" height="71" alt="Screenshot 2025-08-23 110948" src="https://github.com/user-attachments/assets/e25056f8-9072-4623-9528-8877fcfcb1fc" />

> [!TIP]
> - To convert a PNG to an ICO file, I recommend [convertico.com](#https://convertico.com/). A size of 128x128 or higher should be best fit.
> - View [1.0 Setup](#setup) and [4.0 Main.cpp](#main-cpp) for additional info on managing the .icon file.


## 8.4 Resource Manager<a id='resource-manager'></a>
- ### 🌟 struct jela::ResourcePtr<a id='resourceptr'></a>
Represents a raw pointer to the Resource obejct in the Resource Manager. If the object in the Resource Manager gets destroyed, the `pObject` pointer will be set to `nullptr`.
- ### 🌟 class jela::ResourceManager<a id='resourcemanager'></a>
	Handles all of the Textures and Fonts management and ownership.
	- ### 🌟 void jela::ResourceManager::GetTexture(const tstring& file, jela::ResourcePtr\<jela::Texture\>& pointerToAssignTo)<a id='gettexture'></a>
	If the Resource Manager already owns the texture (based on the file name), a pointer to the resource will be assigned to `pointerToAssignTo`. If the ResourceManager did not own the texture yet, it will create it and a pointer to the new resource will be assigned to `pointerToAssignTo`.
	```C++
	#include "Engine.h"
	class A final
	{
	public:
		A(const tstring& filename)
		{
			ENGINE.ResourceMngr()->GetTexture(filename, m_pTexture);
		}
		void Draw() const
		{
			if(m_pTexture.pobject) ENGINE.DrawTexture(m_pTexture.pObject, 50, 0);
		}
	private:
		jela::ResourcePtr<jela::Texture> m_pTexture{};
	};
	```
	- ### 🌟 void jela::ResourceManager::RemoveTexture(const tstring& file)<a id='removetexture'></a>
	Removes and destroys a Texture object from the Resource Manager based on the file name.
	- ### 🌟 void jela::ResourceManager::RemoveAllTextures()<a id='removealltextures'></a>
	Removes and destroys all Texture objects from the Resource Manager.
	- ### 🌟 void jela::ResourceManager::GetFont(const tstring& fontName, jela::ResourcePtr\<jela::Font\>& pointerToAssignTo, bool fromFile = false)<a id='getfont'></a>
	If the Resource Manager already owns the Font (based on the font name), a pointer to the resource will be assigned to `pointerToAssignTo`. If the ResourceManager did not own the font yet, it will create it and a pointer to the new resource will be assigned to `pointerToAssignTo`.
	If `fromfile` is `false`, it will look for the specified font in the installed fonts on your device, e.g. Verdana (you can find them in the `C:\Windows\Fonts` directory). If `true`, it will look for the font file in the program's specified Resources folder (see [`Main.cpp`](#main-cpp)) and parse it.
	```C++
	#include "Engine.h"
	class A final
	{
	public:
		A()
		{
			ENGINE.ResourceMngr()->GetFont(_T("Verdana"), m_pFont, false);
		}
		void Draw() const
		{
			if(m_pFont.pobject) ENGINE.SetFont(m_pFont.pObject);
			ENGINE.DrawString(_T("Drawing."), jela::Rectf{0, 0, 500, 200});
		}
	private:
		jela::ResourcePtr<jela::Font> m_pFont{};
	};
	```
	- ### 🌟 void jela::ResourceManager::RemoveFont(const tstring& fontName)<a id='removefont'></a>
	Removes and destroys a Font object from the Resource Manager based on the font name.
	- ### 🌟 void jela::ResourceManager::RemoveAllFonts()<a id='removeallfonts'></a>
	Removes and destroys all Font objects from the Resource Manager.
	- ### 🌟 const tstring& jela::ResourceManager::GetDataPath() const<a id='getdatapath'></a>
	Returns the relative path to the directory the Resource Manager refers to for all its resources.
	- ### 🌟 const jela::Font* const jela::ResourceManager::GetCurrentFont() const<a id='getcurrentfont'></a>
	Returns the current font in use.
	- ### 🌟 const jela::TextFormat* const jela::ResourceManager::GetCurrentTextFormat() const<a id='getcurrenttextformat'></a>
	Returns the current text format in use.
	- ### 🌟 void jela::ResourceManager::SetDataPath(const tstring& newPath)<a id='setdatapath'></a>
	Sets the relative path to the directory the Resource Manager refers to for all its resources.
	- ### 🌟 void jela::ResourceManager::SetCurrentFont(const jela::Font* const pFont)<a id='setcurrentfont'></a>
	Does exactly what [`jela::Engine::SetFont()`](#setfont) does. Use jela::Engine::SetFont() instead.
	- ### 🌟 void jela::ResourceManager::SetCurrentTextFormat(jela::TextFormat* const pTextFormat)<a id='setcurrenttextformat'></a>
	Does exactly what [`jela::Engine::SetTextFormat()`](#settextformat) does. Use jela::Engine::SetTextFormat() instead.

- ### 🌟 jela::Engine::ResourceMngr()<a id='resourcemngr'></a>
Returns the Resource Manager used by the Engine. Use this to acces Resource functionality.
```C++
ENGINE.ResourceMngr()->GetFont(_T("Verdana"), m_pFont, false);
```

# 9.0 Audio<a id='audio'></a>
## 9.1 Audio Locator<a id='audio-locator'></a>
- ### 🌟 class jela::AudioLocator<a id='audiolocator'></a>
	Use the Audio Locator to register an [Audio Service](#audio-services) to you're liking and to access the registered Audio Service.
	
	- ### 🌟 static jela::AudioService& jela::AudioLocator::GetAudioService()<a id='getaudioservice'></a>
	Returns a reference to the current registered Audio Service. Use this as the access point to the registered Audio Service.
	```C++
	// For example:
	jela::AudioLocator::GetAudioService().PlaySoundClip(0, false);
	```
	- ### 🌟 static void jela::AudioLocator::RegisterAudioService(std::unique_ptr\<jela::AudioService\>&& audioService)<a id='registeraudioservice'></a>
	Registers the specified AudioService by taking ownership of the object.
	```C++
	// For example:
	jela::AudioLocator::RegisterAudioService(std::make_unique<jela::Audio>());
	```
	Whenever a new Audio Service gets registered, the old one gets destroyed (or unregistered).
	If you want no Audio Service registered, 'register' a [`jela::NullAudio`](#nullaudio-service) object or pass `nullptr`.
	(`nullptr` registers a `jela::NullAudio` object under the hood.)
	```C++
	// Following implementations cause the same result:
	jela::AudioLocator::RegisterAudioService(nullptr);
	// Or
	jela::AudioLocator::RegisterAudioService(std::make_unique<jela::NullAudio>());
	```
## 9.2 Audio Services<a id='audio-services'></a>
- ### 🌟 jela::SoundID<a id='soundid'></a>
`jela::SoundID` is another typename for an `unsigned int`. Audio Services use this in their functions. When you want to use names for your sounds/music in an enum class, `jela::SoundID` can be used as the underlying type for some added readability.
```C++
enum class Sounds : jela::SoundID
{
	Explosion,
	Bell,
	Hit,
	ThemeSong
	// ...
};

// void PlaySoundClip(jela::SoundID id, bool repeat) const
jela::AudioLocator::GetAudioService().PlaySoundClip(Sounds::Explosion, false);
```
- ### 🌟 class jela::AudioService<a id='audioservice'></a>
Represents the base interface for an Audio Service. Inheret from this to create your own Audio Service if necessary. Otherwise, use the provided Audio Services mentioned below.

Audio Services are static object that are created upon registering and can be accessed from anywhere.

```C++
// Member functions:
jela::AudioService() = default;
virtual void jela::AudioService::AddSound(const tstring& filename, jela::SoundID id) = 0;
virtual void jela::AudioService::RemoveSound(jela::SoundID id) = 0;
virtual void jela::AudioService::PlaySoundClip(jela::SoundID id, bool repeat) const = 0;
virtual uint8_t jela::AudioService::GetMasterVolume() const = 0;
virtual void jela::AudioService::SetMasterVolume(uint8_t newVolume) = 0;
virtual void jela::AudioService::IncrementMasterVolume() = 0;
virtual void jela::AudioService::DecrementMasterVolume() = 0;
virtual void jela::AudioService::ToggleMute() = 0;
virtual void jela::AudioService::PauseSound(jela::SoundID id) const = 0;
virtual void jela::AudioService::PauseAllSounds() const = 0;
virtual void jela::AudioService::ResumeSound(jela::SoundID id) const = 0;
virtual void jela::AudioService::ResumeAllSounds() const = 0;
virtual void jela::AudioService::StopSound(jela::SoundID id) const = 0;
virtual void jela::AudioService::StopAllSounds() const = 0;
```
- ### 🌟 class jela::Audio<a id='audio-service'></a>
	Represents a fully implemented Audio Service using the Windows Media Foundation.
	```C++
	// For example:
	jela::AudioLocator::RegisterAudioService(std::make_unique<jela::Audio>());
	```
	#### This Service supports .wav and .mp3 file.

	- ### 🌟 virtual void jela::Audio::AddSound(const tstring& filename, jela::SoundID id) override<a id='addsound'></a>
	Adds and loads an audio file to the Audio Service. Specify a sound ID that will be referenced to the audio clip.
	- ### 🌟 virtual void jela::Audio::RemoveSound(jela::SoundID id) override<a id='removesound'></a>
	Removes the audio file, linked to the specified sound ID, from the Audio Service. 
	- ### 🌟 virtual void jela::Audio::PlaySoundClip(jela::SoundID id, bool repeat) const override<a id='playsoundclip'></a>
	Plays the audio file, linked to the specified sound ID. If `repeat` is true, the audio file will restart the file each time the end is reached.
	- ### 🌟 virtual uint8_t jela::Audio::GetMasterVolume() const override<a id='getmastervolume'></a>
	Returns the global volume percentage ([0, 100]).
	- ### 🌟 virtual void jela::Audio::SetMasterVolume(uint8_t newVolume) override<a id='setmastervolume'></a>
	Sets the global volume percentage ([0, 100]). The volume will be capped to 0 if lower and will be capped to 100 if higher.
	- ### 🌟 virtual void jela::Audio::IncrementMasterVolume() override<a id='incrementmastervolume'></a>
	Increases the global volume by 1 percentage. The volume caps at 100.
	- ### 🌟 virtual void jela::Audio::DecrementMasterVolume() override<a id='decrementmastervolume'></a>
	Decreases the global volume by 1 percentage. The volume caps at 0.
	- ### 🌟 virtual void jela::Audio::ToggleMute() override<a id='togglemutes'></a>
	Mutes all sound if not muted. Sets last used volume (unmutes) if muted.
	- ### 🌟 virtual void jela::Audio::PauseSound(jela::SoundID id) const override<a id='pausesound'></a>
	Pauses the audio file, linked to the specified sound ID, if the sound clip was playing.
	- ### 🌟 virtual void jela::Audio::PauseAllSounds() const override<a id='pauseallsounds'></a>
	Pauses all all audio files that were added to the Audio Service, if the sound clip was playing.
	- ### 🌟 virtual void jela::Audio::ResumeSound(jela::SoundID id) const override<a id='resumesound'></a>
	Resumes the audio file, linked to the specified sound ID, if the sound clip is in a paused state.
	- ### 🌟 virtual void jela::Audio::ResumeAllSounds() const override<a id='resumeallsounds'></a>
	Resumes all audio files that were added to the Audio Service when the sound clips are in a paused state.
	- ### 🌟 virtual void jela::Audio::StopSound(jela::SoundID id) const override<a id='stopsound'></a>
	Stops the audio file, linked to the specified sound ID, if the sound clip was playing. Using `PlaySoundClip()` after `StopSound()` will start the clip from the beginning.
	- ### 🌟 virtual void jela::Audio::StopAllSounds() const override<a id='stopallsounds'></a>
	Stops all audio files that were added to the Audio Service, if the sound clip was playing. Using `PlaySoundClip()` after `StopAllSounds()` will start the clip from the beginning.
- ### 🌟 class jela::LogAudio<a id='logaudio-service'></a>
`jela::LogAudio` is a decorator that is supposed to be wrapped around the Audio Service you're using. It prints additional info whenever a function gets called. This can be handy for debugging purposes.

For Example:
```C++
#ifdef _DEBUG
	jela::AudioLocator::RegisterAudioService(std::make_unique<jela::LogAudio>(std::make_unique<jela::Audio>()));
#else
	jela::AudioLocator::RegisterAudioService(std::make_unique<jela::Audio>());
#endif // _DEBUG
```
- ### 🌟 class jela::NullAudio<a id='nullaudio-service'></a>
`jela::NullAudio` is a placeholder Audio Service that has no implementation. You're program won't crash when there's a call to a member function since the implementation is just empty.
Use this if you don't want any Audio implementation registered.
```C++
// Following implementations cause the same result:
jela::AudioLocator::RegisterAudioService(nullptr);
// Or
jela::AudioLocator::RegisterAudioService(std::make_unique<jela::NullAudio>());
```

# 10.0 Input<a id='input'></a>
## 10.1 Keyboard and Mouse Input<a id='keyboard-and-mouse-input'></a>
<a id='iskeypressed'></a>
- ### 🌟 bool jela::Engine::isKeyPressed(int virtualKeycode) const
The function returns `true` when the passed key is currently held down.
It is recommended to use this function in [`Game::Tick()`](#tick).

Virtual Keycodes are a WIN32 feature to represent all keys on a keyboard. Each key gets its own Keycode, which is a constant unsigned integer. Usually a keycode constant precedes with `VK_` and follows with the key's name (e.g. `VK_CONTROL`). Numbers and letters from '0' to '9' and 'A' to 'Z' are represented by their ASCII values, so no contant is defined for these. 0 is just 0, not `VK_0`. 

For a full list of the Keycodes, view [Microsoft - Virtual Keycodes](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes).

These Virtual Keycodes are also used in the [`Game::KeyDown()`](#keydown), [`Game::KeyDownThisFrame()`](#keydownthisframe) and [`Game::KeyUp()`](#keyup) functions and should be used as follows:

```C++
if(virtualKeycode == VK_MENU)
{
	OutputDebugString(_T("Alt key activated.\n"));
}
```

<a id='iskeyboardactive'></a>
- ### 🌟 bool jela::Engine::isKeyboardActive() const
The function returns `true` when the last button press was on the keyboard. It returns `false` when the last button press was on a controller.
Shortly, `true` => keyboard active, `false` => controller active.
This is handy for when you want to e.g. change UI based on which input type is active, keyboard or controller.

<a id='mousebuttons'></a>
- ### 🌟 Enum Class jela::MouseButtons
The MouseButtons Enum Class has following values:

```C++
enum class MouseButtons
{
    Left = MK_LBUTTON,
    Right = MK_RBUTTON,
    Shift = MK_SHIFT,
    Control = MK_CONTROL,
    Middle = MK_MBUTTON
};
```
In [`Game::MouseDown()`](#mousedown), [`Game::MouseUp()`](#mouseup) and [`Game::MouseDoubleClick()`](#mousedoubleclick) the first argument of type `jela::MouseButtons` represents the mouse button that triggered the call to the function. This can only be of value Left, Right or Middle.
The other argument of type `jela::MouseButtons` represents all the buttons that were down when the function was called.

To check whether a collection contains a certain Mouse Button, you can just use the `==` operator since it has been overloaded.
For example:
```C++
// 'collection' is of type 'jela::MouseButtons'
if(collection == jela::MouseButtons::Left && collection == jela::MouseButtons::Shift)
	OutputDebugString(_T("Left button and Shift were present in the collection.\n"));
```
Alternatively, you can also do the following, altough not recommended due to less readability:
```C++
jela::MouseButtons buttonsToCheck = 
	static_cast<int>(jela::MouseButtons::Left) | static_cast<int>(jela::MouseButtons::Shift);
// 'collection' is of type 'jela::MouseButtons'
if(collection == buttonsToCheck)
	OutputDebugString(_T("Left button and Shift were present in the collection.\n"));
```

<a id='showmouse'></a>
- ### 🌟 void jela::Engine::ShowMouse(bool show)
When specifying `false`, the mouse will not be visable within the bounds of the game window. 
When specifying `true`, the mouse is shown as usual.

## 10.2 Controller Input<a id='controller-input'></a>
<a id='controller'></a>
- ### 🌟 Class jela::Controller
	The JelA Engine has Controller support implementend for XBox controllers. Most Controller functionality is available via the `ENGINE` object. Each controller has its own controller index which represents the players. Index 0 is player 1, index 1 is player 2 and so on. You can plug in up to 4 different controllers. 
	Here are some public controller feautures:

	- ### 🌟 Enum Class jela::Controller::Button<a id='controllerbutton'></a>
	The Controller::Button Enum Class contains following values:
	```C++
	enum class Button
	{
		DpadUp,
		DpadDown,
		DpadLeft,
		DpadRight,
		Start,
		Back,
		LeftThumb,
		RightThumb,
		LeftShoulder,
		RightShoulder,
		A,
		B,
		X,
		Y
	};
	```
	The value correspond to their buttons as shown on following image:
	
	<img width="600" height="355" alt="xbox-Controller_layout" src="https://github.com/user-attachments/assets/34b1f8ba-09cb-41db-a613-f1e40f7ac96f" />


	- ### 🌟 static int jela::Controller::AmountOfConnectedControllers()<a id='amountofconnectedcontrollers'></a>
	This static function returns the number of currently connected controllers.
	```C++
	int nrOfConnectedController = jela::Controller::AmountOfConnectedControllers();
	```

<a id='addcontroller'></a>
- ### 🌟 void jela::Engine::AddController()
Adds a `jela::Controller` object to the Controller container. When a `jela::Controller` object gets created, i receives its controller index, based on how many controllers were already created. When the max amount of 4 is already reached, the function will log a warning.

> [!NOTE]
> Note that, when plugging in a controller, it might take up to 5 seconds before the system recognises and processes your controller.

<a id='popcontroller'></a>
- ### 🌟 void jela::Engine::PopController()
Removes and destroys the last added `jela::Controller` from the controller container. So if the max amount of controllers was reached, then the last added controller, thus player 4, will be removed.

<a id='popallcontrollers'></a>
- ### 🌟 void jela::Engine::PopAllControllers()
Removes and destroys all the `jela::Controller` objects.
 
<a id='isanycontrollerbuttonpressed'></a>
- ### 🌟 bool jela::Engine::IsAnyControllerButtonPressed() const
Returns whether one of the connected controllers has a button pressed, a joystick moved or a trigger used. The function is called right before [`Game::HandleControllerInput()`](#handlecontrollerinput), [`Game::Tick()`](#tick) and [`Game::Draw()`](#draw) are called, to determine whether the keyboard is active or not ([`IsKeyboardActive()`](#iskeyboardactive)). If it returns `true`, the keyboard is not active. This is handy for when you want to e.g. change UI based on which input type is active, keyboard or controller.

<a id='buttondownthisframe'></a>
- ### 🌟 bool jela::Engine::ButtonDownThisFrame(jela::Controller::Button button, uint8_t controllerIndex) const
Returns whether the specified `jela::Cotroller::Button` was down this frame on the specified controller. So when the button is held down, the function will return `true` only once, the moment it was pressed.
`controllerIndex` should range from 0 to 3.

It is recommended to use this function in [`Game::HandleControllerInput()`](#handlecontrollerinput).
> [!NOTE]
> There is nothing stopping you from using it elsewhere, but it is recommended to use it in [`Game::HandleContollerInput()`](#handlecontrollerinput) since this function doesn't get called if the keyboard is active. Secondly, controller behaviour would we less scattered throughout your code base.

<a id='buttonupthisframe'></a>
- ### 🌟 bool jela::Engine::ButtonUpThisFrame(jela::Controller::Button button, uint8_t controllerIndex) const
Returns whether the specified `jela::Cotroller::Button` was up this frame on the specified controller. `controllerIndex` should range from 0 to 3.

It is recommended to use this function in [`Game::HandleControllerInput()`](#handlecontrollerinput).
> [!NOTE]
> There is nothing stopping you from using it elsewhere, but it is recommended to use it in [`Game::HandleContollerInput()`](#handlecontrollerinput) since this function doesn't get called if the keyboard is active. Secondly, controller behaviour would we less scattered throughout your code base.

<a id='buttonpressed'></a>
- ### 🌟 bool jela::Engine::ButtonPressed(jela::Controller::Button button, uint8_t controllerIndex)  const
Returns whether the specified `jela::Cotroller::Button` is currently held down on the specified controller. `controllerIndex` should range from 0 to 3.

It is recommended to use this function in [`Game::HandleControllerInput()`](#handlecontrollerinput) or [`Game::Tick()`](#tick).

<a id='vibratecontroller'></a>
- ### 🌟 void jela::Engine::VibrateController(int strengthPercentage, uint8_t controllerIndex) const
Vibrates both motors of the specified controller based on a strength from 0 to 100.  You can stop the vibration by specifying a strength percentage of 0.

<a id='getcontrollerjoystickvalue'></a>
- ### 🌟 jela::Vector2f jela::Engine::GetControllerJoystickValue(bool leftJoystick, uint8_t controllerIndex) const
Returns a `jela::Vector2f` holding the x and y value of the specified joystick on the specified controller. These values are scaled to a range from 0.f to 1.f.
When the deadzone has been set via [`jela::Engine::SetJoystickDeadzone()`](#setjoystickdeadzone), the values will stay zero if deadzone has not been crossed. For example: If you have set the deadzone to 30%, the values will equal to 0.0f or range from 0.3f to 1.0f.

<a id='getcontrollertriggervalue'></a>
- ### 🌟 float jela::Engine::GetControllerTriggerValue(bool leftTrigger, uint8_t controllerIndex) const
Returns how far the specified trigger is pressed on the specified controller. This value is scaled to a range from 0.f to 1.f.
When the deadzone has been set via [`jela::Engine::SetTriggerDeadzone()`](#settriggerdeadzone), the values will stay zero if deadzone has not been crossed. For example: If you have set the deadzone to 30%, the values will equal to 0.0f or range from 0.3f to 1.0f.

<a id='setjoystickdeadzone'></a>
- ### 🌟 void jela::Engine::SetJoystickDeadzone(bool left, int percentage, uint8_t controllerIndex)
Sets the deadzone value of the specified joystick on the specified controller. When specifying the percentage, keep in mind it should range from 0 to 100.

A deadzone specifies a range in which input is not registered. This is useful because it ignores slight movements or imperfections that a joystick or trigger can have when it's not touched.  

![deadzone (Custom)](https://github.com/user-attachments/assets/ba3ef936-914d-496f-ae6a-d4f720a750cb)


<a id='settriggerdeadzone'></a>
- ### 🌟 void jela::Engine::SetTriggerDeadzone(bool left, int percentage, uint8_t controllerIndex)
Sets the deadzone value of the specified trigger on the specified controller. When specifying the percentage, keep in mind it should range from 0 to 100.

A deadzone specifies a range in which input is not registered. This is useful because it ignores slight movements or imperfections that a joystick or trigger can have when it's not touched.  

# 11.0 Observers<a id='observers'></a>
The Observer pattern is a way of sending messages to a certain object in a non-coupled manner.
Some object has a subject that notifies all objects, implementing the observer interface, that are registered to it.
- ### 🌟 class jela::Observer<a id='observer'></a>
	Represent the (templated) Observer interface. Inheret from this and implement the interface to create an observer.
	- ### 🌟 virtual void jela::Observer::Notify(Args...  args)<a id='notify'></a>
	In this function, you implement the behaviour that needs to be executed upon notification of the Subject. `Args` is a templated type. With `Args` you can determine which information needs to be passed through. See [Usage Example](#observers-usage-example).
	- ### 🌟 virtual void jela::Observer::OnSubjectDestroy(jela::Subject<Args...>* pSubject)<a id='onsubjectdestroy'></a>
	This function will be executed when the Subject, that has the observer registered, gets destroyed.
- ### 🌟 class jela::Subject<a id='subject'></a>
	Represent the templated message/event that notifies all the observers that are registered to it.
	- ### 🌟 void jela::Subject::AddObserver(jela::Observer\<Args... \>* pObserver)<a id='addobserver'></a>
	Registers an Observer to the Subject by keeping a pointer to the object. `Args` is a templated type.
	- ### 🌟 void jela::Subject::RemoveObserver(jela::Observer\<Args... \>* pObserver)<a id='removeobserver'></a>
	Removes the registered Observer from the Subject by removing the pointer to the object. `Args` is a templated type.
	- ### 🌟 void jela::Subject::NotifyObservers(Args...  args)<a id='notifyobservers'></a>
	Notifies all the Observers that are registered to the Subject. Information is passed through the arguments of the function.
- ### 🌟 Usage Example<a id='observers-usage-example'></a>
This is a generic usage example to showcase how to use the Observer's and Subject's functionality. You can paste this code in a new project to test for yourself (make sure to add the Observer.h file).

```C++
#include "Observer.h"
#include "windows.h"
#include "tchar.h"

#include <vld.h>

class Player;

class HUD final : public jela::Observer<int, Player*>
{
public:
	//...
	~HUD()
	{
		OutputDebugString(_T("Hud destructor start (HUD class).\n"));
		for (auto& pSubject : m_PointersToUsedSubjects)
		{
			pSubject->RemoveObserver(this);        
			OutputDebugString(_T("Observer Removed (HUD class).\n"));
		}
		OutputDebugString(_T("Hud destructor end (HUD class).\n"));
	}
	virtual void Notify(int score, Player* notifyingPlayer)  override
	{
		if (score > m_Highscore) m_Highscore = score;
		m_PlayerWithHighscore = notifyingPlayer;
		OutputDebugString(_T("Notify (HUD class).\n"));
	}
	virtual void OnSubjectDestroy(jela::Subject<int, Player*>* pSubject)  override
	{
		std::erase(m_PointersToUsedSubjects, pSubject);
		OutputDebugString(_T("OnSubjectDestroy (HUD class).\n"));
	}

	void SaveSubject(jela::Subject<int, Player*>* const pSubject)
	{
		m_PointersToUsedSubjects.emplace_back(pSubject);
		OutputDebugString(_T("Subject saved (HUD class).\n"));
	}

private:
	int m_Highscore{};
	Player* m_PlayerWithHighscore{};

	std::vector<jela::Subject<int, Player*>*> m_PointersToUsedSubjects{};
	//...
};

class Player final
{
public:
    
	Player(HUD* pObserver)
	{
		m_OnPickUp.AddObserver(pObserver);
		OutputDebugString(_T("Observer added (Player class).\n"));
		pObserver->SaveSubject(&m_OnPickUp);
	}
	~Player() { OutputDebugString(_T("Player destroyed (Player class).\n")); }
	// ...
	void PickUp(/*...*/)
	{
		//...
		int points{ 50 };
		m_OnPickUp.NotifyObservers(points, this);
		OutputDebugString(_T("Pick Up (Player class).\n"));
	}
private:
	jela::Subject<int, Player*> m_OnPickUp{};
};

int main()
{
	// Using 'new' and 'delete' only for demo purposes.

	HUD* hud = new HUD{};
	Player* player1 = new Player{ hud };
	Player* player2 = new Player{ hud };

	//...

	delete player1; // Shows OnSubjectDestroy
	delete hud;     // Shows removal of Observer from the Subjects

	// Shows no issues even though Observer is destroyed.
	player2->PickUp();
	delete player2; 
}
```
```
OUTPUT:

Observer added (Player class).
Subject saved (HUD class).
Observer added (Player class).
Subject saved (HUD class).
Player destroyed (Player class).
OnSubjectDestroy (HUD class).
Hud destructor start (HUD class).
Observer Removed (HUD class).
Hud destructor end (HUD class).
Pick Up (Player class).
Player destroyed (Player class).
```
> [!WARNING]
> Subjects store pointers to the registered Observers. When the Observers end up being stored in a container that dynamically resizes, the pointers to the Observers can become invalid.
> There are 2 things you can do if you really want Observers stored in a container:
> 1. Store the Observers as ```std::unique_ptr```'s in the container and let the Subject receive the pointer to the Observer object.
> ```C++
> std::vector<std::unique_ptr<ImplementedObserver>> m_pObservers{};
> jela::Subject<> m_Subject{};
> //...
> m_pObservers.emplace_back(std::make_unique<ImplementedObserver>());
> m_Subject.AddObserver(m_pObservers.back().get());
> ```
>
> 2. Implement the rule of 5 (move/copy constructors and operators) that updates the Subject.
> ```C++
> // For Example:
> class ImplementedObserver: public Observer<>
> {
> public:
>	ImplementedObserver() : Observer<>{} {};
>	virtual ~ImplementedObserver()
>	{
>		for (auto& pSubject : m_pVecSubjects)
>			if(pSubject) pSubject->RemoveObserver(this);
>	}
>
>	ImplementedObserver(const ImplementedObserver& other)
>		: m_pVecSubjects{ other.m_pVecSubjects }
>	{
>		for (auto& pSubject : m_pVecSubjects)
>			if (pSubject) pSubject->AddObserver(this);
>	}
>	ImplementedObserver(ImplementedObserver&& other) noexcept
>		: m_pVecSubjects{ std::move(other.m_pVecSubjects)}
>	{
>		for (auto& pSubject : m_pVecSubjects)
>		{
>			if (pSubject)
>			{
>				pSubject->RemoveObserver(&other);
>				pSubject->AddObserver(this);
>			}
>		}
>	}
>	ImplementedObserver& operator= (const ImplementedObserver& other)
>	{
>		for (auto& pSubject : m_pVecSubjects)
>			if (pSubject) pSubject->RemoveObserver(this);
>
>		m_pVecSubjects = other.m_pVecSubjects;
>		for (auto& pSubject : m_pVecSubjects)
>			if (pSubject) pSubject->AddObserver(this);
>	}
>	ImplementedObserver& operator= (ImplementedObserver&& other) noexcept
>	{
>		for (auto& pSubject : m_pVecSubjects)
>			if (pSubject) pSubject->RemoveObserver(this);
>
>		m_pVecSubjects = std::move(other.m_pVecSubjects);
>		for (auto& pSubject : m_pVecSubjects)
>		{
>			if (pSubject)
>			{
>				pSubject->RemoveObserver(&other);
>				pSubject->AddObserver(this);
>			}
>		}
>	}
>
> private:
>	std::vector<Subject<Args...>*> m_pVecSubjects{};
> };
> ```

# 12.0 Utils<a id='utils'></a>

- ### 🌟 enum class jela::utils::Intersections<a id='Intersections'></a>
When a line intersects certain shapes, it can result in a view different ways in terms of intersections. A line can have 2, 1 or 0 intersections with most shapes. This enum class is used in some of the utils functions.
```C++
enum class Intersections
{
    Double,
    One,
    None
};
```
- ### 🌟 float jela::utils::Distance(const jela::Point2f& p1, const jela::Point2f& p2)<a id='distance'></a>
```C++
// All overloads
float jela::utils::Distance(float x1, float y1, float x2, float y2);
float jela::utils::Distance(const jela::Point2f& p1, const jela::Point2f& p2);
```
Returns the distance between the two specified points.
> [!NOTE]
> This function uses `sqrtf()` inside, which can be heavy in extreme cases.

- ### 🌟 bool jela::utils::IsPointInRect(const jela::Point2f& p, const jela::Rectf& r)<a id='ispointinrect'></a>
Returns whether the specified point lies within or on the boundaries of the specified rectangle. 

- ### 🌟 bool jela::utils::IsPointInCircle(const jela::Point2f& p, const jela::Circlef& c)<a id='ispointincircle'></a>
Returns whether the specified point lies within or on the boundaries of the specified circle. 

- ### 🌟 bool jela::utils::IsPointInEllipse(const jela::Point2f& p, const jela::Ellipsef& e)<a id='ispointinellipse'></a>
Returns whether the specified point lies within the boundaries of the specified Ellipse. 

- ### 🌟 bool jela::utils::IsOverlapping(const jela::Point2f& point1, const jela::Point2f& point2, const jela::Circlef& c)<a id='isoverlapping-linecircle'></a>
Returns whether the line segment, made from the two specified points, overlaps the area of the specified circle.

- ### 🌟 bool jela::utils::IsOverlapping(const jela::Point2f& point1, const jela::Point2f& point2, const jela::Ellipsef& e)<a id='isoverlapping-lineellipse'></a>
Returns whether the line segment, made from the two specified points, overlaps the area of the specified ellipse.
> [!NOTE]
> This function uses `sqrtf()` inside, which can be heavy in extreme cases.

- ### 🌟 bool jela::utils::IsOverlapping(const jela::Point2f& point1, const jela::Point2f& point2, const jela::Rectf& r)<a id='isoverlapping-linerect'></a>
Returns whether the line segment, made from the two specified points, overlaps the area of the specified rectangle.

- ### 🌟 bool jela::utils::IsOverlapping(const jela::Rectf& r1, const jela::Rectf& r2)<a id='isoverlapping-rectrect'></a>
Returns whether the two specified rectangles are overlapping eachother.

- ### 🌟 bool jela::utils::IsOverlapping(const jela::Rectf& r, const jela::Circlef& c)<a id='isoverlapping-rectcircle'></a>
Returns whether the specified rectangle is overlapping the specified circle.

- ### 🌟 bool jela::utils::IsOverlapping(const jela::Circlef& c1, const jela::Circlef& c2)<a id='isoverlapping-circlecircle'></a>
Returns whether the two specified circles are overlapping eachother.

- ### 🌟 jela::Point2f jela::utils::ClosestPointOnLine(const jela::Point2f& point, const jela::Point2f& linePointA, const jela::Point2f& linePointB)<a id='closestpointonline'></a>
Returns the closest point on the line segment to the specified point. The line segment is made from the two specified line points. 
```C++
const float pointRadius{ 3.f };
const float lineThickness{ 1.5f };
jela::Point2f randomPoint{ 650.f,150.f };
jela::Point2f closestPoint{ jela::utils::ClosestPointOnLine(randomPoint, m_Point1, m_Point2) };

ENGINE.SetColor(RGB(255, 255, 255)); // White
ENGINE.DrawLine(m_Point1, m_Point2, lineThickness);
ENGINE.FillCircle(jela::Circlef{ m_Point1, pointRadius });
ENGINE.FillCircle(jela::Circlef{ m_Point2, pointRadius });
ENGINE.FillCircle(jela::Circlef{ randomPoint, pointRadius });

ENGINE.SetColor(RGB(0, 255, 0)); // Green
ENGINE.FillCircle(jela::Circlef{ closestPoint, pointRadius });
```
<img width="193" height="136" alt="Screenshot 2025-08-20 221602" src="https://github.com/user-attachments/assets/9bf44e60-7dfa-493e-8ed4-af4225affe61" /> <img width="180" height="132" alt="Screenshot 2025-08-20 221610" src="https://github.com/user-attachments/assets/c758a212-916e-4d47-a8b4-db38725804c8" /> <img width="186" height="141" alt="Screenshot 2025-08-20 221617" src="https://github.com/user-attachments/assets/634c4d5d-55a1-48c7-a430-04d0f40a473a" /> <img width="227" height="133" alt="Screenshot 2025-08-20 221628" src="https://github.com/user-attachments/assets/c21c8632-ed81-45ec-8168-b5c2f051ea78" />

- ### 🌟 float jela::utils::DistPointLineSegment(const jela::Point2f& point, const jela::Point2f& linePointA, const jela::Point2f& linePointB)<a id='distpointlinesegment'></a>
Returns the distance from the specified point to the closest point on the line segment, made from the specified line points.

> [!NOTE]
> - This function uses `sqrtf()` inside, which can be heavy in extreme cases.
> - Also see [`jela::utils::ClosestPointOnLine`](#closestpointonline).

- ### 🌟 bool jela::utils::IsPointOnLineSegment(const jela::Point2f& point, const jela::Point2f& linePointA, const jela::Point2f& linePointB, float epsilon = FLT_EPSILON)<a id='ispointonlinesegment'></a>
Returns whether the specfied point lies on the line segment, made from the two specified line points.
Internally, a cross product is performed to determine whether the vectors pointing to the point are parallel (see image). If so, the result is equal to 0. `epsilon` determines a slight margin to account for floating point errors. So instead of checking for 0, we look at the range of [-`epsilon`, +`epsilon`].

<img width="160" height="71" alt="Screenshot 2025-08-20 223109" src="https://github.com/user-attachments/assets/35227b50-cb3a-40d9-b3f8-f4470c776537" />

- ### 🌟 jela::utils::Intersections jela::utils::IntersectEllipse(const jela::Ellipsef& e, const jela::Vector2f& line, const jela::Point2f& origin, std::pair\<jela::Point2f, jela::Point2f\>& intersections)<a id='intersectellipse'></a>
Returns whether the infinite line, made from the specified vector and origin, intersects the perimeter of the specified ellipse twice, once or zero times. The intersection points will be passed to the `intersections` argument. An invalid intersection point is represented with `FLT_MAX` given to the x and y values.

> [!NOTE]
> This function uses `sqrtf()` inside, which can be heavy in extreme cases.

Here you can see the results displayed. No intersections, one intersection and two intersections, in that order:

<img width="270" height="121" alt="Screenshot 2025-08-21 122621" src="https://github.com/user-attachments/assets/eec61e64-1e73-47e2-a068-282999b14f01" /> <img width="283" height="119" alt="Screenshot 2025-08-21 122636" src="https://github.com/user-attachments/assets/32089e79-6f2c-4826-a9ea-d0ed36436941" /> <img width="291" height="113" alt="Screenshot 2025-08-21 122646" src="https://github.com/user-attachments/assets/6d457a36-2c19-4986-888e-a0ddadf46ab9" />

- ### 🌟 jela::utils::Intersections jela::utils::IntersectEllipseLineSegment(const jela::Ellipsef& e, const jela::Point2f& point1, const jela::Point2f& point2, std::pair\<jela::Point2f, jela::Point2f\>& intersections)<a id='intersectellipselinesegment'></a>
Returns whether the line segment, made from the specified line points, intersects the perimeter of the specified ellipse twice, once or zero times. The intersection points will be passed to the `intersections` argument. An invalid intersection point is represented with `FLT_MAX` given to the x and y values.

> [!NOTE]
> This function uses `sqrtf()` inside, which can be heavy in extreme cases.

Here you can see the results displayed. No intersections, one intersection and two intersections, in that order:

<img width="271" height="150" alt="Screenshot 2025-08-21 124948" src="https://github.com/user-attachments/assets/05bc6cbb-010e-4d05-aa46-72154de1a02f" /> <img width="282" height="161" alt="Screenshot 2025-08-21 124959" src="https://github.com/user-attachments/assets/252097f5-fe9f-4312-8e82-50db8613ec5b" /> <img width="296" height="161" alt="Screenshot 2025-08-21 125017" src="https://github.com/user-attachments/assets/106699f0-ad20-408a-8c91-b1186619f24e" />

- ### 🌟 jela::utils::Intersections jela::utils::IntersectCircle(const jela::Circlef& circle, const jela::Vector2f& line, const jela::Point2f& origin, std::pair\<jela::Point2f, jela::Point2f\>& intersections)<a id='intersectcircle'></a>
Returns whether the infinite line, made from the specified vector and origin, intersects the perimeter of the specified circle twice, once or zero times. The intersection points will be passed to the `intersections` argument. An invalid intersection point is represented with `FLT_MAX` given to the x and y values.

> [!NOTE]
> This function uses `sqrtf()` inside, which can be heavy in extreme cases.

Here you can see the results displayed. No intersections, one intersection and two intersections, in that order:

<img width="194" height="169" alt="Screenshot 2025-08-21 155142" src="https://github.com/user-attachments/assets/a3078644-b345-4c3f-ac40-e85b3016e97b" /> <img width="194" height="173" alt="Screenshot 2025-08-21 155153" src="https://github.com/user-attachments/assets/a4893d8e-5c46-4946-a950-78b8a954d291" /> <img width="210" height="166" alt="Screenshot 2025-08-21 155211" src="https://github.com/user-attachments/assets/b5bdd151-e8c2-4c86-9ade-f990918e9b4e" />

- ### 🌟 jela::utils::Intersections jela::utils::IntersectCircleLineSegment(const jela::Circlef& circle, const jela::Point2f& point1, const jela::Point2f& point2, std::pair\<jela::Point2f, jela::Point2f\>& intersections)<a id='intersectcirclelinesegments'></a>
Returns whether the line segment, made from the specified line points, intersects the perimeter of the specified circle twice, once or zero times. The intersection points will be passed to the `intersections` argument. An invalid intersection point is represented with `FLT_MAX` given to the x and y values.

> [!NOTE]
> This function uses `sqrtf()` inside, which can be heavy in extreme cases.

Here you can see the results displayed. No intersections, one intersection and two intersections, in that order:

<img width="192" height="168" alt="Screenshot 2025-08-21 155411" src="https://github.com/user-attachments/assets/5166333b-9868-4a25-824d-d7ac66578416" /> <img width="189" height="175" alt="Screenshot 2025-08-21 155426" src="https://github.com/user-attachments/assets/b088a4f6-7000-4bb3-b528-17c71447c6d8" /> <img width="188" height="167" alt="Screenshot 2025-08-21 155437" src="https://github.com/user-attachments/assets/4625842a-4ec8-4e26-a7c2-b9e4755ab429" />

- ### 🌟 bool jela::utils::IntersectLines(const jela::Vector2f& l1, const jela::Point2f& origin1, const jela::Vector2f& l2, const jela::Point2f& origin2)<a id='intersectlines-vectors'></a>
Returns whether the two specified infinite lines, made from the specified vector and their respective specified origin, intersect. When they are parallel, but they are overlapping, the function also returns `true`.

- ### 🌟 bool jela::utils::IntersectLineSegments(const jela::Point2f& p1, const jela::Point2f& p2, const jela::Point2f& q1, const jela::Point2f& q2, float& line1Interpolation, float& line2Interpolation)<a id='intersectlinesegments'></a>
Returns whether the two specified line segments, made from the specified points, intersect.
Even if the function returns false, you can still find the intersection point using the received `line1Interpolation` and `line2Interpolation` values. When the lines are parallel and overlap eachother, `line1Interpolation` and `line2Interpolation` equal to 0.

```C++
const float lineThickness{ 2.f };
const float pointRadius{ 3.f };
jela::Point2f p1{ 800, 400 }, p2{ 870, 420 };
jela::Point2f q1{ 800, 450 }, q2{ 870, 440 };

ENGINE.SetColor(RGB(255, 255, 255));
ENGINE.DrawLine(p1, p2, lineThickness);
ENGINE.DrawLine(q1, q2, lineThickness); // White
ENGINE.FillEllipse(p1, pointRadius, pointRadius); ENGINE.FillEllipse(p2, pointRadius, pointRadius);
ENGINE.FillEllipse(q1, pointRadius, pointRadius); ENGINE.FillEllipse(q2, pointRadius, pointRadius);

float interPolation1{}, interPolation2{};
if (jela::utils::IntersectLineSegments(p1, p2, q1, q2, interPolation1, interPolation2))
	ENGINE.SetColor(RGB(0, 255, 0)); // Green

ENGINE.FillEllipse(p1 + (p2 - p1) * interPolation1, pointRadius, pointRadius);
ENGINE.FillEllipse(q1 + (q2 - q1) * interPolation2, pointRadius, pointRadius); // Exact same result as previous
```
<img width="165" height="102" alt="Screenshot 2025-08-21 163251" src="https://github.com/user-attachments/assets/b752b551-1b67-427a-93c0-382d4b56d7c5" />

Let's change `p2` from `( 870, 420 )` to `( 870, 470 )`:

<img width="143" height="101" alt="Screenshot 2025-08-21 163313" src="https://github.com/user-attachments/assets/f238429a-9ab7-4d4a-8cc5-6f0b1b74c3d9" />

- ### 🌟 jela::utils::Intersections jela::utils::IntersectRectLine(const jela::Rectf& r, const jela::Point2f& p1, const jela::Point2f& p2, std::pair\<jela::Point2f, jela::Point2f\>& intersections)<a id='intersectrectline'></a>
Returns whether the line segment, made from the specified line points, intersects the perimeter of the specified rectangle twice, once or zero times. The intersection points will be passed to the `intersections` argument. An invalid intersection point is represented with `FLT_MAX` given to the x and y values.
When the line lies parallel on one of the sides of the rectangle, `jela::utils::Intersections::None` is returned.

# 13.0 Extra<a id='extra'></a>
- ### 🌟 void jela::Engine::UseSystemFramerate(bool enable)<a id='usesystemframerate'></a>
When `true` is passed, the framerate will be set to the system's framerate. If `false` is passed the program will use the by you specified framerate (given through [`jela::Engine::SetFramerate()`](#setframerate)).
- ### 🌟 void jela::Engine::SetTitle(const tstring& newTitle)<a id='settitle'></a>
Sets the window title. The title is visible at the top of the windowed screen.

```C++
void Game::Initialize()
{
	ENGINE.SetTitle(_T("My own very fun and awesome title!"));
}
```
<img width="311" height="101" alt="Screenshot 2025-08-23 142700" src="https://github.com/user-attachments/assets/a9684e8a-41d0-4569-9cb4-e5cdcf58033e" />

- ### 🌟 void jela::Engine::SetWindowDimensions(int width, int height, bool refreshWindowPos = true)<a id='setwindowdimensions'></a>
Sets the window width and height in pixels. `refreshWindowPos` determines if the windowposition should be recalculated to visualize the window in the middle of the screen.

- ### 🌟 void jela::Engine::SetWindowScale(float scale)<a id='setwindowscale'></a>
Sets the scale by which the window will be scaled. This has no effect on the internal window size. It's purely visual.

- ### 🌟 void jela::Engine::SetFrameRate(int FPS)<a id='setframerate'></a>
Sets the framerate of the update loop. This framerate will NOT be used if you passed `true` to the [`jela::Engine::UseSytemFramerate()`](#usesystemframerate) function.

- ### 🌟 jela::Rectf jela::Engine::GetWindowRect() const<a id='getwindowrect'></a>
Returns the game window origin and size as a `jela::Rectf`.

- ### 🌟 float jela::Engine::GetWindowScale() const<a id='getwindowscale'></a>
Returns the used window scale. See [`jela::Engine::SetWindowScale()`](#setwindowscale).

- ### 🌟 float jela::Engine::GetDeltaTime() const<a id='getdeltatime'></a>
Returns the time between the current frame and the previous frame. Use this to calculate e.g. velocities in [`Game::Tick()`](#tick).

- ### 🌟 float jela::Engine::GetTotalTime() const<a id='gettotaltime'></a>
Returns the total time since the start from the update loop.

# 14.0 Known Issues<a id='known-issues'></a>
- If you want to access the Master Volume of the Audio Service, it requires a file being added to the service. If no file was added, the program crashes since no Volume object has been created. Will be fixed in future versions.

- When an Audio Service has been registered, Visual Leak Detector might report 3 'memory leaks' (18, 138 and 112 bytes). These are allocated in the MMDevAPI. You can ignore these for now, since it have no impact on your development process. If you're experienced with the Windows Media Foundation and you know what causes the issue, don't hesitate to contact me. 