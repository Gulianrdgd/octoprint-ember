# Ember for OctoPrint

A compact dark theme for OctoPrint: slate panels, warm orange accents, no wasted space. It covers the main page, all tabs, the settings dialog and phones.

Made for OctoPrint 2.0.3 with the [UI Customizer](https://plugins.octoprint.org/plugins/uicustomizer/) plugin.

## Install

1. Install **UI Customizer** from the Plugin Manager and restart OctoPrint.
2. Log in as admin and open your browser's console.
3. Paste the contents of `install.js` and press Enter. It first downloads a backup of your current UI Customizer settings.
4. Reload the page.

Never paste code into a console without reading it. `install.js` only saves UI Customizer settings.

**Only want the styling?** Paste `ember.css` into the custom CSS field of UI Customizer and keep your own layout.

## Change it

The colors and spacing are variables at the top of `ember.css`. After a change, run `python3 build.py` to update `install.js`.

## Good to know

- The layout includes tabs for Dashboard, PrettyGCode and Bed Visualizer. It was only tested with those installed.
- Some plugins bring their own settings layout and may look slightly different.
- The font, Barlow Semi Condensed, loads from Google Fonts. Remove the first line of `ember.css` if you don't want that.

## License

MIT
