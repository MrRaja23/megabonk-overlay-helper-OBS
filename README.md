# Megabonk Item Helper Overlay

[![Megabonk Overlay Demo](https://via.placeholder.com/800x600?text=Megabonk+Overlay+Demo)](https://example.com/demo) <!-- Replace with actual demo image if available -->

**megabonk-overlay-helper** is a lightweight, transparent OBS-compatible addon designed for *Megabonk* streamers and dedicated players.

It provides a **real-time, searchable reference** for all in-game items, effects, and unlock requirements—without pausing your run or switching tabs. Keep the momentum of your stream alive while having crucial info right at your fingertips!

---

## 🚀 Quick Start: OBS Integration

Follow these steps to set up the Megabonk Item Helper in your streaming software (OBS Studio example; similar for Streamlabs).

### Step 1: Download & Save
- **Download**: Grab the `megabonk_item_helper_overlay.html` file from the [Releases](https://github.com/MrRaja23/megabonk-overlay-helper-OBS/releases) page.
- **Save**: Place it in a permanent spot on your PC (e.g., `C:\OBS Overlays\Megabonk\`).

### Step 2: Add Browser Source in OBS
1. Open OBS Studio.
2. In the **Sources** dock, click the **+** button.
3. Select **Browser**.
4. Name it (e.g., "Megabonk Item Helper") and click **OK**.

### Step 3: Configure the Source
In the **Properties** window:
- ✅ Check **Local file**.
- **File**: Browse to your saved `megabonk_item_helper_overlay.html`.
- **Width**: `400`
- **Height**: `600`
- ✅ Check **Shutdown source when not visible** (saves resources).

Click **OK**.

### Step 4: Position & Interact
- The overlay appears in your scene—drag it to a corner or beside chat/facecam.
- **Use it**: Click to focus the search bar, type an item (e.g., "Chonkplate", "Big Bonk", "Beer")—results pop up instantly!

> 💡 **Pro Tip**: The near-transparent background (`bg-gray-900/95`) blends seamlessly over gameplay. No distractions!

---

## 💻 Tech Stack & Customization

Built as a **single HTML file** for ultimate portability:

- **HTML**: Core structure
- **Tailwind CSS**: Styling & responsiveness (via CDN)
- **JavaScript**: Search logic & item data

### Editing Items
Update the item list by opening `megabonk_item_helper_overlay.html` in a text editor (e.g., VS Code, Notepad++). Modify the `allItems` array in the `<script>` section:

```javascript
const allItems = [
    { name: "Anvil", effect: "Weapon Upgrades can now have +1 stats.", rarity: "Legendary", unlock: "Complete 3 Challenges" },
    // Add new items here! { name: "...", effect: "...", rarity: "...", unlock: "..." },
];
```

Save and reload in OBS. **Share your updates** via PRs to keep this community tool fresh! 🎉

---

## 🤝 Contributing & Support
- Found a bug or new item? [Open an issue](https://github.com/MrRaja23/megabonk-overlay-helper-OBS/issues) or submit a PR.
- Questions? Join the [Megabonk Discord](https://discord.gg/megabonk) or ping me on X [@MrRaja_YT](https://x.com/MrRaja_YT).

**Star this repo** if it helps your streams—happy bonking! 🐶💥

---

*Made with ❤️ for the Megabonk community. Licensed under MIT.*
