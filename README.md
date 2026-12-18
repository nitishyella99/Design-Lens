<h1 align="center">Design Lens</h1>

<p align="center"><strong>Give your AI coding assistant a design direction.</strong><br>
Explore four design systems, try their interactions, and take a working reference into your project.</p>

<p align="center">
  <a href="#project-walkthrough"><strong>Project walkthrough</strong></a> &nbsp; · &nbsp;
  <a href="#how-to-use-design-lens"><strong>How to use</strong></a> &nbsp; · &nbsp;
  <a href="#guided-project">Guided project</a> &nbsp; · &nbsp;
  <a href="#ai-studio">AI Studio</a> &nbsp; · &nbsp;
  <a href="#gallery">Gallery</a> &nbsp; · &nbsp;
  <a href="#licensing">Licensing</a>
</p>

<p align="center"><strong>Website</strong> &nbsp; https://design-lens-ten.vercel.app/</p>
<!-- Replace the underline with the website link when it is ready. -->

![Design Lens home page showing Linear, Stripe, Supabase, and Notion alongside the component, motion, and icon libraries](images/home.png)

## Project walkthrough

**How do you know a UI example will still work after you download it?** Design Lens lets you try a component, change an interaction, and open the result outside the gallery. The examples below follow that path from preview to export.

| 4 design systems | 204 components | 55 motion examples | 286 icons |
| :---: | :---: | :---: | :---: |
| [Compare foundations](images/linear.png) | [Inspect a component](images/cycle.png) | [Preview transitions](images/motion.png) | [Explore icons](images/icons.png) |

### From preview to standalone component

Open **Cycle Overview** to inspect the chart, switch states, and see the data behind the percentage. **Download ZIP** gives you an individual example. **Add to package** keeps it with the other references you select.

[![Cycle Overview component inspector showing a segmented progress chart, state selector, and two export options](images/cycle.png)](images/cycle.png)

For a hands-on test, download **Issue Triage** and open the extracted `index.html` in a browser. Select **Accept** to advance to the next issue, then **Undo** to restore the original. This checks that the exported component retains its behaviour outside Design Lens.

### One icon at several sizes

In **Icons**, choose **Linear → Issue**. Compare the 14 px and 32 px previews, adjust the stroke, then switch between light and dark backgrounds. You can take a single icon into your package or download the collection as SVG files.

[![Issue icon selected in the Linear collection, with size, stroke width, colour, and background controls](images/icons.png)](images/icons.png)

### Engineering and verification

The interface uses **React** and **Vite**. The browser assembles ZIP downloads with **fflate**. **Playwright** checks both the interface and the files it produces in Chrome.

| What was tested | Result |
| :--- | :--- |
| Component exports | The standalone Issue Triage example handled Accept and Undo. Searching for “issue” in the exported Command Menu returned two choices. |
| Motion settings | Changing Status Popover Entrance to 440 ms produced a downloaded stylesheet and a running preview with the same duration. |
| Icon packages | ZIP checks counted 54 Linear icons and 36 each for Stripe, Notion, and Supabase. The exported SVGs inherit their colour from the surrounding UI. |
| Responsive layout | The Stripe icon page fit without horizontal scrolling at 320, 390, 768, 1024, and 1440 px. The motion preview opened, played, and closed at 390 px. |

These checks cover the workflows above in Chrome. Cross-browser behaviour and screen reader support still need separate testing.

## How to use Design Lens

A shop owner opens a dashboard on Monday morning. Can they see how much came in this week and which payments failed? A request for a “beautiful dashboard” leaves both decisions to the AI. **Your brief sets the priorities. The design system supplies the type sizes, spacing, colours, and interaction patterns.**

1. **Choose a reference.** Open **Systems** and pick a product that solves a similar problem. Try Stripe for payments. Its tables show how to align amounts and statuses so readers can scan them together.
2. **Download and unzip.** Select **Download package** on the system card. Read `DESIGN.md` for the design direction and `tokens.json` for the exact colours, sizes, and spacing.
3. **Share the reference.** Give your coding assistant access to the extracted folder. If it only accepts attachments, send those two files and the closest example from the package.
4. **Describe the task.** Expand a prompt below, copy it into the same conversation, and adapt it to your product. Keep the package attached as you move from a single component to a complete screen.

