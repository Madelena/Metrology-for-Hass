![Collage of Screenshots showing the Metro theme in light and dark modes](https://user-images.githubusercontent.com/4341881/177700070-4b96ae79-a9d4-49fd-b373-9afc4b69415d.png)

# Metrology for Home Assistant

Metrology is a practical series of app customizations and redesigns aimed at bringing a bold, clear, and consistent user experience to [various Windows and Android apps](https://github.com/Madelena?tab=repositories&q=Metrology). Its design language is based on [Metro](https://en.wikipedia.org/wiki/Metro_(design_language)) and [Fluent](https://www.microsoft.com/design/fluent/) design systems pioneered by Microsoft Design since the 2010s.

[Home Assistant](https://www.home-assistant.io/) is an open source home automation server that integrates nearly 2000 existing IoT services into one powerful, private, and unified user interface. It is perfect to run on a Raspberry Pi or a local server.

Here is a collection of themes, tweaks, and template buttons to make your Home Assistant look bold, modern, and clean.

**Version 3.0 is the 2026 Edition**, rebuilt for the Home Assistant 2026 frontend. It restyles the built-in cards and dialogs with [UIX](https://uix.lf.technology) instead of card-mod, and it can turn built-in cards into Live Tiles. See [What's New in the 2026 Edition](#whats-new-in-the-2026-edition).

**Discuss this theme on [Home Assistant Community](https://community.home-assistant.io/t/metrology-metro-fluent-windows-themes-for-home-assistant/419530) or [Reddit](https://www.reddit.com/r/homeassistant/comments/ui1uga/theme_metrology_metro_fluent_windows_themes_for/).**

To check out what this theme is capable of, check out my [Home Assistant config](https://github.com/Madelena/hass-config-public).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/madelena)

**✨ Thank you @legovaer and @pbohannon for your generous support! ✨**

## Table of Contents

- [Metro Theme](#metro--fluent-themes)
  - [What's New in the 2026 Edition](#whats-new-in-the-2026-edition)
  - [Screenshots](#screenshots)
  - [How to Install the Theme](#how-to-install-the-theme)
  - [Upgrading from the card-mod Edition](#upgrading-from-the-card-mod-edition)
- [Live Tiles from Built-in Cards](#live-tiles-from-built-in-cards)
- [Live Tile Templates](#live-tile-templates)
- [Credits](#credits)

## Metro + Fluent Themes

Two styles are included in this theme:

<table>
  <tr width="50%">
    <td valign="top">
      <img alt="Metro style example" src="https://user-images.githubusercontent.com/4341881/177698759-1770e1a0-eff4-4f3a-aee3-4643733c450c.png"/>
      <b>Metro</b> style has a more vibrant color contrast, sharp corners, and a true black background great for AMOLED screens. Based on the design of Windows 10.
    </td>
    <td valign="top">
      <img alt="Fluent style example" src="https://user-images.githubusercontent.com/4341881/177698757-b9bffe0e-e9cc-4fb3-8dca-1d07936ec2f7.png"/>
      <b>Fluent</b> style has subtle shades of colors, rounded corners, and background colors adjusted to be easy on eyes. Based on the design of Windows 11.  
    </td>
  </tr>
</table>

### Awesome Features

<table>
  <tr width="50%">
    <td valign="top">
Display your home automation status with distinct and bold typography using Segoe UI or Segoe UI Variable fonts. <img alt="Typography" src="https://user-images.githubusercontent.com/4341881/177691335-311cec05-ee60-4937-a70c-d1b313609da5.png"/></td>
    <td valign="top">
Use Light and Dark Modes natively. Dark Mode has a true black background great for AMOLED screens. <img alt="Light and Dark Modes" src="https://user-images.githubusercontent.com/4341881/177691336-ba4a0aa4-daff-44af-8ed5-9661367e460b.png"/></td>
  </tr>
  <tr width="50%">
    <td valign="top">
Switch between 6 color themes. Also adding new themes is relatively easy thanks to YAML Anchors. <img alt="Color Themes" src="https://user-images.githubusercontent.com/4341881/177691338-82039962-61a9-4b4a-a366-5ae90d932c2f.png"/></td>
    <td valign="top">
Revamp your More Info cards and various system UI screens to look extra clean and slick. <img alt="Systemwide Theming" src="https://user-images.githubusercontent.com/4341881/177691339-a91d58bf-dc01-4f1e-b35f-7478b4dafe61.png"/></td>
  </tr>
</table>

### What's New in the 2026 Edition

- **Rebuilt for Home Assistant 2026.** Colours come from full colour ramps, so every part of the new frontend picks up your theme colour instead of the default blue.
- **UIX instead of card-mod.** Cards, more-info dialogs, the sidebar and the top bar are restyled through UIX, the successor to card-mod.
- **Live Tiles from built-in cards.** Add one class to a Button, Entity, Sensor, Light, Thermostat, Humidifier, Gauge, Media Control, Weather Forecast or Tile card and it becomes a Live Tile. No button-card templates needed. See [Live Tiles from Built-in Cards](#live-tiles-from-built-in-cards).
- **Square tiles in Sections views.** Live Tiles stay square at any width, and section columns are a little narrower so tiles stay tile sized.
- **Display font for headings.** Headings use Segoe UI Variable Display, and body text uses Segoe UI Variable Text.
- **Polished details.** Chart legends with square swatches, square badges and calendar events in Metro, dials that share one look across the Light, Thermostat, Humidifier and Gauge cards, and big numbers in the Entities card.

### Screenshots

These screenshots show the previous edition.

|   |   |   |   |
|--- | --- | ---| ---|
| ![Red Theme (Light)](https://user-images.githubusercontent.com/4341881/177691313-4f6bf40d-9a05-4636-b08f-d59ca16cc42e.png) | ![Orange Theme (Light)](https://user-images.githubusercontent.com/4341881/177691311-ffab9423-6173-4165-ba28-c5ddacf1a347.png) | ![Green Theme (Light)](https://user-images.githubusercontent.com/4341881/177691308-e4515097-e21b-4b51-a7dd-abf07e2a4f30.png) | ![Blue Theme (Light)](https://user-images.githubusercontent.com/4341881/177691303-925e09ef-36df-46cc-9adb-947498371356.png) |
| ![Red Theme (Dark)](https://user-images.githubusercontent.com/4341881/177691313-4f6bf40d-9a05-4636-b08f-d59ca16cc42e.png) | ![Orange Theme (Dark)](https://user-images.githubusercontent.com/4341881/177691310-ad00da0a-ff8d-425b-8745-f9daab17b7ee.png) | ![Green Theme (Dark)](https://user-images.githubusercontent.com/4341881/177691307-5c214876-20e7-4126-92a9-d919ab4f6e26.png) | ![Blue Theme (Dark)](https://user-images.githubusercontent.com/4341881/177691302-43771ae0-4ca2-4147-8df8-844f884caddb.png) |
| ![Device Example (Dark)](https://user-images.githubusercontent.com/4341881/177691318-db533182-101d-466d-9252-8fff32ac3fad.png) Device Example | ![Device Example (Light)](https://user-images.githubusercontent.com/4341881/177691319-96d9bcf7-f1cc-44c6-8801-0686d7d8b328.png) Device Example | ![Binary Sensor Example (Dark)](https://user-images.githubusercontent.com/4341881/177691322-9b8cb693-94b1-48a6-8a2b-fe9350e31100.png) Binary Sensor Example | ![Binary Sensor Example (Light)](https://user-images.githubusercontent.com/4341881/177691323-4470bda0-0946-413e-bfbd-90ebadebdd67.png) Binary Sensor Example | 
| ![Update (Dark)](https://user-images.githubusercontent.com/4341881/177691330-ff03bd31-1985-43a5-ac56-74c703eb7a46.png) Update Example | ![Update (Light)](https://user-images.githubusercontent.com/4341881/177691331-7de1aa64-9f41-463e-a063-ccfdcea7beed.png) Update Example | ![Sensor Example (Dark)](https://user-images.githubusercontent.com/4341881/177691327-92fdad19-b4f9-46bd-979b-188790ca0f9e.png) Sensor Example | ![Sensor Example (Dark)](https://user-images.githubusercontent.com/4341881/177691329-5022abd5-442d-406d-8332-99a3937a880c.png) Sensor Example | 
| ![Settings Example](https://user-images.githubusercontent.com/4341881/177691332-3b69d8d9-d85d-4506-8e11-6404c9451d8d.png) Settings Example | | | |
| | | |

### How to Install the Theme

#### Requirements

- Home Assistant 2026.6 or later.
- [UIX](https://uix.lf.technology), to restyle cards, dialogs and the sidebar and to make Live Tiles. Install it from the Marketplace. Without UIX, the colours and fonts still apply, but cards and dialogs keep their stock look.

#### Install from the Marketplace

1. In Home Assistant, go to Settings -> Marketplace and search for Metrology.
2. Install it, then follow steps 5 to 7 below to pick a theme.
3. For Segoe UI on devices that aren't running Windows, also follow step 4 below. The Marketplace installs only the theme file, not the fonts.

On Home Assistant versions before 2026.11, the Marketplace is HACS. The steps are the same.

#### Install by Hand

You need some way to upload files to your HA server, e.g. the Visual Studio Code or Samba add-ons.

#### Installation

1. If you are new to Home Assistant and its themes, you first need to add this in your configuration.yaml file:
  ```yaml
  frontend:
    themes: !include_dir_merge_named themes
  ```
2. Create a new folder named `themes` under `/config`.
3. Copy [`metro.yaml`](/themes/metro.yaml) to `/config/themes`.
4. (Optional if you want Segoe UI on non-Windows devices) Copy [`style.css`](/www) and the `.ttf` font files in the `/www` folder to `/config/www`.
  - If you are using the Lovelace Dashboard not in YAML mode, go to your Home Assistant Settings -> Dashboards -> Resources and then add `/local/style.css` as a Stylesheet.
    (Note: It might look strange that you had copied the files to `/www` but here you typed `/local`, but HA will handle the path redirection for you so no worries.)
  - If you are using it in YAML mode, add the following to your lovelace resources section:
    ```yaml
      lovelace:
        mode: yaml
        resources:
          - url: /local/style.css
            type: css
    ```
5. Restart Home Assistant to apply the changes, or, if `frontend` was already set up, reload themes from Developer Tools -> YAML. Then go to your Profile page, which is the button where your avatar is at the bottom left.

![Installation Instructions](https://user-images.githubusercontent.com/4341881/177691334-56654b34-b594-4f60-a606-f56ea1591397.png)

6. Under Themes, choose the color you like for the Metro themes.
7. Pick Auto, Light, or Dark Mode for the theme.

Segoe UI font is optional if you are already using Windows. If you are not using Home Assistant, you can download the fonts [here](https://docs.microsoft.com/en-us/windows/apps/design/downloads/#fonts) and upload them along with style.css to your /config/www folder.

### Upgrading from the card-mod Edition

The 2026 Edition replaces `metro.yaml` and keeps the same theme names, so your selected theme carries over. You no longer need card-mod for this theme. Install UIX instead.

If you tried an early 2026 build whose theme names ended in "2026", pick your theme again on your Profile page. Home Assistant falls back to its stock look when a selected theme no longer exists.

## Live Tiles from Built-in Cards

Give a built-in card the `tile` class with UIX to turn it into a Live Tile:

```yaml
type: sensor
entity: sensor.living_room_temperature
graph: line
uix:
  class: tile
```

These cards support it:

| Card | Live Tile layout |
| --- | --- |
| Button, Light, Media Control | Name bottom-left, large icon or dial. Media buttons sit just above the name. |
| Entity, Sensor | Big number top-left, name bottom-left, icon bottom-right. Sensor graphs sit over an accent band. |
| Thermostat, Humidifier, Gauge | A dial centred on the card, with the value in the middle. |
| Weather Forecast | Condition icon and temperature centred, condition bottom-left. |
| Tile | Icon centred, name and state bottom-left. Only with `vertical: true`. |

Add `wide` for a 2:1 tile: `class: tile wide`. On a Weather Forecast card, `wide` instead gives a bigger square tile with the forecast across it.

### Sizes in Sections views

A Live Tile is as tall as three columns are wide per row, so 3×1, 6×2, 9×3 and 12×4 are square. Set the size under Layout in the card editor, or with `grid_options`:

```yaml
grid_options:
  columns: 6
  rows: 2
```

A few things to know:

- Home Assistant sets minimum sizes. A Tile card is at least 6 columns wide, and a Weather Forecast card showing the forecast is at least 3 rows tall. Use 12×4 for a wide Weather Forecast tile.
- Only use the `tile` class on vertical Tile cards. The section grid can't tell whether a Tile card is vertical, so a horizontal one gets stretched.
- Other cards in the same section keep their normal height.

## Live Tile Templates

This is for advanced users only. If you don't know how to edit YAML, this will be rather difficult.

TBD. Includes button-card templates in the form of Live Tiles. Watch this repo for updates.

### Title Card


### Header Card


### Live Tile


### Live Tile Card


### Live Tile Media Player Card


### Mini Graph Card


### Light Group Card


### Light Slider Card


### Hue Scene Card and Card Mini


### How to use wider Live Tiles


### CSS Variables for your custom cards





## Credits

![Creative Commons License](https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png)

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-nc-sa/4.0/).

Additionally, I would appreciate proper credits back to me if redistributed or modified. That would help my livelihood since design is [my career](https://MadelenaMak.com).

The initial code was partially based on the [JuanMTech's AMOLED Theme](https://community.home-assistant.io/t/amoled-blue-theme-juanmtech/164458).
