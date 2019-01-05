## In-progress tasks
* Replace C++17 code with my own C++11 implementation (this holds for the events system as only that uses C++17 at present - specifically the Variant class)
* Implement a sound controller class for music and SFX
* Create unit tests for all modules

## Main focus:
* Implement control mapping and player I/O interface
* Implement missing intersection tests
* Refactor serialisation
* Implement a data-driven GameEntity system (with spawners and schemas)
* Write up initial documentation for engine

***

## Backlog:
* Normalise naming conventions in terms of capitalisation (full camel case at all times, or what?)
* Create basic localisation system for strings and OSS_Text (explore Unicode support), probably using CSV files
* OPTIMISATION (investigation): Benchmark std::string. Would it be best to use another string class implementation?
* OPTIMISATION: Refactor tree.h to perform hashed string comparisons (maybe CRC-32?), and use iteration instead of recursion
* OPTIMISATION: Basic string compression/hashing/interning
* Refactor ECS (possibly use SFINAE for method detection? CRTP will not be possible, as it is not generic enough)
* Create some simple random utility classes/functions
* Improve the Text class by implementing multi-line (text wrapping) support as well as Right-To-Left text support
* Memory managers - stack and heap preallocation, etc.
* Implement a basic callback event system
* Investigate implementation and use of CVars in quake-based game engines; would it be beneficial to use a similar system?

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
