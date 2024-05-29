# Introduction

# Callback list
## getStartBlock
```angelscript
const GameBlock@ const getStartBlock(const GameChallenge@ challenge);
```
## onTick
```angelscript
void onTick(TrackManiaRace@ race);
```
## onBindInputEvent
```angelscript
bool onBindInputEvent(TrackManiaRace@ race, BindInputEvent@ inputEvent, uint eventTime);
```
## onVehicleInputEvent
```angelscript
void onVehicleInputEvent(TrackManiaRace@ race, VehicleInputEvent@ inputEvent, uint eventTime);
```
## onVehicleCollision
```angelscript
bool onVehicleCollision(TrackManiaRace@ race, PhysicalContact@ physicalContact);
```
## onChat
```angelscript
void onChat(TrackManiaRace@ race, TrackManiaPlayer@ player, const string&in message);
```
## onStart
```angelscript
void onStart(TrackManiaRace@ race);
```
## onCheckPoint
```angelscript
void onCheckPoint(TrackManiaRace@ race, GameBlock@ checkPointBlock);
```
## onLap
```angelscript
void onLap(TrackManiaRace@ race, GameBlock@ finishBlock);
```
## onFinish
```angelscript
void onFinish(TrackManiaRace@ race, GameBlock@ finishBlock);
```
## onTunnelDataReceived
```angelscript
void onTunnelDataReceived(TrackManiaRace@ race, const ReadableStream&in stream);
```
## onFrame
```angelscript
void onFrame(TrackManiaRace@ race, GameCamVal& camVal);
```
## onTriggerGroupCondition
```angelscript
bool onTriggerGroupCondition(TrackManiaRace@ race, TriggerGroup@ triggerGroup, GameBlock@ triggerBlock);
```
## onTriggerGroupEnter
```angelscript
void onTriggerGroupEnter(TrackManiaRace@ race, TriggerGroup@ triggerGroup, GameBlock@ triggerBlock);
```
## onTriggerGroupInside
```angelscript
void onTriggerGroupInside(TrackManiaRace@ race, TriggerGroup@ triggerGroup, GameBlock@ triggerBlock);
```
## onTriggerGroupLeave
```angelscript
void onTriggerGroupLeave(TrackManiaRace@ race, TriggerGroup@ triggerGroup);
```
## onParameterSetCall
```angelscript
void onParameterSetCall(TrackManiaRace@ race);
```

