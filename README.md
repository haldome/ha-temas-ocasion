<p align="center"><img src="images/hero.png" alt="Haldome occasion themes" width="100%"></p>

# 🎄 Occasion themes for Home Assistant

**Your dashboard dresses up by itself** — Christmas, Halloween, birthdays, local holidays and the four seasons — on **every phone and tablet at once**, with no per-device settings.

*🇪🇸 [Resumen en español abajo](#-en-español).*

## ✨ What you get

- **15 dark themes**: a base theme plus Christmas, Halloween, Birthday, New Year's Eve, Valentine's Day, Three Kings, the four seasons and a few Spanish holidays.
- **A blueprint** that reads a calendar and switches the theme for the whole house at 00:01. No calendar event? It picks the theme of the current season (southern hemisphere supported).
- **Zero maintenance**: adding a new occasion = adding an event to a calendar.

| 🎃 Halloween | 🍂 Autumn · real rain |
|---|---|
| <img src="images/halloween.png"> | <img src="images/autumn-rain.png"> |
| 🥂 **New Year's Eve** | ☀️ **Summer · sunny** |
| <img src="images/new-years-eve.png"> | <img src="images/summer-sun.png"> |

<p align="center"><img src="images/christmas-snow.png" width="300"><br><sub>On a phone: it's snowing outside, so it snows on the dashboard ❄️</sub></p>

> The garlands, snow, rain and lightning in the screenshots come from a custom card layer that reacts to the **real weather**. It is not part of this release (yet) — the themes and the blueprint work with any dashboard.

## 🚀 Install

1. **Themes** — copy [`themes/haldome_occasions.yaml`](themes/haldome_occasions.yaml) to `/config/themes/` (you need `frontend: themes: !include_dir_merge_named themes` in `configuration.yaml`) and run the action **`frontend.reload_themes`**.
2. **Calendar** — create a **Local Calendar** (Settings → Devices & services → Add integration → *Local Calendar*), e.g. «Occasions».
3. **Blueprint** — import it:

   [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhaldome%2Fha-temas-ocasion%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhaldome%2Foccasion_theme.yaml)

   and create an automation from it, choosing your calendar.
4. **Every user**: *Profile → Theme →* **«Use default theme»**. ⚠️ This is the step everybody misses (see lessons below).

## 📅 Tag your days

Create events (yearly if you want) and put this in the **description**:

```
theme: Haldome Christmas · priority: 1
```

| Event | Dates | Description |
|---|---|---|
| 🎄 Christmas | Dec 1 → Jan 6 | `theme: Haldome Christmas · priority: 1` |
| 🎃 Halloween | Oct 25 → 31 | `theme: Haldome Halloween · priority: 1` |
| 🎂 Someone's birthday | that day | `theme: Haldome Birthday · priority: 2` |
| 🥂 New Year's Eve | Dec 31 → Jan 1 | `theme: Haldome New Year's Eve · priority: 2` |

If two events overlap, **the highest priority wins** (a birthday during Christmas still gets its party).

## 🧠 Three lessons that will save you an evening

1. **The theme lives in each user's profile.** If a user picked a theme by hand, the server can't change it. Ask everyone to choose *«Use default theme»* once.
2. **Don't listen to `themes_updated`** in an automation that calls `frontend.set_theme`: setting the theme fires the event again → infinite loop. Listen to the `reload_themes` service call instead (the blueprint does).
3. **CSS variables cross the shadow DOM.** That's why a theme can tint custom cards without touching their code — give your cards `var(--my-accent, #fallback)` and let each theme define it.

## 🇪🇸 En español

Tu panel de Home Assistant **se viste solo** según el día —Navidad, Halloween, cumpleaños, fiestas locales y estaciones— en **todos los móviles y tablets a la vez**. Incluye 15 temas oscuros y un *blueprint* que lee un calendario y cambia el tema de toda la casa a las 00:01. Instalación: copia el fichero de temas, crea un calendario local, importa el blueprint y, en cada usuario, pon *Perfil → Tema →* **«Utilizar el tema por defecto»**.

---
<sub>Made with care by <a href="https://github.com/haldome">Haldome</a> · MIT License · Feedback and ideas welcome in Issues.</sub>
