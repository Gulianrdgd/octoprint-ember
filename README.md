# Ember: a compact dark theme for OctoPrint

A modern dark mode for [OctoPrint](https://octoprint.org), the web interface for 3D printers. Slate panels, warm orange accents and a layout without wasted space, on desktop and on your phone.

![Ember dark theme for OctoPrint, showing the control tab, print state and temperature graph](images/octoprint-dark-theme-control.jpg)

## Features

- **Compact three-column layout:** print state and files on the left, tabs in the middle, live temperature and gcode on the right
- **The whole interface is styled:** main page, tabs, dropdowns and the settings dialog
- **Works on phones and tablets**
- **Easy to recolor:** all colors and spacing are CSS variables
- **Backs up your current look** before it installs

## Screenshots

| Temperature | Settings |
|---|---|
| ![OctoPrint temperature graph in the Ember dark theme](images/octoprint-dark-theme-temperature.jpg) | ![OctoPrint settings dialog in the Ember dark theme](images/octoprint-dark-theme-settings.jpg) |

<img src="images/octoprint-dark-theme-mobile.jpg" width="260" alt="Ember dark theme for OctoPrint on a phone">

## Install

You need OctoPrint with the [UI Customizer](https://plugins.octoprint.org/plugins/uicustomizer/) plugin. Ember was made on OctoPrint 2.0.3.

1. Install **UI Customizer** from the Plugin Manager and restart OctoPrint.
2. Log in as admin and open your browser's console.
3. Paste the contents of [`install.js`](install.js) and press Enter. It first downloads a backup of your current UI Customizer settings.
4. Reload the page.

Never paste code into a console without reading it. `install.js` only saves UI Customizer settings.

**Only want the dark styling?** Paste [`ember.css`](ember.css) into the custom CSS field of UI Customizer and keep your own layout.

## Change the colors

The variables are at the top of `ember.css`. For example, `--heat` is the orange accent and `--bg` is the background. After a change, run `python3 build.py` to update `install.js`.

## Good to know

- The layout includes tabs for Dashboard, PrettyGCode and Bed Visualizer. It was only tested with those installed.
- The **Print temperature** panel in the screenshots is a separate plugin, [Temp Override](https://github.com/Gulianrdgd/OctoPrint-TempOverride). It also gives the large temperature graph its orange and blue lines.
- Some plugins bring their own settings layout and may look slightly different.
- The font, Barlow Semi Condensed, loads from Google Fonts. Remove the first line of `ember.css` if you don't want that.

Ember is a community theme and is not affiliated with OctoPrint.

## License

[MIT](LICENSE)
