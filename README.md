# Messaging Interface Demo

![Stack](https://img.shields.io/badge/Stack-HTML%20%2F%20CSS%20%2F%20JavaScript-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-Messaging%20UI%20demo-0f3cb0?style=flat-square)

[Prerequisites](#prerequisites) · [Walkthrough](#step-by-step-walkthrough) · [File flow](#how-the-files-fit-together) · [Troubleshooting](#troubleshooting)

---

A static messaging UI prototype, separate from WhatsApp. It is not a messaging service and does not connect to WhatsApp accounts.

Open `index.html` to preview the interface. Keep `style.css` and `whatsappclon.js` beside it. Some icons or demo images require internet access. Use sample messages only.

## Prerequisites

A modern browser. The demo may use externally hosted icons or images.

## Step-by-step walkthrough

1. Clone or download the repository.
2. Keep `index.html`, `style.css`, and `whatsappclon.js` in the same directory.
3. Open `index.html` and inspect the conversation layout. Use sample messages only.
4. After changing styles, check the sidebar, message pane, and overflow on small screens.

## How the files fit together

| Path | Role |
| --- | --- |
| [`index.html`](index.html) | Chat-screen markup |
| [`style.css`](style.css) | Presentation |
| [`whatsappclon.js`](whatsappclon.js) | Demo script |

HTML defines the overall interface, CSS handles appearance, and the named JavaScript file contains demo behavior.

## Troubleshooting

<details>
<summary>Common preview and setup issues</summary>

If content appears without icons, check external assets separately from the local page. Use the browser console to identify missing scripts or styles.

</details>

## Scope and limitations

> [!NOTE]
> This is not connected to the real messaging service; do not enter sensitive information.
