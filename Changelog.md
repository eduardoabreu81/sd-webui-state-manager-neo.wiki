# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-webui-state-manager-neo/releases).

## v0.0.4 - Size, Hires and Distilled CFG on Forge Neo 2.31

- **Width and height are saved and restored again** on Forge Neo 2.31, which leaves them, the hires controls and Distilled CFG out of its own list of settings
- **Works on translated interfaces**, such as Korean, where finding these controls by their label failed

## v0.0.3 - Reliable Application and Portable Configs

- Sampler, steps and schedule type resolve through live Forge controls in txt2img and img2img
- CFG Scale and Denoising Strength keep explicit compatibility fallbacks
- **Save Config** opens an inline name field: Enter saves, Escape or Cancel closes it
- Save confirmation waits for successful storage; failed saves keep existing configs intact
- Automatic version history remains enabled when saving changes to an existing config
- Complete config application waits for options and reports applied, unavailable and failed fields
- **Undo** restores values captured before the last complete application, including options
- **Export JSON** shares an individual config with its original effective values
- **Import JSON** previews values and compatibility, then saves a new config without overwriting or applying it
- Unavailable choices are skipped when exposed by the host; numeric and boolean comparisons correctly detect differences
- Narrow modal layouts accommodate the application feedback and import controls

## v0.0.2 - Version History UX

- **Config overwrite creates version history** — each Save Changes archives the previous state into History
- **History version cards are preview-first** — click a card to preview, use Restore to apply
- **Vertical version list** with compact summary and change count per version
- **History startup layout is stable** — no horizontal flash on first load
- **Last version card no longer clipped** at the bottom of the list
- **Schedule Type support** improved in save/restore inspector coverage

## v0.0.1 - Forge Neo Baseline

- Fixed initialization race issues on Forge Neo
- Fixed undefined preview values in key generation fields
- Added missing Hires CFG fields to capture/restore flow
- Sampling and batch values fixed in previews
- Negative Prompt capture reliability improved
- Hires Distilled CFG Scale covered for txt2img/img2img
