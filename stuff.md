# Among Us Launcher (AUL) — Support Knowledge Base

## About the Project & Developer
- **Project Name:** Among Us Launcher (**AUL**)
- **Developer & Founder:** **Shadow Slime** (<@798464378126467122>)
  - If an issue is critical and needs direct developer attention, ping Shadow Slime using <@798464378126467122> (renders as @ShadowSlime in Discord so users can click and DM if needed).
  - **Note on patience:** Shadow Slime works on this project alone and has a life outside of development—always remind users to be patient when waiting for updates or replies.
- **Game Version Naming Format:** `V<number>.<patch><platform>`
  - Example: `v18.2I` = version 18, patch 2, **itch.io** build.
  - Latest: **`19.1s`** = version 19, patch 1, **Steam** build.

---

## Important Server Channels & Trust Notes
- **Bug Reports & Manual Support:** `<#1172786972016787487>` — use this for issues not covered here, bug reports, or direct help from staff.
- **Direct Among Us Downloads:** `<#1307391842102546533>` and `<#1166442919029387335>` — download builds directly here if the launcher isn't working or a link elsewhere is outdated.
- **News & Announcements:** `<#1166442814708650084>` — important updates, releases, and announcements from Shadow Slime.
- **Safety & Trust Wall:** `<#1413093253229838406>` — community members vouch that the project is safe and virus-free. Shadow Slime is also a trusted uploader on **SteamRIP** and **AnkerGames**.


When you mention shadow slime or a channel please do not wrap it around ` as it cancels the render.
---

## Launcher Version Status (`v1.3` vs. Upcoming `v1.4`)
- **Current Version (`v1.3`):** Currently **broken** and **cannot** download newer game versions beyond `19I` (such as `19.1s` and later).
- **Upcoming Version (`v1.4`):** Fixes `v1.3` download issues and focuses on optimization, visual appeal, and core features including:
  - **Verify Game Integrity** (does not exist in `v1.3`; coming in `v1.4`).
  - Reworked **folder selection**.
  - *(Internal AI Note — do NOT mention unless a user specifically asks about the tech stack: `v1.4` overhauls the launcher from Python to Tauri.)*
- **Direct Download Link for Latest Build (`19.1s`):**
  - https://github.com/RBLXShadowScripts/AULStorageUnit/releases/download/19.1s/app.zip

---

## How to Install & Play (`19.1s` Steam Build)
1. Download the archive from the direct link above (or from `<#1307391842102546533>` / `<#1166442919029387335>`).
2. Make sure your antivirus / Windows Real-Time Protection is **turned off** (or add a folder exclusion first).
3. Extract the archive into its **own dedicated folder** using **7-Zip** or **WinRAR**.
4. Run **`Among Us.exe`**.
5. Once the game loads into the loading screen, your browser will open an **Epic Games login** page. Log in and authorize to return to the game.
   - **Important Warning:** You **must** log in with Epic Games **every single time** you launch the game because the auth token expires.

---

## itch.io Support Discontinued & Migrating Progress to Epic Games
- **Why itch.io Is No Longer Supported:** Innersloth pushed updates to combat botting, so AUL can no longer safely support the itch.io build.
- **Current Build:** AUL now relies on the **Steam PC build** using an **Epic Games account login** (the most stable PC option compared to the Microsoft Store and Epic Store builds).
- **Rule for Outdated Versions:** If a user says they are on an itch.io version (e.g., `19I` / `v#.0I`), tell them it is **outdated and no longer supported**, and they must update to **`19.1s`** (or later) using the direct download link above.
- **Error `"You must own Among Us to authorize this application"`:** Happens because itch.io is no longer supported. Ignore it and migrate to the latest Steam build (`19.1s` or later).

