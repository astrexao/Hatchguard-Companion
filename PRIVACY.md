# Hatchguard Companion and your data

Preview build for Windows • 18 December 2026

**View sample** uses a generated scene. It works offline and does not read Roblox log files.

**Connect to Player** requires your permission each time. The app opens the desktop Player log at its current end and reads newly appended bytes while connected. Other messages can pass through the filter. The app discards unrelated lines. It does not request a Roblox password, capture keystrokes or inspect game memory. It checks which window is active and the Player window position so the display can hide or move with the game.

**Start preview** in Hatchguard starts writing scene records to the Roblox log on your PC. Records include camera and character positions, nearby squad members identified by temporary seats, enemies, combat effects, timing, display size and rectangles for native controls. Our scene format excludes Roblox usernames, account IDs, chat and journal contents. Agree with your group before using this mode. The preview stops automatically if you do not confirm within 20 seconds.

The viewer processes scene data on this PC. It passes the scene to its local WebView2 renderer over a private loopback address. This release has no remote analytics or cloud upload of those records. The viewer does not make an archive of your logs. Windows, Microsoft WebView2 and Roblox may keep their own diagnostic or browser data under their respective policies.

**To stop both sides**, press F2 in the game to stop writing scene records and use Stop or close the companion to end reading. Closing the companion alone cannot signal the game. Existing Roblox log files can remain after you stop. Logging for a long time can use substantial disk space. Avoid sharing raw log files.

## Support and privacy questions

Contact the Hatchguard maintainers through the **Issues** tab of the GitHub repository that provided this release. Issues are public. Describe the behavior and app version only. Keep names, account details, personal information, screenshots containing other players, and raw logs out of the report. You can ask for a private follow-up without posting your contact details.
