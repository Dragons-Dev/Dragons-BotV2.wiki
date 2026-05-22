# Tools - Password Generator Cog Reference

This cog provides the `/generate_password` slash command, allowing users to interactively generate random passwords of custom lengths with selected character sets (letters, numbers, and punctuation).

* **Extension Source**: [extensions/tools/password_generator.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/tools/password_generator.py)
* **Cog Class**: `PasswordGenerator`

---

## Technical Flow & Interaction

The command utilizes custom dropdown selection components to gather user preferences:

```mermaid
graph TD
    A[User triggers /generate_password] --> B[Send Ephemeral Select Dropdown]
    B --> C{User selects options}
    C -->|Timeout 30s / Cancel| D[Disable View]
    C -->|Submit| E[Build character pool from selection]
    E --> F[Generate random password using random.choice]
    F --> G[Send password ephemerally with escape_markdown]
```

---

## Command Specifications

### `/generate_password`
* **Contexts**: Available in guilds, bot DMs, and private channels.
* **Parameters**:
  * `length` (int / Default: `16`, Max: `1024` / Optional): The length of the password to generate.

---

## UI Components & Logic

### `PasswordSelector` (Dropdown)
* **Min/Max selections**: Users must select between `1` and `4` options.
* **Placeholder Text**: `Select all elements you password should contain!`
* **Character Pool Options**:
  * **Upper-case Letters**: Adds `string.ascii_uppercase` (`A-Z`).
  * **Lower-case Letters**: Adds `string.ascii_lowercase` (`a-z`).
  * **Numbers**: Adds `string.digits` (`0-9`).
  * **Punctuation**: Adds `string.punctuation` (special characters like `!`, `@`, `#`, etc.).

### Password Compilation
When a dropdown selection is submitted:
1. Concatenates selected character sets into a single `choices` pool.
2. Iteratively selects characters using `random.choice(choices)` for the specified `length`.
3. Sends the generated password ephemerally using `escape_markdown` so that special characters (like `*`, `_`, `~`) do not trigger Discord markdown styling.
