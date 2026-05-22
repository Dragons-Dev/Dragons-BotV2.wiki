# Administration - Feedback Cog Reference

This cog provides a feedback reporting mechanism for server members. Feedback is submitted anonymously via a Discord modal and forwarded to the designated administrators' channel.

* **Extension Source**: [extensions/administration/feedback.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/administration/feedback.py)
* **Cog Class**: `Feedback`
* **Modal Class**: `FeedbackModal`

---

## Modals & UI Controls

### `FeedbackModal`
Triggered by the slash command, this modal displays two input elements:
1. **Notice Field** (Short Input):
   * **Label**: `"Ignore me"`
   * **Default Value**: `"Your feedback will be sent anonymous. This is useless if you share personal information."`
   * **Required**: `False`
   * **Note**: Serves as a static warning disclaimer inside the form.
2. **Feedback Field** (Long Input):
   * **Label**: `"Feedback"`
   * **Placeholder**: `"Write your feedback here!"`
   * **Required**: `True`

---

## Commands

### `/feedback`
Allows server members to write and submit feedback.
* **Scope**: Guild-only.
* **Execution Flow**:
  1. Opens the `FeedbackModal`.
  2. Upon submission, constructs a blurple-colored `discord.Embed` containing the user's input.
  3. Replies to the user ephemerally, displaying the embed alongside a custom [ButtonInfo](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/views.py#L6) component: `"The embed you are seeing is sent to the administrators."`
  4. Queries the database setting `SettingsEnum.FeedbackChannel` for the guild.
  5. Resolves the target channel and transmits the feedback embed.
