# Add a materials list

Add `notes/materials.txt` listing three materials used on site, one per line.

Done means: the file exists, lists three materials, and `sh check.sh` passes.
Verify: `sh check.sh` exits 0 and `wc -l < notes/materials.txt` prints 3.
