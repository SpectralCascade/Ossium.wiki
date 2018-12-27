## In-progress tasks
* Create unit tests for all modules
* Implement a basic callback event system
* Investigate implementation and use of CVars in quake-based game engines; would it be beneficial to use a similar system?

## Incomplete tasks:
* OPTIMISATION (investigation): Benchmark std::string. Would it be best to use another string class implementation?
* OPTIMISATION: Refactor tree.h to perform hashed string comparisons (maybe CRC-32?), and use iteration instead of recursion
* Refactor serialisation
* Create some simple random utility classes/functions
* Refactor ECS (possibly use SFINAE for method detection? CRTP will not be possible, as it is not generic enough)
* Basic string compression/hashing
* Memory managers - stack and heap preallocation, etc.
* Implement a data-driven GameEntity system (with spawners and schemas)
* Implement control mapping and player I/O interface
* Implement a sound controller class for music and SFX
* Write up initial documentation for engine
* Improve the Text class by implementing multi-line (text wrapping) support as well as Right-To-Left text support
* Implement CSV spreadsheet import/export
* Create basic localisation system for strings and OSS_Text (explore Unicode support), probably using CSV files

## Completed tasks:
* Replace OSS_Timer and OSS_TimeLine - either combine functionality of the two or place in a single file
* Remove all 'OSS_' prefixes and implement namespace ossium {} instead
* Create a renderer class supporting rendering layers and culling
* Add copy constructors where needed and refactor code
* Serialization system
* Texture atlas import and export
* Implement basic ECS