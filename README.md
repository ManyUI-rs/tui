# ManyUI-rs Terminal frontend

Status: **documentation-only initial repository**. This is a proposed component of the ManyUI-rs umbrella, not a release or an implemented migration from ConsoleHub.

The intended text frontend renders the shared local UI over a terminal, serial or virtual console and translates keyboard input into session events. Target behavior includes accessible keyboard use and 80 × 24 terminals; no TUI is implemented here yet.

The frontend is not an engine and must not perform privileged machine actions. The existing experimental renderer remains in `manyui-rs` until extraction is coordinated.

The shared [specification](../specification) records the current architecture and the open convergence decision. Ownership, extraction, product wiring and compatibility are subject to coordination with the affected product owners. Nothing here changes the current Installer or product installations.

Licence: MIT; see [LICENSE](LICENSE).
