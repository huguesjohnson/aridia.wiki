This is a list of possible additions to Aridia. This is not called a "roadmap" because there's no prioritization or promise to complete any of it. Volunteers to help implement these features are of course welcome.

# Features found through disassembly
Props to lory1990 for his work on the PSIII disassembly that was used to uncover these items. Please see http://www.romhacking.net/documents/690/ for the full disassembly.
* Button mappings - this is a lot of work but would be really cool, even better if 6-button support is somehow possible
* Which items are removed between generations (very limited options here and it's hard to think of a UI that works)
* In treasure chest tab, allow chests to contain money, including adding the one from the beginning of the game
* Technique power growth
* Rate of random battles
* Which NPCs are in which towns (beta complete, needs more work)
* Enemy group editing (final version) - something like:
* 1. Dropdown to select generation 
* 2. Dynamically populated dropdown to select location
* 3. List of enemy groups for that generation+location combination
* 4. Edit members of the group

# Map editing
* Write code for "Nemesis" compression & decompression
* UI for map editing

# Project structure
* Move MDLib into a new repository and add it as a dependency instead of packaging with Aridia
* Only keep one copy of xdata files (i.e. if DEBUG then path = path to debug file folder)

# Usability Improvements
* Identify the remaining "unknown" palettes
* In Windows 8 Aridia requires administrator permission to run correctly
* Make the UI less ugly in Mono
* Tile editor could resize grid to fit image

# Other
* Test in Windows 10
* Supporting Japanese or Brazilian ROM editing would be a large effort because a) the mapping are different b) the character encodings on the UI need to be addressed and c) would I need to test on the international OS versions too?