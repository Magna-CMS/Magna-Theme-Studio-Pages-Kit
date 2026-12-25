# Studio Pages Kit

**[Website](https://magna.jrstudios.dev) · [Documentation](https://magna.jrstudios.dev/docs)**

A theme addon for [Studio](https://github.com/Magna-CMS/Magna-Theme-Studio). It restyles the Magna Pages **Loop** block as a card grid with accent-coloured dates, so lists of pages look native to the theme.

![Loop block before and after the kit](art/01-before-after.png)

## What it is

- One block view (`views/blocks/loop.blade.php`) and one token, **Loop card background** (`#292524`).
- Applies only while Studio is the active theme (`"extends": "magna-cms/theme-studio"`). Under any other theme it does nothing.
- It is also the reference example of a Magna theme addon: `"type": "magna-theme-addon"`, `extends` and `pairsWith` in `theme.json`.
- Everything is escaped and links pass through Magna's URL sanitizer, the same contract as the Loop block's default view. An empty Loop renders nothing.

## How to install

1. Install and activate the Studio theme first (System > Themes > Browse marketplace > Studio > **Get & install**, then **Activate** on the Installed tab). Magna Pages 0.9 or later must already be installed.
2. Back on Browse marketplace, find Studio Pages Kit and choose **Get & install**. A connected Magna Account (**System > Magna Account**) is required.
3. The kit appears under **Theme addons** on the Installed tab. There is nothing to activate: while Studio is active it shows as applied, and any Loop block on your pages renders as a card grid. With another theme active it shows "Waiting for magna-cms/theme-studio" and changes nothing.
4. To see it, add a Loop block (source: Latest pages) to a page in Magna Pages, or import Studio's demo content, which already has one.

Documentation: this README.

## Requirements

- Magna CMS 1.7 or later
- [Magna Pages](https://github.com/Magna-CMS/Magna-Pages) 0.9 or later (the theme renders pages built with it)
- [Studio](https://github.com/Magna-CMS/Magna-Theme-Studio)

## License

MIT. See [LICENSE](LICENSE).
