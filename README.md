# PlyElementOrderBerth

[配布ZIPをダウンロード](./PlyElementOrderBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility conversion for a narrow PLY 1.0 profile. When a file declares a face block before the vertex block, move both the existing vertex declaration block and its associated existing data block before the face blocks. The header still describes the physical data order, all original vertex records, all face indices, property declarations, comments in the prefix, and every byte of both element blocks stay intact. No mesh export, re-indexing, triangulation, value conversion or topology modification.

PLY's format describes element-data order by its header declaration order. Some applications expect vertex-first even when the declared order and payload agree. A preliminary synthetic compatibility check found a legacy VTK 9.3 reader could not complete the alternate-order import; vertex-first worked. This release **does not reopen alternate-order originals or restored files in either native reader**. It validates canonical candidates and independent vertex-first references, only. Original synthetic inputs use the .plydata extension to reduce accidental native import. Convert them with this tool before opening the candidate.ply. Do not use the restored originals as native-reader test inputs.

日本語（配布ZIP内: README.ja.md） · Diagram（配布ZIP内: docs/order.svg） · Verification（配布ZIP内: docs/verification.md）

## Use
Python 3.10+ standard library only.

~~~sh
python3 ply_element_order_berth.py check examples/native/le-rgb-quad/source.plydata
python3 ply_element_order_berth.py fix examples/native/le-rgb-quad/source.plydata fixed
python3 ply_element_order_berth.py restore fixed/candidate.ply fixed/receipt.json restored.plydata
~~~

Choose a new output directory and absent restore destination. READY = reorder possible, NOOP = already vertex-first, HOLD exit 2 = unsupported/ambiguous. Successful fix writes candidate.ply, receipt.json and report.json. Original file is never overwritten. Receipt records original order and source/candidate SHA-256; inverse block exchange reproduces the exact original. Receipt is not a backup of a lost candidate or an authentication signature.

## Supported profile

PLY 1.0 ASCII (one terminated text line per record), binary little-endian or binary big-endian. Only one vertex and one face element, both nonempty. Vertex properties: x/y/z (float or double), optional complete nx/ny/nz (float or double), optional complete RGB (uchar red/green/blue), all in any declared order. Face property exactly list uchar int vertex_indices, 3–255 distinct in-range indices per face. Header ASCII LF/CRLF, simple nonreferencing comments in prefix only; no obj_info, unknown or external-looking comments, comments between element blocks, extra properties or unknown elements. Fixed maximum 32 MiB, 500,000 vertices, 500,000 faces, 2,000,000 corner references, 65,536-byte header and 8,192-byte text line. Finite bounded scalars and exact body length. No geometry-quality guarantee, topology repair or support for arbitrary PLY variants.

## Evidence

- 1,080 independent cases (360 per format; 864 READY/216 NOOP), 43,910 vertices, 16,569 faces, 139,377 face corners; 1,350,804 vertex-body bytes, 521,858 face-body bytes and 210,290 element declaration bytes all exact; 2,154,591 original bytes restored. 43 invalid inputs and 9 receipt/tampered candidate checks held.
- Actual normalized candidate and independent reference: VTK 9.3.20240617 and Blender 4.3.2 each 36 imports, 18 cases. Exact positions and ordered faces; VTK RGB 12 cases and normals 6 exact, Blender RGB 12 cases recovered original 8-bit values on rounding (max difference 0.007447541 in byte units, tolerance <0.5), imported custom normals 6 exact. 120 vertices / 36 faces / 120 corners per variant set. No original or restored files opened through these release native tests.

~~~sh
sh tests/verify_release.sh replay
~~~

Full replay needs Python with VTK (default /usr/bin/python3, override VTK_PYTHON) and Blender. Core has no extra dependency. Native validation accepts only independently verified vertex-first candidate/reference paths. Replays all original synthetic examples, including source/restoration through the converter alone, and compares generated files byte-for-byte. Other reader versions or mesh data not covered. No real assets, textures, recordings, audio or personal data. MIT original code and synthetic examples.
