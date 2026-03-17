# ⚯ Troubleshooting & Diagnostics

If the **Onyx Mirage** kernel is not performing as expected, follow these diagnostic steps before reaching out to support.

### 🖼️ GUI & Visual Issues
* **Logo is Missing/Broken:** * Ensure your internet connection is stable. The logo is pulled from a high-speed CDN. 
    * If you are using a VPN, some providers block image hosting sites. Try whitelisting `postimg.cc`.
* **Minimize/Open Feature is Stuck:**
    * This is usually caused by a script conflict. Ensure you aren't running multiple versions of Onyx Mirage at once.
    * **Fix:** Refresh the page (`F5`). The GUI state resets on every page load for security.
* **UI is Cut Off or Too Large:**
    * Check your browser zoom level. Press `Ctrl + 0` to reset zoom to 100%.

### ⚡ Capture & Detection
* **Rain Button Not Being Clicked:**
    * **Language Settings:** Ensure your site language is set to **English**. The kernel looks for "Join" or "Claim" text.
    * **Ad-Blockers:** Some aggressive ad-blockers (like uBlock Origin) may intercept the script's "Trusted Click" events. Try disabling them for the site.
* **"Intercept Lock" Active:**
    * If you see "FLUX: Intercepting..." in your logs but nothing happens, the script has a built-in 8-second safety cooldown to prevent double-claiming. Wait for the next rain.

### 🔑 Authentication & Licensing
* **"Bound to Other Device" Error:**
    * Our licenses are HWID (Hardware ID) locked. If you changed your PC or browser, your ID has changed.
    * **Fix:** Contact a Founder in the [Support Discord](https://discord.gg/eShfZ6Rj6V) for a HWID Reset.
* **"Invalid Key":**
    * Ensure there are no accidental spaces at the beginning or end of your key when pasting.
    * Check the **Sovereign Status** in the Discord to see if your key tier is currently active.

---

### 🛠️ Advanced: Force Reset
If the GUI is completely broken or settings won't save:
1.  Open your browser console (`F12`).
2.  Type `localStorage.clear();` and press Enter.
3.  Go to the **Console** tab and look for any red errors mentioning `GM_getValue`.
4.  Reinstall the script from the **[[Installation-Guide]]**.

[Return to Home](Home)