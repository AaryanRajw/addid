# Design System: The Tactile Journal

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Digital Sanctuary."** We are moving away from the rigid, high-contrast "utility" look of standard productivity apps. Instead, we are building a digital environment that feels like a high-end, heavy-stock paper journal laid out on a sun-drenched wooden table.

To achieve this, the system rejects the "template" look in favor of **Editorial Asymmetry**. We prioritize generous white space (`Spacing 16` or `20`) and intentional overlapping of elements (e.g., a card bleeding off the edge of the screen or a headline partially overlapping a soft pastel container). This creates a sense of "arranged objects" rather than "rendered data."

---

## 2. Colors & Surface Philosophy
The palette is rooted in nature, using warm neutrals to reduce eye strain and promote a "calm productivity" headspace.

*   **The "No-Line" Rule:** 1px solid borders are strictly prohibited for sectioning. Boundaries must be defined solely through background color shifts. For instance, a `surface-container-low` section should sit on a `surface` background to create a soft "zone" without a harsh line.
*   **Surface Hierarchy & Nesting:** Treat the UI as physical layers. Use the `surface-container` tiers to define importance.
    *   *Base:* `surface` (#fbf9f6)
    *   *Nested Elements:* Place a `surface-container-lowest` (#ffffff) card on top of a `surface-container-low` (#f5f3f0) background to create a natural "lift."
*   **The "Glass & Gradient" Rule:** Use Glassmorphism for floating action buttons or sticky headers. Apply a semi-transparent `surface` color with a `backdrop-blur` of 20px. 
*   **Signature Textures:** For primary CTA buttons or hero backgrounds, use a subtle linear gradient from `primary` (#336a35) to `primary_container` (#7db87a) at a 135-degree angle. This adds "soul" and depth that flat hex codes cannot achieve.

---

## 3. Typography
Our typography conveys a "Modern Editorial" aesthetic, balancing the authority of a serif with the approachability of a soft sans-serif.

*   **Display & Headlines (`notoSerif`):** Used for "moments of reflection" (Screen titles, daily quotes). The rounded serif adds warmth and a literary feel.
*   **Body & Labels (`plusJakartaSans`):** A geometric sans-serif with soft terminals. This ensures high legibility for task lists and journaling entries without feeling clinical.
*   **The Scale:** 
    *   **Display LG (3.5rem):** Reserved for high-impact hero moments.
    *   **Headline MD (1.75rem):** The standard for card titles and section headers.
    *   **Body LG (1rem):** The primary reading size for journal entries and notes.
    *   **Label SM (0.6875rem):** Used sparingly for metadata, always in `on_surface_variant`.

---

## 4. Elevation & Depth
We eschew traditional Material shadows in favor of **Tonal Layering**.

*   **The Layering Principle:** Depth is achieved by "stacking" surface tiers. To separate a task list from the background, use a `surface-container-high` (#eae8e5) background for the container rather than a shadow.
*   **Ambient Shadows:** When a card *must* float (e.g., a modal or an active habit card), use an ultra-diffused shadow:
    *   `box-shadow: 0 20px 40px rgba(44, 44, 44, 0.04);`
    *   The shadow is never gray; it is a 4% opacity version of our `on_surface` (warm charcoal) to mimic natural light.
*   **The "Ghost Border" Fallback:** If accessibility requires a border, use the `outline_variant` token at 20% opacity. Never use 100% opaque lines.
*   **Iconography:** Icons must be 1.5px stroke-based. No fills. Use `primary` for active states and `outline` for inactive.

---

## 5. Components

### Cards & Containers
*   **Styling:** Minimum corner radius of `md` (1.5rem/24px). Use `surface-container-lowest` for main content cards.
*   **Constraint:** No dividers. Use `Spacing 4` (1.4rem) to separate internal card elements.

### Buttons
*   **Primary:** Gradient fill (`primary` to `primary_container`). White text. `Rounded-xl` (3rem) for a pill shape.
*   **Secondary:** `surface-container-highest` background with `on_surface` text. 
*   **Interaction:** Every button must use the **Soft Press-Scale**: `transform: scale(0.96)` on tap/click with a 200ms ease-out.

### Habit Checkboxes
*   **Unchecked:** A soft circle using `outline_variant`.
*   **Checked:** Smooth stroke animation where the `primary` color "draws" the checkmark.
*   **Animation:** Use a `gentle spring bounce` (stiffness: 300, damping: 20) when the checkmark appears.

### Input Fields
*   **Style:** No bottom-line-only inputs. Use a filled `surface-container-low` rounded box (`1rem` radius). 
*   **Active State:** Transition the background to `surface-container-lowest` and add a "Ghost Border" of `primary` at 20% opacity.

### Navigation (The Floating Dock)
*   Avoid standard bottom tabs. Use a floating navigation bar centered at the bottom, using a glassmorphic `surface` background and `xl` (3rem) rounding.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use `Spacing 10` or `12` for page margins to create an editorial, "loose" feel.
*   **Do** use `tertiary_container` (Coral) for "Delight Moments"—like completing all habits for the day.
*   **Do** lean into asymmetry. A header can be left-aligned while the content below is centered or slightly offset.

### Don’t:
*   **Don’t** use emojis. Use our custom 1.5px line icons to maintain the high-end aesthetic.
*   **Don’t** use pure black (#000000). Use `on_surface` (#1b1c1a) for text to keep the vibe "warm."
*   **Don’t** use 1px dividers to separate list items. Use a `0.7rem` gap and a subtle background shift instead.