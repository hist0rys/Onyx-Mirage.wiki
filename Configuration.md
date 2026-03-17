# ⚙ Configuration Manual

The Sovereign GUI allows for deep customization of the kernel logic. Below are the details for each parameter.

### 🕒 Capture Delay
* **Range:** 500ms - 5000ms
* **Recommendation:** `1500ms` (Default)
* **Logic:** The kernel calculates a "Flux" variance of ±15% on top of this value to simulate human reaction times. Setting this below `800ms` increases the risk of platform flags.

### 🔗 Discord Webhooks
The script sends real-time captures and session summaries to your Discord.
1. Create a Webhook in your Discord Server (Settings > Integrations).
2. Paste the URL into the **Settings** tab.
3. Use the **Test Webhook** button to verify the tunnel.

### 🎨 GUI Customization
* **Themes:** You can toggle between Sovereign Purple, Emerald, Crimson, and Cyber Blue.
* **Opacity:** Use the slider to make the GUI transparent so it doesn't obstruct your view of the game.

---
[Return to Home](Home)