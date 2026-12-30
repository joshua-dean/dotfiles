# Exit screens and "are you sure" prompts

For every quit, leave, discard, delete and overwrite, in games, desktop apps and web pages.
Rules marked (ours) are our own choice; the others follow the linked sources.

In short: **ask rarely. Save or offer undo instead. When something real would be lost, ask once, say what is lost, and make the safe answer the easy one.**

## When to ask

| Situation | Do |
| --- | --- |
| Nothing is lost (close a menu, leave when all is saved) | Just do it |
| It can be brought back (remove, archive, change a setting) | Do it, show Undo |
| Work in progress | Save by itself; ask only if it cannot be saved |
| Leaving loses progress, or ends it for other people | Ask once |
| Delete a save, overwrite, pay | Ask once |
| Rare and catastrophic (wipe everything) | Type the name |

Prompts for routine things train people to click through all of them, the important one too. [NNg][1] [A List Apart][2] [Microsoft][3] [Apple][4] [WCAG 3.3.4][5]

## How to ask

1. The title is the action and the thing: "Exit game for everyone?", never "Are you sure?". The text says what is lost, what is kept and since when. [NNg][1]
2. Buttons say what happens: "Keep playing", "Exit game". Never OK, or Yes and No alone. [NNg][1] [Apple][4] [Microsoft][6]
3. The safe button has the focus, never the destructive one. [NNg][7] [Microsoft][3]
4. B, Esc, back and closing the prompt are always the safe answer. [Microsoft][6]
5. One prompt at most. A menu that already names the choices and the loss is the prompt: no second one after it. (ours)
6. "Back to menu" and "Exit game" are separate entries, last in the menu, always in that order. (ours)
7. Say how fresh the save is ("Saved: turn 6"), and save first when possible. (ours)
8. Closing the window is the same as Exit: at once if all is saved, else Save / Don't save / Cancel. (ours, after [Microsoft][3])
9. No hold to confirm as the only way: it shuts some players out. Ignore input for about half a second after a prompt opens instead, so a double press cannot answer it. [Xbox][8] [Game Accessibility Guidelines][9]
10. Shared screen: only the player who opened the prompt answers it (anyone, if that controller is gone), and it says that it ends for everyone. (ours, no source found)

## After the answer

11. React at once, show that it is working, end in a visible result. [NNg][10]
12. If saving fails, do not leave. The error stays: Try again / Leave without saving / Cancel. [NNg][11]

## Example: a game's pause screen

Leave opens one window; B or Start is Keep playing.

> **Leave the party?** This ends it for everyone.
> Saved: turn 6. Turn 7 so far will be lost.
> **[Keep playing]** [Back to menu] [Exit game]

When everything is saved, the second line reads "Saved just now. You can go on with it later."

## Where sources disagree

- Safe default: Apple prefers no default button on such prompts. A controller needs the focus somewhere, and NNg and Microsoft allow a safe default.
- Yes / No: an old Microsoft guide allows it, to make people read. Buttons that name the action have wider support.
- Fewer or louder: a louder warning does not stop the habit of clicking it away; fewer prompts do.

Not read at the source: Raskin's "The Humane Interface", Material Design. No console maker's rule on quit prompts was found.

[1]: https://www.nngroup.com/articles/confirmation-dialog/
[2]: https://alistapart.com/article/neveruseawarning/
[3]: https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-confirm
[4]: https://developer.apple.com/design/human-interface-guidelines/alerts
[5]: https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html
[6]: https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs
[7]: https://www.nngroup.com/articles/ok-cancel-or-cancel-ok/
[8]: https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/115
[9]: https://gameaccessibilityguidelines.com/full-list/
[10]: https://www.nngroup.com/articles/visibility-system-status/
[11]: https://www.nngroup.com/articles/indicators-validations-notifications/

Authored by Claude Opus 5.6 - Effort: Medium
