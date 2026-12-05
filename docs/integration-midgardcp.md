# MidgardCP – what RustyGRF should offer (planned)

MidgardCP (`~/Dev/MidgardCP`, web control panel for rAthena, `MIT OR Apache-2.0`) will use `rgrf-core` and
`rgrf-formats` as an **optional** library dependency (Cargo feature `rustygrf` in `midgard-assets`) to import item icons,
collection images, minimaps, mob sprites and `itemInfo` texts from a client folder, and to render character previews
(paperdoll). Details: MidgardCP `docs/06-assets-and-rendering.md` and `docs/07-ecosystem.md`.

Needed before MidgardCP milestone M5 (not urgent, no change to existing behaviour):

| # | Change | State |
|---|---|---|
| R1 | `rgrf-core` public client file system: open a client folder, use `dataini::DataIni` (exists since `97245f7`), resolve a path over all archives and loose files with the measured client rules (lowest index wins, archives beat loose files); `read`, `exists`, `list(prefix)`. Today the resolution lives in `rgrf-cli/src/client_cmd.rs` | open |
| R2 | `rgrf-formats::character`: resolve job, sex, hair, hair colour, headgear view ids, garment, weapon, shield to SPR/ACT/PAL paths through the client Lua tables (`jobidentity`, `jobname`, `accessoryid`, `accname`, `spriterobename`, `weapontable`), plus the per-direction layer order; then draw with `render::render_parts`. Reference: zrenderer `RESOLVER.md` (MIT, zhad3) | open |
| R3 | `rgrf export-assets --client <dir> --out <zip>`: icons, collection images, minimaps, mob stills, `itemInfo` as JSON, in the MidgardCP asset-pack format (`manifest.json` v1, defined in MidgardCP docs/06 §3) | open |
| R4 | `itemInfo*.lub` → structured JSON (`identifiedDisplayName`, `identifiedDescriptionName[]`, `slotCount`, `ClassNum`, `costume`) | open |
| R5 | A stable, documented library API (SemVer, `#[non_exhaustive]` on public enums) so MidgardCP can pin a git revision without breakage | open |
