# Fun - NATO Translator Cog Reference

This cog translates text inputs into their NATO phonetic alphabet equivalents. It handles digits, spaces, German umlauts, and long inputs.

* **Extension Source**: [extensions/fun/nato_translate.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/fun/nato_translate.py)
* **Cog Class**: `NatoTranslator`

---

## Translation Rules

Each character in the user's input string is converted according to the following logic:
* **Standard Letters (`a-z`)**: Translated to their standard phonetic equivalents (e.g. `a` $\rightarrow$ `ALPHA`, `b` $\rightarrow$ `BRAVO`).
* **German Umlauts**: Translated with suffix pairings:
  * `ä` $\rightarrow$ `ALPHA-ECHO`
  * `ö` $\rightarrow$ `OSCAR-ECHO`
  * `ü` $\rightarrow$ `UNIFORM-ECHO`
* **Numbers (`0-9`)**: Appended literally.
* **Spaces (` `)**: Translated to pipe characters `|`.
* **Unknown/Special Characters**: Skipped and logged.

---

## Commands

### `/nato-translator`
Translates the provided input sentence or word.
* **Contexts**: Executable in guilds, bot DMs, and group chats.
* **Options**:
  * `input` (`str`): The word or sentence to translate.
* **Response Logic**:
  * **Short Outputs ($\le 2000$ characters)**: Returned as a formatted description inside an ephemeral `discord.Embed`.
  * **Long Outputs ($> 2000$ characters)**: Automatically packaged as a text attachment file named `output.txt` using a memory buffer (`io.StringIO`) and delivered ephemerally.
