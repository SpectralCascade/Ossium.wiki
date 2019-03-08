## In-progress tasks
* General code cleanup/review

## Main focus:
* Implement a data-driven GameEntity system (with spawners and schemas)
* Create some graphical and UI components
* Refactor serialisation
* Implement missing intersection tests

***

## Backlog:
* Composite animations/animator clips; animations consisting of multiple individual animations.
* Feature: Flat 2D texture mapping to any polygon
* Feature: Bezier-curve based tweening system
* Refactor event system (ideally use something similar to the input system, with custom event handlers and event structures; this would be pretty optimal and easier to work with in code. Potentially generate event structs from CSV file or something)
* Refactor: Service locator?
* Create basic localisation system for strings and OSS_Text (explore Unicode support), probably using CSV files
* OPTIMISATION: Memory manager - pool allocation
* OPTIMISATION (investigation): Benchmark std::string. Would it be best to use another string class implementation?
* OPTIMISATION: Refactor tree.h to perform hashed string comparisons (maybe CRC-32?), and use iteration instead of recursion
* OPTIMISATION: Basic string compression/hashing/interning
* Refactor ECS (possibly use SFINAE for method detection? CRTP will not be possible, as it is not generic enough)
* Create some simple random utility classes/functions
* Improve the Text class by implementing multi-line (text wrapping) support as well as Right-To-Left text support
* Implement a basic callback event system
* Investigate implementation and use of CVars in quake-based game engines; would it be beneficial to use a similar system?
* Create an SDK application interfacing with Ossium
* Modify the audio system to support linear volume and dB levels in addition to the current normalised logarithmic scale
* Normalise naming conventions in terms of capitalisation (PascalCase for classes and methods, camelCase for members and variables).
* Write up initial documentation for engine (note: to be done for the 1.0 release)

***

## Continuous-Tasks
* Create unit tests for all modules
* Use more namespaces!
* Replace pointers with const references where appropriate, e.g. Render() methods that require a Renderer instance

***

### Completed tasks:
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