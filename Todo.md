## In-progress tasks (5)
* Basic string compression/hashing/interning + follow up refactor where string ids are used
* Move aspect ratio / viewport code over to Renderer, rather than handling it in Window!
* Implement a data-driven GameEntity system (with spawners and schemas). _note: I've gone with an in-class macro approach, although it is limited. A better approach might be to write code that writes code, but that goes against the bare-bones nature of Ossium as it'd require an external program to generate stuff so I'm avoiding that for the time being._
* Create some graphical and UI components
* General code cleanup/review

## Main focus (3)
* Implement missing intersection tests (basic collision detection)
* Debug drawing of primitives (this in addition to the current Draw() methods); requires some sort of caching system so they are always drawn on top.
* Memory manager with pool allocation; although technically an optimisation, I love the idea of seeing _exactly_ how much memory everything is using because that's pretty rad.

***

## Backlog (16)
* Composite animations/animator clips; animations consisting of multiple individual animations.
* Feature: Flat 2D texture mapping to any polygon
* Feature: Bezier-curve based tweening system
* Refactor event system (ideally use something similar to the input system, with custom event handlers and event structures; this would be pretty optimal and easier to work with in code. Potentially generate event structs from CSV file or something)
* Refactor: Service locator?
* Create basic localisation system for strings and OSS_Text (explore Unicode support), probably using CSV files
* Refactor ECS (possibly use SFINAE for method detection? CRTP will not be possible, as it is not generic enough)
* Create some simple random utility classes/functions
* Improve the Text class by implementing multi-line (text wrapping) support as well as Right-To-Left text support
* Implement a basic callback event system
* Investigate implementation and use of CVars in quake-based game engines; would it be beneficial to use a similar system?
* Create an SDK application interfacing with Ossium
* Modify the audio system to support linear volume and dB levels in addition to the current normalised logarithmic scale
* Refactor serialisation
* Input system: 'analog' states (e.g. gamepad joystick axis values).
* Write up initial documentation for engine (note: to be done for the 1.0 release)

***
## Optimisations (0)

***

## Continuous-Tasks (3)
* Create unit tests for all modules
* Use more namespaces!
* Replace pointers with const references where appropriate, e.g. Render() methods that require a Renderer instance

***

### Completed tasks (20):
* Replace OSS_Timer and OSS_TimeLine - either combine functionality of the two or place in a single file
* Remove all 'OSS_' prefixes and implement namespace ossium {} instead
* Create a renderer class supporting rendering layers and culling
* Add copy constructors where needed and refactor code
* Serialization system
* Texture atlas import and export
* Implement basic ECS
* Implement a game event broadcasting/messaging system
* Implement CSV spreadsheet import/export
* Implement game events generator (maybe a GUI utility... or maybe not! Pure CSV possible?) _note: I went with a pure CSV format, but I will likely make further changes_
* Configurable aspect ratio of the render viewport
* Implement control mapping and player I/O interface
* Investigate audio streaming with pure SDL as SDL_mixer only supports a single music channel, and smooth crossfades without intensive memory consumption would be nice.
_Note: I will continue to use SDL_mixer due it's simplicity; true dynamic crossfading will require loading of music into memory rather than streaming however._
* Implement a sound controller class for music and SFX
* Refactor ECS to support multiple instances
* Major Refactor: Renderer and all graphic classes (Texture, StateSprite, TexturePack, Primitives etc.). I'd advise myself to use a similar pattern to that which I used for the ECS and Input systems perhaps, unless there is a better way of allowing expansion. _note: I went with a pure virtual method to keep things simple but flexible_
* Basic animation system (timeline, state transitions?)
* Refactor the input system to allow definition of methods that can be used as actions, rather than plain old functions.
* Normalise naming conventions in terms of capitalisation (PascalCase for classes and methods, camelCase for members and variables). _note: exceptions include CircularBuffer, Tree, and some functions declared in basics.h._
* Create a functor class for implementing generic callbacks
