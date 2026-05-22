# Fun - Noooo Cog Reference

This cog fetches a random, professional, or polite declination reason from a third-party API and transmits it as a Direct Message to a target user.

* **Extension Source**: [extensions/fun/noooo.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/fun/noooo.py)
* **Cog Class**: `Noooo`
* **API Dependency**: `https://naas.isalman.dev/no` (No As A Service API)

---

## Commands

### `/noooo`
Sends a kind decline message to a target user.
* **Scope**: Guild-only.
* **Options**:
  * `who` (`discord.User`): The user to send the decline message to (input type set to mentionable).
* **Behavior**:
  1. Requests a random rejection reason from the NAAS API endpoint.
  2. Creates a `discord.Embed` themed in green containing the retrieved `"reason"`.
  3. Sets the author of the embed to the command sender.
  4. Delivers the embed to the target user's Direct Messages.
  5. Replies ephemerally to the command sender to verify that the message has been delivered.