# Class list
## class string
``string`` is an object representation of text.
### Functions
```angelscript
~string();
string();
string(const string&in other);
int find(const string&in value) const;
int findLast(const string&in value) const;
string& slice(int start);
string& slice(int start, int end);
string& remove(uint start);
string& remove(uint start, uint count);
string opAdd(bool value) const;
string opAdd(int8 value) const;
string opAdd(int16 value) const;
string opAdd(int value) const;
string opAdd(int64 value) const;
string opAdd(uint8 value) const;
string opAdd(uint16 value) const;
string opAdd(uint value) const;
string opAdd(uint64 value) const;
string opAdd(float value) const;
string opAdd(double value) const;
string opAdd(const string&in value) const;
string& opAddAssign(bool value);
string& opAddAssign(int8 value);
string& opAddAssign(int16 value);
string& opAddAssign(int value);
string& opAddAssign(int64 value);
string& opAddAssign(uint8 value);
string& opAddAssign(uint16 value);
string& opAddAssign(uint value);
string& opAddAssign(uint64 value);
string& opAddAssign(float value);
string& opAddAssign(double value);
string& opAddAssign(const string&in value);
string& opAssign(const string&in value);
bool opEquals(const string&in value) const;
```
### Fields
```angelscript
/* Length of the text */
const uint length;
```
## class Nat3
``Nat3`` is a set of three unsigned integers for the X, Y and Z axis.
### Methods
```angelscript
Nat3();
Nat3(uint value);
Nat3(uint x, uint y, uint z);
```
### Fields
```angelscript
/* X Axis */
uint x;
/* Y Axis */
uint y;
/* Z Axis */
uint z;
```
## class Vec2
``Vec2`` is a set of two floats for the X and Y axis.
### Methods
```angelscript
Vec2();
Vec2(float v);
Vec2(float x, float y);
Vec2 opAdd(const float&in value) const;
Vec2 opSub(const float&in value) const;
Vec2 opMul(const float&in value) const;
Vec2 opDiv(const float&in value) const;
Vec2 opAdd(const Vec2&in value) const;
Vec2 opSub(const Vec2&in value) const;
Vec2 opMul(const Vec2&in value) const;
Vec2 opDiv(const Vec2&in value) const;
Vec2& opAddAssign(const float&in value);
Vec2& opSubAssign(const float&in value);
Vec2& opMulAssign(const float&in value);
Vec2& opDivAssign(const float&in value);
Vec2& opAddAssign(const Vec2&in value);
Vec2& opSubAssign(const Vec2&in value);
Vec2& opMulAssign(const Vec2&in value);
Vec2& opDivAssign(const Vec2&in value);
bool opEquals(const Vec2&in value) const;
string toString() const;
float angle(const Vec2&in value);
float distance(const Vec2&in value);
float dot(const Vec2&in value);
```
### Fields
```angelscript
/* X Axis */
float x;
/* Y Axis */
float y;
```
## class Vec3
``Vec3`` is a set of three floats for the X, Y and Z axis.
### Methods
### Fields
## class Mat3
``Mat3`` is a representation of the 3x3 matrix.
### Methods
### Fields
## class Iso4
``Iso4`` is a representation of the 3x3 matrix with the position component.
### Methods
### Fields
## class Quat
``Quat`` is a representation of the quaternion.
### Methods
### Fields
## class Color
``Color`` is a set of four floats in <0, 1> range for the red, green, blue and alpha color components.
### Methods
### Fields
## class ReadableStream
``ReadableStream``
### Methods
### Fields
## class WritableStream
``WritableStream``
### Methods
### Fields
## class array<T>
``array``
### Methods
### Fields
## class GameCamVal
``GameCamVal``
### Methods
### Fields
## class FuncKeysReal
``FuncKeysReal``
### Methods
### Fields
## class PlugBitmap
``PlugBitmap``
### Methods
### Fields
## class MediaTrackerBlock
``MediaTrackerBlock``
### Methods
### Fields
## class MediaTrackerTrack
``MediaTrackerTrack``
### Methods
### Fields
## class MediaTrackerClip
``MediaTrackerClip``
### Methods
### Fields
## class MediaTrackerClipGroup
``MediaTrackerClipGroup``
### Methods
### Fields
## class MediaTrackerClipPlayer
``MediaTrackerClipPlayer``
### Methods
### Fields
## class BlockGroup
``BlockGroup``
### Methods
### Fields
## class BlockSettings
``BlockSettings``
### Methods
### Fields
## class GameBlockState
``GameBlockState``
### Methods
### Fields
## class GameBlock
``GameBlock``
### Methods
### Fields
## class ParameterSet
``ParameterSet``
### Methods
### Fields
## class TriggerGroup
``TriggerGroup``
### Methods
### Fields
## class GameChallenge
``GameChallenge``
### Methods
### Fields
## class HmsStateDyna
``HmsStateDyna``
### Methods
### Fields
## class HmsDyna
``HmsDyna``
### Methods
### Fields
## class VehicleCarTuning
``VehicleCarTuning``
### Methods
### Fields
## class VehicleCarTunings
``VehicleCarTunings``
### Methods
### Fields
## class VehicleCar::SimulationWheel::RealTimeState
``VehicleCar::SimulationWheel::RealTimeState``
### Methods
### Fields
## class VehicleCar::SimulationWheel::State
``VehicleCar::SimulationWheel::State``
### Methods
### Fields
## class VehicleCar::SimulationWheel
``VehicleCar::SimulationWheel``
### Methods
### Fields
## class VehicleCar::VehicleCarState
``VehicleCar::VehicleCarState``
### Methods
### Fields
## class VehicleCar::Engine
``VehicleCar::Engine``
### Methods
### Fields
## class VehicleMaterial
``VehicleMaterial``
### Methods
### Fields
## class VehicleCar
``VehicleCar``
### Methods
### Fields
## class TrackManiaLocalPlayer
``TrackManiaLocalPlayer``
### Methods
### Fields
## class TrackManiaPlayer::CheckPointTimeScore
``TrackManiaPlayer::CheckPointTimeScore``
### Methods
### Fields
## class TrackManiaPlayer
``TrackManiaPlayer``
### Methods
### Fields
## class PickerGame
``PickerGame``
### Methods
### Fields
## class PickerCustom
``PickerCustom``
### Methods
### Fields
## class TrackManiaRaceNet
``TrackManiaRaceNet``
### Methods
### Fields
## class TrackManiaRace
``TrackManiaRace``
### Methods
### Fields
## class BindInputEvent
``BindInputEvent``
### Methods
### Fields
## class VehicleInputEvent
``VehicleInputEvent``
### Methods
### Fields
## class PhysicalContact
``PhysicalContact``
### Methods
### Fields
## class Console
``Console``
### Methods
### Fields
## namespace Math
### Functions
```angelscript
int abs(int i);
float abs(float f);
float sin(float f);
float asin(float f);
float cos(float f);
float acos(float f);
float tan(float f);
float atan(float f);
float atan2(float y, float x);
float exp(float f);
float pow(float x, float y);
float sqrt(float f);
float log(float f);
float log2(float f);
float log10(float f);
float floor(float f);
float ceil(float f);
float round(float f);
int min(int x, int y);
uint min(uint x, uint y);
float min(float x, float y);
double min(double x, double y);
int max(int x, int y);
uint max(uint x, uint y);
float max(float x, float y);
double max(double x, double y);
int clamp(int value, int min, int max);
uint clamp(uint value, uint min, uint max);
float clamp(float value, float min, float max);
double clamp(double value, double min, double max);
bool isNaN(float x);
bool isInfinite(float x);
uint rand(uint min, uint max);
float rand(float min, float max);
float degToRad(float deg);
float radToDeg(float rad);
```
### Fields
```angelscript
/* PI number */
double PI;
/* The lower maximum value for the ``int`` type */
int INT32_MIN;
/* The upper maximum value for the ``int`` type */
int INT32_MAX;
/* The lower maxiumum value for the ``int64`` type */
int64 INT64_MIN;
/* The upper maximum value for the ``int64`` type */
int64 INT64_MAX;
/* The maximum value for the ``uint`` type */
uint UINT32_MAX;
/* The maximum value for the ``uint64`` type */
uint64 UINT64_MAX;
```