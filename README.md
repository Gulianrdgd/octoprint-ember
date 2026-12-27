# Ember, a compact dark theme for OctoPrint

Ember is a dark theme for [OctoPrint](https://octoprint.org), the web interface for 3D printers. I made it because the standard interface had too many buttons and too much empty space for me.

![Ember dark theme for OctoPrint, showing the control tab, print state and temperature graph](images/octoprint-dark-theme-control.jpg)

Your print state and files are on the left, the tabs are in the middle, and the temperature and gcode stay in view on the right. The settings dialog and dropdowns are dark too, and there is a layout for phones.

| Temperature | Settings |
|---|---|
| ![OctoPrint temperature graph in the Ember dark theme](images/octoprint-dark-theme-temperature.jpg) | ![OctoPrint settings dialog in the Ember dark theme](images/octoprint-dark-theme-settings.jpg) |

<img src="images/octoprint-dark-theme-mobile.jpg" width="260" alt="Ember dark theme for OctoPrint on a phone">

## Install

You need the [UI Customizer](https://plugins.octoprint.org/plugins/uicustomizer/) plugin. I made Ember on OctoPrint 2.0.3 and haven't tried other versions.

1. Install UI Customizer from the Plugin Manager and restart OctoPrint.
2. Log in as admin and open your browser's console.
3. Paste the contents of [`install.js`](install.js) and press Enter. It downloads a backup of your UI Customizer settings, then replaces them.
4. Reload the page.

Read `install.js` before you paste it, as you should with any script that goes into a console. It only changes UI Customizer's settings.

To keep your own layout, skip the script and paste [`ember.css`](ember.css) into the custom CSS field of UI Customizer.

## Change the colors

The colors and spacing are CSS variables at the top of `ember.css`. `--heat` is the orange and `--bg` is the background. Run `python3 build.py` afterwards to update `install.js`.

## Known quirks

- The layout has tabs for Dashboard, PrettyGCode and Bed Visualizer. I only tested it with those installed.
- The "Print temperature" panel in the screenshots is a separate plugin, [Temp Override](https://github.com/Gulianrdgd/OctoPrint-TempOverride). It also colors the large temperature graph orange and blue.
- Plugins with their own settings layout can look a bit off.
- The font (Barlow Semi Condensed) loads from Google Fonts. Remove the first line of `ember.css` if you don't want that.

Ember is not affiliated with OctoPrint.

## License

[MIT](LICENSE)
