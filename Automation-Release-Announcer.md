# Automation - Release Announcer Cog Reference

This cog runs a background loop to verify if the bot is running the latest code release published in the GitHub repository. It alerts the bot owner if an update is available.

* **Extension Source**: [extensions/automation/release_announcer.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/automation/release_announcer.py)
* **Cog Class**: `ReleaseAnnouncer`
* **Dependency**: [VersionInfo](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/utils.py#L1) utility class.

---

## Operations & Release Logic

### Loop: `reminder_loop`
* **Interval**: Fires daily at `12:00 PM` in the configured timezone (`config.SERVER_TZ`).
* **Trigger Event**: Starts automatically when the bot issues the `on_start_done` event listener.
* **Release Inspection Flow**:
  1. Requests HTTP GET on the GitHub API endpoint for the latest release: `https://api.github.com/repos/Dragons-Dev/Dragons-BotV2/releases/latest`.
  2. Extracts the release tag name (`tag_name`) from the JSON payload.
  3. Parses the tag using the `VersionInfo.from_str()` method. Ignores the check if parsing returns a fallback invalid version (`-1.-1.-1`).
  4. Compares the retrieved version with the bot's runtime version: `self.client.version` (reflecting the client attribute rename).
  5. **If Update Found** (GitHub version $>$ bot version):
     * Resolves the bot application owner (`await self.client.application_info().owner`).
     * Logs the update warning message.
     * Transmits a red alert Direct Message (`discord.Embed`) containing comparison details.
