# tools

Jagged Alliance 2 v1.13 tool collection

## NPC grid editor

[`npc-grid.py`](npc-grid.py) lists the required location and walk destination for each of the 50 dialogue records in a standard 1,600-byte NPC file or a 1.13 B113 file. It uses only the Python 3 standard library.

Run these examples from the tools directory. Substitute your own input path and choose an unused output filename.

```sh
python npc-grid.py 084.npc
python npc-grid.py 084.npc --require 7 125000 --goto 8 130001 -o edited.npc
```

The first command lists records without writing a file. The second requires the NPC to be at grid 125000 for record 7 and sets the walk destination for record 8 to grid 130001.

- Records run from 0 to 49. Repeat either option to edit several records. Use `-1` to clear a grid.
- A required item takes priority over a required location. The tool rejects setting a location on a record that requires an item.
- Grids can range from 0 to 3,999,999. Check each grid against your map's dimensions.
- Edits require `-o` and an existing output directory. The tool writes a new B113 file and refuses to overwrite any file. Keep the original for older editors.
