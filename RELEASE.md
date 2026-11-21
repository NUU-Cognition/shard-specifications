# 0.2.6

- An archived spec stays in its folder (NUU Flint Task 1362). `sk-spec-archive` only sets the status `archived` on the root spec and on each section, and moves no file. `folders:` has no `Mesh/Archive/Specs/` entry, and the type file has no `Archive` row. The templates `tmp-spec-root-v0.1` and `tmp-spec-section-v0.1` accept the status `archived`.

# 0.2.4

- The dependency on the Flint shard accepts any version (`"@nuucognition/flint": ""`), so the shard works with Flint 0.3.x and with Flint 0.4.0 (NUU Flint Task 1129).

# 0.1.0

- Initial shard scaffold