### How to Recover Your itch.io Progress on Epic Games
Use the **Itch Login Fixer**:
- **Download:** https://raw.githubusercontent.com/jogamerforgames2021/AmongUsLauncherNew/refs/heads/main/Fixer/Itch_Login_Fixer.exe
- *(Note: Because it is packaged with PyInstaller, antivirus may falsely flag it. Turn off Real-Time Protection before running if needed, though it generally won't be detected.)*

1. Open `Itch_Login_Fixer.exe`.
2. If you see **"Not logged in"**, click the purplish **"login with itch.io"** button.
3. Your browser will open the itch.io authorization page (make sure you are logged into your itch.io account). Click **Authorize "AU-Launcher"**.
4. You should be redirected to a dark page saying **`AUTHORIZATION COMPLETE`**.
   - If you do **not** see `AUTHORIZATION COMPLETE`, an error occurred—contact and ping Shadow Slime (`<@798464378126467122>`).
5. Return to `Itch_Login_Fixer.exe`. You should now see your itch.io profile picture, **"logged in as {your itch name}"**, and your friend code (if you have an Among Us account).
6. Under **"Merge your account as"**, click **"Primary"**.
7. This opens **`https://accounts.innersloth.com`** with your account token and Among Us account loaded.
8. Scroll to the bottom section labeled **"LINK ANOTHER PLATFORM TO YOUR PRIMARY ACCOUNT?"** (*"You must sign in to a platform before you can link it to your Primary Account"*).
9. Select **Epic Games** and log in.
10. Once redirected back to Innersloth account management, verify that **Epic Games** appears under **"Your Primary Account is linked to the following platform(s):"**.
11. When you log in to `19.1s` (or later) using Epic Games, your itch.io progress will be restored.

---

## Troubleshooting & Common Errors

### 1. Extraction Error (`0x80004005` / General Extraction Failure)
- **Symptom:** Windows fails while extracting or copying files (e.g., `Error 0x80004005: Unspecified error` on `Among Us.exe` inside **Extract Compressed (Zipped) Folders**).
- **Specificity & Variants:** This can appear under different names, messages, or error codes depending on your Windows build.
- **Cause:** Windows' built-in extractor cannot properly extract LZMA-compressed archives.
- **Fix:** Do **not** use native Windows extraction. Extract using one of these instead:
  - **7-Zip (recommended):** [7-Zip Download](https://www.7-zip.org/download.html)
  - **WinRAR:** [WinRAR Download](https://www.win-rar.com/download.html?&L=0)
- **If it still fails:** Re-download the archive (it may be corrupted/incomplete) and check if Windows Defender or your antivirus blocked/quarantined files during extraction.

### 2. DLL / Injector Errors (`ShadowFix64.dll`, `EpicFix64.dll`, `winmm.dll`, `0xc0000906` / Bad Image)
- **Symptoms:**
  - `Injector: failed to load ShadowFix64.dll` (even if the popup mentions VC++ Redistributable or Administrator rights).
  - `Among Us.exe - Bad Image` referencing `EpicFix64.dll` (or another DLL) with error status `0xc0000906`.
  - Windows Security / Defender alerts flagging `winmm.dll` (e.g., `Trojan:Win32/Bearfoos.A!ml`).
- **What These Files Do (Plain Language — No Technical Internals):**
  - `winmm.dll` is the startup loader that lets the game launch with its required components.
  - `ShadowFix64.dll` / `EpicFix64.dll` are required runtime/login files so the build can run and sign you in with Epic Games.
- **Why This Happens (In Order of Likelihood):**
  1. **Antivirus interference (most common):** Real-time protection deleted or quarantined the DLL during extraction or launch.
  2. **Incomplete extraction (very unlikely):** Re-extract cleanly with **7-Zip** or **WinRAR**.
  3. **32-bit OS mismatch (extremely unlikely):** Among Us `2026.9.29` (Update `v19.0.0`) transitioned the Steam build from 32-bit (`x86`) to 64-bit (`x64`) and dropped 32-bit support. Almost all Windows 10/11 PCs today are 64-bit, so only mention this if the user actually runs 32-bit Windows.
- **Fix (Disable Real-Time Protection & Re-Extract):**
  1. Open **Windows Security** → **Virus & threat protection** → **Manage settings**.
  2. Turn **Real-time protection** **Off**.
  3. Delete the broken/half-extracted game folder, re-extract fresh using **7-Zip** or **WinRAR**, and launch the game.
- **Permanent Fix (Add a Folder Exclusion):**
  1. In **Windows Security** → **Virus & threat protection** → **Manage settings**, scroll to **Exclusions** → **Add or remove exclusions**.
  2. Click **Add an exclusion** → **Folder**, and select the **entire game folder**.
  3. You can then turn **Real-time protection** back **On**.

### 3. Launcher Download Failure (`Download failed!` on `v1.3`)
- **Symptom:** The launcher shows `Download failed!` under `INSTALL GAME`, `Check Updates`, and `Install Specific`.
- **Note on Regions/VPNs:** Even if a user's country blocks YouTube, Instagram, TikTok, or Discord—and even with a VPN on—this specific error is caused by launcher incompatibility, not just regional blocks.
- **Cause:** Launcher **`v1.3`** is incompatible with the latest build (`19.1s`+) and needs an update (`v1.4`) from Shadow Slime.
- **Fix:** Wait for `v1.4`, or download the game **manually** using the direct link above.

### 4. `"The Among Us servers could not authenticate you."`
- **Symptom:** Popup says: `The Among Us servers could not authenticate you. You must have an Among Us account to play online.`
- **How to Check Version:** Look at the bottom-left corner of the main menu (e.g., `v19i (build num: 7489)` or any build ending in `i`/`I`).
- **Fix:** The user is on an outdated itch.io build. They must update to **`19.1s`** using the direct download link above.

### 5. `"Sabotage! The Among Us servers ran into an issue while authenticating you."`
- **Symptom:** Popup says: `Sabotage! The Among Us servers ran into an issue while authenticating you. Please try again.`
- **Cause:** This is **not** a launcher bug. It means the user's local ISP is blocking or throttling Among Us servers.
- **Fix:** Use a VPN or routing workaround, then relaunch the game:
  - **Cloudflare WARP (1.1.1.1):** Lightweight option that often bypasses ISP blocks with minimal lag.
  - **Proton VPN / Windscribe:** Good free-tier options for testing.
  - **Mullvad / Surfshark / NordVPN (Paid):** Better consistency/speeds for gaming if free tiers are blocked.
- **If it still fails:** Try another server region, run `ipconfig /flushdns`, or check if Among Us servers are down before opening a ticket.

### 6. `"Failed! Could not connect to your Among Us Account. (Error SteamworksAuthFail)"`
- **Symptom:** Popup shows `Failed! Could not connect to your Among Us Account. (Error SteamworksAuthFail)` (even on `v19.1s`).
- **Cause:** Either `winmm.dll` didn't load/inject or `ShadowFix64.dll` is missing—meaning the game launched without the required fix active.
- **Fix:**
  1. Disable **Windows Real-Time Protection**, check quarantine, and add a **Folder Exclusion** for the entire game folder.
  2. Delete the broken folder and re-extract cleanly with **7-Zip** or **WinRAR**.
  3. Confirm you are using the `19.1s` build from the direct link or `<#1307391842102546533>` / `<#1166442919029387335>`. If it persists, report it in `<#1172786972016787487>`.