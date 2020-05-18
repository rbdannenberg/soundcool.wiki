# The Status of Modules Under Development (or Completed)
Fields are:
* **Module Name** - the Soundcool module name
* **Audio** - "prototype" means some Web Audio code implements the functionality of the module, "api" means the class implementing the audio side of the module has been created (e.g. parameters are defined), "devel" means the class implementation is under development, "done" means the audio class is finished.
* **Audio Dev** - initials of developer currently working on this module's audio class.
* **GUI** - "api" means the class implementing the GUI side of the module has been created, "devel" means the class implementation is under development, "done" means the GUI class is finished and integrated with the audio class.
* **GUI Dev** - initials of developer currently working on this module's GUI class.
* **Notes** - typically used to note what's broken or missing. If there are extensive notes, e.g. design specs, analysis of how to draw filter response curves, etc., insert a link to another wiki page.

## Alpha Release Modules 
| Module Name  | Audio | Audio Dev | GUI | GUI Dev | Notes |
|--------------|-------|-----------|-----|---------|-------|
| Delay        | done  |           | done|         |       |
| DirectInput  | done  |           | done|         |       |
| Envelope     | devel |   AJ      |devel|   KZ    | Not usable.       |
| Filter       |       |           |     |         |       |
| Keyboard     |       |           |     |         | Not usable. No spec. Internal synth? WebMidi? Controls what?      |

## Other Modules
| Module Name  | Audio | Audio Dev | GUI | GUI Dev | Notes |
|--------------|-------|-----------|-----|---------|-------|
| Mixer        | done  |           |devel|  done    |       |
| Pan          | done  |           | done |         |       |
| Pitch        | done  |           |     |         | Not usable.      |
| Player       | done  |           |devel|       |       |
| Record       |       |           |     |         |       |
| Routing      |       |           |     |         |       |
| SamplePlayer | devel |   AJ      |devel|  done    |       |
| Scope        |       |           |     |         |       |
| Sequencer    |       |           |     |         |       |
| Signalgen    | done  |           | done|         |       |
| Speakers     | done  |           |     |         | Issue 34      |
| Spectroscope | done  |           | done|         |       |
| Transposer   |       |           |     |         | Issue 13      |
| GranSynth    |       |           |     |         |       |
| Reverb       |       |           |     |         |       |
| Granular Synthesis|  |           |  done | KZ      |       |

