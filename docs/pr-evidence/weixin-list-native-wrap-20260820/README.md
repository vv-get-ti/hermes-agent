# Weixin list wrapping screenshots

These screenshots document the same long bulletin before and after the list-wrapping fix.

| Client | Before | After |
| --- | --- | --- |
| Mobile | `before-mobile.png` | `after-mobile.jpg` |
| Desktop | `before-desktop.png` | `after-desktop.png` |

Before the fix, Hermes inserted physical newlines into long list items. Weixin rendered those continuations as separate paragraphs and ignored their leading spaces. After the fix, each list item remains one physical line and the client wraps it natively with consistent indentation.

These files are PR evidence only and are intentionally kept outside the source-change branch.
