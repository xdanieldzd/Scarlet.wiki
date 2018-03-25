## Style Guidelines

These are a loose set of guidelines regarding naming conventions, comments, etc. in this project. They aren't rigorously enforced, some code already in the project might go against some of them, or the guidelines themselves might go against otherwise common practice, but please follow them regardless.

* Public members, functions, etc. should be named in upper-case CamelCase, i.e. `GetOutputPixelData`.
  * _Private functions_ should be named in upper-case CamelCase, too.
* Private members, etc. should be named in lower-case CamelCase, i.e. `inputPixelData`.
* Comments should be in C-style, i.e. `/* Initialize ImageBinary */`.
  * Comments _intended to be temporary_, specifically TODOs, should be in C++-style, i.e. `// TODO: Can TIDs contain multiple images?`

Additions will be made to this list as necessary.
