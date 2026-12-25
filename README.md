# Average kissing number in dimension three: a second proof of 12.616859

Author: Cyrus White (whiteshade15), with Claude, an AI system by Anthropic. Version 2, 25 December 2026. Not peer reviewed; no specialist has read the proof.
The bound was proved and published first, by D. Yanitski: doi:10.5281/zenodo.25618913 (version 3). The family of packings and the limit value are also due to Yanitski. This folder gives a different proof of the same bound.

- `note.pdf`, `note.md`: the proof.
- `python3 verify1.py`: exact check of the numerical facts used (standard library, instant).
- `python3 verify2.py 1` (or `0`, `2`, `sector`, `corona`): explicit packings, all pairs tested exactly (numpy; seconds to minutes).
