# Studio Pages Kit

A theme addon for [Studio](https://github.com/Magna-CMS/Magna-Theme-Studio). It restyles the Magna Pages **Loop** block as a card grid with accent-coloured dates, so lists of pages look native to the theme.

![Loop block before and after the kit](art/01-before-after.png)

## What it is

- One block view (`views/blocks/loop.blade.php`) and one token, **Loop card background** (`#292524`).
- Applies only while Studio is the active theme (`"extends": "magna-cms/theme-studio"`). Under any other theme it does nothing.
- It is also the reference example of a Magna theme addon: `"type": "magna-theme-addon"`, `extends` and `pairsWith` in `theme.json`.
- Everything is escaped and links pass through Magna's URL sanitizer, the same contract as the Loop block's default view. An empty Loop renders nothing.

## Install

**From the marketplace:** in your Magna admin go to **Themes → Browse marketplace**, find **Studio Pages Kit** and choose **Get & install** (it is free; you need a connected Magna Account). It is added to your Magna Account and installed in one step.

**From a zip:** download the release zip from GitHub and upload it with **Themes → Upload theme**.

There is nothing to activate: an installed addon applies whenever the theme it extends is active.

## Requirements

- Magna CMS 1.7 or later
- [Magna Pages](https://github.com/Magna-CMS/Magna-Pages) 0.9 or later (the theme renders pages built with it)
- [Studio](https://github.com/Magna-CMS/Magna-Theme-Studio)

## License

MIT. See [LICENSE](LICENSE).
