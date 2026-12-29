## Faster, more reliable scans

This release combines the Ritual refinements from private 0.5.8 with a deeper overnight recognition and performance pass.

- **Ritual:** better recognition of dim, small and shifted item icons, with a guarded alignment recovery. The 38-icon matching benchmark is approximately **2.2× faster**; 603/756 known controlled icon variants were recognized correctly (587/756 in 0.5.8).
- **Stash:** roughly **2× faster** tab recognition with identical classification results on 42 reference and negative images. Prices remain limited to visibly occupied slots.
- **Remnants:** recover damaged reward names from the same manually captured frame, checking the quantity and identity before accepting a price. The price design remains unchanged.
- **Rune Chain:** regression-tested gold crowns, two-rune combinations, priority/price tie-breaks and recorded active effects.

### Download
Both Windows x64 downloads contain the same application. Unzip the portable version or use the installer. No additional runtime is needed.

111 main tests and 46 subtests passed, plus a separate overlapping Stash-reference suite (8 main / 120 subtests). Full available race test, Linux and Windows vet, cross-build and installer-content verification passed. Benchmark times are isolated offline stages, not end-to-end Windows gameplay latency. Native Windows/PoE 2 testing remains open. Similar unknown art, unreadable quantities and variable gear may be unpriced or incorrectly identified; no claim of perfect recognition.

**Windows security note:** The builds are unsigned. Microsoft Defender SmartScreen or Smart App Control may warn or block them. Use the official GitHub downloads, verify SHA-256 checksums, and keep protections enabled. Report exact detections through Issues.

Manual scan only, configurable Alt+F by default. No game inputs or process-memory reads. The public market source is unchanged.
