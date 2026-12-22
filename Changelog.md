# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-webui-state-manager-neo/releases).

## v0.0.8 - Everything Stays In Place

- **Other tabs no longer open pushed down on Forge Neo** - when you left txt2img or img2img, the bar with the checkpoint and preset selectors grew to the height of the window for a moment. [Infinite Image Browsing](https://github.com/zanllp/sd-webui-infinite-image-browsing) measured its place right then and stayed at the bottom of the page; now it fills its tab every time
- **No empty gap above the tabs on tall screens** - the same bar could also stay stretched on txt2img, with the panel open or closed
- **The panel follows you back to txt2img on reForge** - after you opened img2img once, the panel stayed there and txt2img was left without it

## v0.0.7 - Startup Config That Sticks

- **The startup config stays applied on Forge Neo** - Forge Neo applies its UI preset when the page loads, a moment after State Manager has applied the startup config, and sampler, schedule type, steps and CFG went back to the preset's. For a few seconds after it is applied, a field the WebUI changes on its own is set again; Undo still goes back to the screen before the startup config
- Nothing changes once you click or type on the page, and nothing changes on reForge, which does not reapply a preset at load

## v0.0.6 - Steps, CFG And Size On Forge Neo

- **Steps, CFG, Shift, sampler, schedule type, width and height are saved again on Forge Neo** - current Forge Neo leaves these controls out of the settings State Manager reads, so on a fresh install (or a clean `ui-config.json`) configs were saved and applied without them. Shift (Distilled CFG on Flux) is kept per tab and for the Hires fix. Hires steps, Hires CFG, Hires resize, Hires sampler and Hires schedule type come back too
- **Configs you saved before keep working as they did** - applying one of them leaves steps, CFG and size as they are, since it never recorded them; save it again to include them

## v0.0.5 - Runs On reForge

- **Works on reForge** - Save Config, Apply Config, Undo, History and Startup Config now work on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Gradio 6), including dropdowns, the Hires fix and Refiner sections and img2img settings applied before the img2img tab is opened
- **The panel shows up on the right tab** - on reForge it no longer appears under img2img while you are on txt2img (reForge names that tab "txt2media")
- **Tidy tab row** - the Configs, History and Settings tabs stay on one row on Gradio 6
- Forge Neo works as before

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
