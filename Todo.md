## In-progress tasks
* Implement CSV spreadsheet import/export
* Implement game events generator
* Implement a game event broadcasting/messaging system
* Create unit tests for all modules
* Implement a basic callback event system
* Investigate implementation and use of CVars in quake-based game engines; would it be beneficial to use a similar system?

## Main focus:
* Refactor serialisation
* Implement a data-driven GameEntity system (with spawners and schemas)
* Implement control mapping and player I/O interface
* Implement a sound controller class for music and SFX
* Create basic localisation system for strings and OSS_Text (explore Unicode support), probably using CSV files

***

## Backlog:
* Write up initial documentation for engine
* OPTIMISATION (investigation): Benchmark std::string. Would it be best to use another string class implementation?
* OPTIMISATION: Refactor tree.h to perform hashed string comparisons (maybe CRC-32?), and use iteration instead of recursion
* OPTIMISATION: Basic string compression/hashing
* Refactor ECS (possibly use SFINAE for method detection? CRTP will not be possible, as it is not generic enough)
* Create some simple random utility classes/functions
* Improve the Text class by implementing multi-line (text wrapping) support as well as Right-To-Left text support
* Memory managers - stack and heap preallocation, etc.

***

### Completed tasks:
* Replace OSS_Timer and OSS_TimeLine - either combine functionality of the two or place in a single file
* Remove all 'OSS_' prefixes and implement namespace ossium {} instead
* Create a renderer class supporting rendering layers and culling
* Add copy constructors where needed and refactor code
* Serialization system
* Texture atlas import and export
* Implement basic ECS