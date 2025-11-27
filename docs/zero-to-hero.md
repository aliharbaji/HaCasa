---

# 🚀 Zero-to-Hero Guide for **HaCasa**

HaCasa is a modern, minimalistic Home Assistant dashboard designed to be simple to install, elegant to use, and easy to adapt.
This guide takes you from **zero** (fresh Home Assistant install) to **hero** (HaCasa fully running with your own devices).

---

## 🧰 1. Requirements

Before installing HaCasa, make sure you have:

* Working **Home Assistant** (OS, Supervised, Docker, or HAOS)
* **HACS** installed
* Basic knowledge of entity IDs in Home Assistant

If you need HACS: [https://hacs.xyz/docs/setup/download/](https://hacs.xyz/docs/setup/download/)

---

## 📦 2. Install HaCasa via HACS

1. Open **HACS → Frontend**
2. Click **“Explore & Download Repositories”**
3. Search for **HaCasa**
4. Install the full package
5. Restart Home Assistant

This installs the layout + required custom cards.

---

## 📁 3. Enable YAML Mode for Dashboards

HaCasa uses YAML to ensure consistent, well-structured layouts.

1. Go to **Settings → Dashboards**
2. Click the **⋮ menu → Advanced**
3. Enable **YAML mode**
4. Home Assistant reloads

---

## 🏗️ 4. Create the HaCasa Dashboard

1. Go to **Settings → Dashboards**
2. Click **+ Add Dashboard**
3. Set:

   * **Title:** HaCasa
   * **Icon:** `mdi:home-modern`
   * **Mode:** YAML
4. Choose a filename:

   ```
   ui-hacasa.yaml
   ```
5. Save

---

## 📄 5. Add the HaCasa YAML Layout

Copy the HaCasa YAML layout provided by the project into:

```
config/ui-hacasa.yaml
```

Then refresh the dashboard.

---

## 🔧 6. Replace Placeholders with Your Entity IDs

HaCasa comes with placeholder entities like:

```yaml
light.living_room_main
sensor.living_room_temperature
media_player.tv
switch.coffee_machine
climate.home
```

Replace them with your real entity IDs.

Find them in:
**Settings → Devices & Services → Entities**

You must map:

* Lights
* Climate
* Switches/outlets
* Media players
* Sensors (temp, humidity, energy, motion)
* Any additional cards in your layout

Once done, HaCasa becomes fully functional for *your* home.

---

## 🎨 7. Apply the HaCasa Theme

Themes aren’t mandatory but give HaCasa its signature minimalist look.

To apply:

1. Edit your user profile (bottom left avatar)
2. Select the **HaCasa** theme from the dropdown
3. Reload the dashboard

If themes don’t appear, ensure:

```
frontend:
  themes: !include_dir_merge_named themes/
```

And place the HaCasa theme in your `themes/` folder.

---

## 🧪 8. Validate Everything Works

Run through:

* Toggle lights
* View sensors
* Test media controls
* Check navigation chips
* Inspect room sections
* Ensure energy / climate cards load
* Confirm no yellow “missing card” errors

If errors appear, install missing cards:

**HACS → Frontend → Search for card name**

Common ones include:

* `button-card`
* `mushroom` cards
* `layout-card`
* `card-mod`
* `stack-in-card`

---

## 🛠️ 9. Customizing HaCasa

HaCasa is designed to be modded without breaking updates.

Safe things to customize:

* Room ordering
* Icons
* Chip bar navigation
* Card text / labels
* Which entities appear in each section
* Additional tabs (e.g., “Garden”, “Security”, “Energy”)

Do NOT modify:

* Internal templates
* Core layout structures
* Required includes

Keep it modular for clean updates later.

---

## 🔄 10. Updating HaCasa

When updates are released:

1. Go to **HACS → Frontend → HaCasa → Update**
2. Restart Home Assistant
3. Check the release notes for new features/changes
4. Reapply any local customization if needed

Your main dashboard YAML remains intact.

---

## ❓ Troubleshooting

### **Missing card errors**

Install the card via HACS → Frontend.

### **Blank sections**

Your entity IDs need to be updated.

### **Dashboard won’t load**

Confirm the YAML file path matches the dashboard’s filename.

### **Theme doesn’t apply**

Ensure themes are enabled and stored in the correct folder.

---

## 🎉 Finished

You now have a fully working **HaCasa** dashboard configured for your home.
Clean design, modern UI, fast card interactions — ready for daily use.

---

Good luck and Enjoy!