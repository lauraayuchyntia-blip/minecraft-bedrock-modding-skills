# UI: Static server-ui & Reactive DDUI

Source: Official Mojang docs (`scripting/intro-to-ddui.md`, `Update1.26.10.md`, `Update1.26.50.md`).

## Classic Static Forms (`@minecraft/server-ui`)

| Class | Purpose |
| :--- | :--- |
| `ActionFormData` | List of buttons for selection. |
| `MessageFormData` | Two-button confirmation dialog. |
| `ModalFormData` | Input controls (textField, dropdown, toggle, slider). |

Static forms **cannot** update while open — the player must close and reopen them.

## Data-Driven UI (DDUI) Framework (modern reactive UI)

Available in `@minecraft/server-ui` (check beta vs stable version for specific controls in your target release; `@minecraft/server-ui` stable is `2.2.0` in 1.26.50).

| Class | Purpose |
| :--- | :--- |
| `CustomForm` | Unified dynamic form replacing most static form scenarios. Supports reactive bindings, inline button callbacks, show/hide/enable/disable at runtime. |
| `MessageBox` | Streamlined two-button dialog (`MessageBox.create(player, title, ...)`). |
| `ObservableString`, `ObservableNumber`, `ObservableBoolean`, `ObservableUIRawMessage` | Reactive wrappers that automatically sync UI when changed. |

### Key DDUI Patterns

```typescript
import {
  CustomForm,
  ObservableBoolean,
  ObservableNumber,
  ObservableString,
} from "@minecraft/server-ui";

const playerName = new ObservableString("Player", { clientWritable: true });
const difficulty = new ObservableNumber(1, { clientWritable: true });
const musicEnabled = new ObservableBoolean(true, { clientWritable: true });
const volumeLevel = new ObservableNumber(75, { clientWritable: true });

const form = new CustomForm(player, "Game Settings")
  .closeButton()
  .spacer()
  .label("General Settings")
  .divider()
  .textField("Player Name", playerName);
```

- `CustomForm.show()` returns `Promise<boolean>` (`true` if shown, `false` otherwise).
- Check open state with `form.isShowing()` / `msgBox.isShowing()`.
- Prefer `UIRawMessage` / lang keys for localizable UI text instead of hardcoded strings.