> [!TIP]
> Want to combine two systems first? Start in [AI Studio](#ai-studio), then use the merged package for the steps below.

## Guided project

**Build a payments dashboard for a shop owner.** Start with a row, turn it into a screen, then add a details panel. Each step includes the original prompt from the website’s Docs.

| Step | What the shop owner needs | What to build |
| :--- | :--- | :--- |
| [01 · Component](#create-a-component) | Did the payment go through? | A status row with a **Review** action |
| [02 · Dashboard](#build-a-dashboard) | How much came in this week? | A weekly total and a filterable list |
| [03 · Motion](#create-motion) | Can I check a payment without losing my place? | A drawer that opens over a stationary list |

### Create a component

Browse **Components** and try the controls on a list or table that's easy to scan. If a status change catches your eye, look for a similar transition in **Motion**. Share the example with your assistant and explain what needs to change.

<details>
<summary><strong>Copy prompt · Payment status row</strong></summary>

```text
Build a reusable payment status row for a shop owner who needs to spot failed
payments quickly. Read DESIGN.md and tokens.json in the attached Design Lens
package. Find the closest list or table example and reuse its spacing, type
scale, colors and focus style. Keep the rest of my app unchanged.

Show a customer name, date, amount and status. Align amounts on the right.
Give failed payments a text label and a “Review” button that opens the payment
details. Let the parent screen supply the data and the review action.

Show three examples side by side in a test page or stacked on phones. Include
a long customer name, a pending payment and a failed payment. At 320px wide,
let the name wrap while keeping the amount readable. Check keyboard focus and
make sure status is clear without color.
```

</details>

**Try it yourself.** At 320 px wide, a long name should wrap while the amount stays readable. Tab to **Review** and check that you can identify a failed payment without relying on colour.

**Adapt the brief.** Name the person, the action, and one difficult case. For a file uploader, ask for a way to retry one failed upload while keeping the other files intact.

### Build a dashboard

Decide what the user should learn in five seconds. Put the weekly total first, keep failed payments one click away, and reuse the row and the same design package.

<details>
<summary><strong>Copy prompt · Responsive payments dashboard</strong></summary>

```text
Build a responsive payments dashboard for a shop owner. They need to know how
much came in this week and which payments need attention. Read DESIGN.md and
tokens.json in the attached Design Lens package. Use its typography, spacing,
surfaces and controls throughout. Reuse my payment status row if it exists.

Lead with this week’s collected amount and the change from last week. Put a
filterable payments list directly below. Include a “Failed” filter with a
count and a “Review” action that opens payment details. Keep the list visible
on the first screen. Leave out charts and summary cards that repeat the same
numbers.

Use realistic fictional payments. Calculate totals from successful payments
and make the date range and filters work. Include loading, empty, error and
no-match states with useful next steps.

On phones, stack the controls and keep the amount and status visible. Test the
filters and details view with a keyboard. Check that the displayed totals
match the data, then show me the desktop and mobile layouts.
```

</details>

**Try it yourself.** Filter by **Failed**, open a payment, then return to the list. Is the filter still active? If a chart pushes the list out of view, move it below the list. Make one change at a time and repeat the task.

### Create motion

Keep the selected row in view while the details panel slides in. The movement helps the reader follow the new panel without losing their place.

1. Open **Motion** and preview **Dashboard Order drawer**. For another project, find an example that moves the same kind of element.
2. In the extracted Stripe package, find the entry in `animations.md`. Check `motion-tokens.json` for the duration, easing, and path to the stylesheet.
3. Share your panel code, `motion-tokens.json`, and `examples/dashboard-order-drawer.css` with the assistant. To adapt the prompt, change the trigger, the moving element, and its starting position.

<details>
<summary><strong>Copy prompt · Payment details drawer</strong></summary>

```text
When a shop owner selects “Review” on a failed payment, animate the payment
details panel into view. Use Dashboard Order drawer from the attached Stripe
package as the reference. Read motion-tokens.json and
examples/dashboard-order-drawer.css.

Create a new animation for this panel. Keep the reference’s duration and
easing. On desktop, fade in and slide 32px from the right. On phones, fade in
and slide 16px up from below. Keep the payment list still. Play the animation
once when the panel opens, even if the payment data updates while it’s open.

Show the panel immediately when reduced motion is enabled. Keep the original
package files unchanged. Show me how to trigger and test the animation on
desktop and mobile.
```

</details>

**Try it yourself.** Open the panel twice. It should animate once per opening and stay still when data refreshes. Enable reduced motion in your device settings and open it again. The details should appear immediately.

## AI Studio

Combine two systems when you want specific qualities from each. For the payments example, keep Linear’s compact rows and use Stripe’s colour palette.

| Design decision | Source |
| :--- | :--- |
| Layout, typography, and components | Linear |
| Palette and accent colour | Stripe |
| Quick status transitions | Linear |

1. Open **AI Studio** at the top right. The shortcut is <kbd>⌘</kbd> + <kbd>K</kbd> on Mac or <kbd>Ctrl</kbd> + <kbd>K</kbd> on Windows.
2. Choose **Upload** in the chat box. Pick two systems from the library or upload their Design Lens ZIPs, then select **Add systems**.
3. Describe what to take from each system in the chat box and select **Merge systems**.

<details>
<summary><strong>Copy prompt · Merge Linear and Stripe in AI Studio</strong></summary>

```text
Use Linear for the layout, typography and components. Use Stripe for the color
palette and accent. Keep Linear’s quick animations for status changes. Keep
amounts aligned and show failed payments with a text label and a review
action.
```

</details>

4. Review the preview and adjust which system supplies each part. Studio uses on-device AI when available and a rules-based draft otherwise.
5. Select **Download package**, unzip it, and share the folder with your coding assistant. Continue with the [component](#create-a-component) or [dashboard](#build-a-dashboard) prompt.

> [!NOTE]
> To handpick individual components, motion examples, and icons, add them as you browse. Open the **Package editor** in AI Studio to review your selection.

## Gallery

Select a preview to see the full screenshot.

| [Design systems](images/linear.png) | [Components](images/components.png) |
| :--- | :--- |
| [![Linear study with typography, a palette, and interface examples](images/linear.png)](images/linear.png) | [![Gallery of dashboard, chart, and table components](images/components.png)](images/components.png) |
| **[Motion](images/motion.png)** | **[AI Studio](images/ai-studio.png)** |
| [![Motion examples with playback speeds and a card flip](images/motion.png)](images/motion.png) | [![AI Studio workspace for combining two systems](images/ai-studio.png)](images/ai-studio.png) |

## Licensing

Design Lens presents independent design studies. Review `LICENSE.md` in your downloaded package, use your own brand assets, and retain the included attribution when using Lucide icons.

---

<p align="center">This repository contains the showcase and field guide only. Design packages are available through the website.<br><br>
<a href="#design-lens">Back to top ↑</a></p>
