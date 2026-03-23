# Design System Documentation: Urban Gastronomy & The Kinetic Layer

## 1. Overview & Creative North Star
This design system is built to disrupt the "fast-food" category by blending high-end editorial aesthetics with "street-food chic." We are moving away from the generic, grid-locked layouts of typical delivery apps toward a concept we call **"The Kinetic Layer."** 

The Kinetic Layer is defined by high-contrast typography, intentional asymmetry, and a tactile sense of depth. Instead of standard cards and borders, we treat the interface as a series of overlapping gourmet ingredients—layered, fresh, and premium. We aim for an experience that feels as curated as a high-fashion lookbook but as energetic as a neon-lit urban street corner.

## 2. Colors: The High-Contrast Palette
Our color strategy is designed to trigger an immediate appetite response while maintaining a sophisticated, dark-mode "night-out" vibe.

*   **Primary (Deep Amber - `#ffa84f`):** This is our "Golden Crust." Use it for primary actions and to draw the eye to high-value items.
*   **Surface (Charcoal - `#0e0e0e`):** This is our "Urban Canvas." It provides the premium, late-night backdrop that makes the food imagery pop.
*   **Tertiary (Zest Lime - `#f4ffc6`):** Our "Freshness Hit." Use this sparingly for accent details, badges, or "New" tags to signify quality and zest.

### The "No-Line" Rule
To achieve a high-end feel, **1px solid borders are strictly prohibited for sectioning.** We define boundaries through background color shifts. A section should be distinguished from another by moving from `surface` to `surface-container-low` or `surface-container-high`. This creates a seamless, "molded" look rather than a segmented "boxed" look.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of material:
1.  **Base Layer:** `surface` (#0e0e0e)
2.  **Inset Content:** `surface-container-low` (#131313) for large background sections.
3.  **Raised Elements:** `surface-container-high` (#20201f) or `highest` (#262626) for interactive cards.

### The "Glass & Gradient" Rule
Standard flat colors feel "out-of-the-box." For hero sections or floating navigation, use **Glassmorphism**. Apply a semi-transparent `surface-container` color with a `backdrop-blur` of 20px-40px. Use a subtle linear gradient transitioning from `primary` (#ffa84f) to `primary-container` (#fe9400) on CTAs to give them a "simmering" visual heat.

## 3. Typography: Punchy Precision
Our typography pairing reflects the "Modern Urban Professional"—bold and expressive yet highly legible.

*   **Display & Headlines (Epilogue):** This is our "Street Voice." It’s punchy and contemporary. Use `display-lg` (3.5rem) with tight letter-spacing for hero headers. Don't be afraid to let display text overlap image containers slightly to break the "web" feel.
*   **Body & Labels (Manrope):** This is our "Menu Detail." It is clean, geometric, and highly readable. Manrope provides a technical, premium feel that balances the loud energy of Epilogue.

**Hierarchy Tip:** Use `headline-lg` for product titles and `body-md` for descriptions. Always ensure a significant size jump between titles and body text to create a rhythmic, editorial flow.

## 4. Elevation & Depth
In this design system, depth is achieved through **Tonal Layering**, not structural scaffolding.

### The Layering Principle
Stack your surfaces to create natural lift. For example:
*   Place a `surface-container-highest` card on top of a `surface-container-low` background. The contrast in charcoal shades creates a sophisticated lift without the "dirty" look of heavy shadows.

### Ambient Shadows
If a floating effect is necessary (e.g., a "Add to Cart" sticky button), use **Ambient Shadows**:
*   **Blur:** 40px - 60px.
*   **Opacity:** 6% - 10%.
*   **Color:** Use a tinted version of the surface color (e.g., a dark amber-tinted shadow) to mimic the way light bounces off our primary color onto the table.

### The "Ghost Border" Fallback
If accessibility requires a border, use a **Ghost Border**: `outline-variant` (#484847) at 15% opacity. It should be felt, not seen.

## 5. Components

### Buttons
*   **Primary:** `primary` (#ffa84f) background with `on-primary` (#562f00) text. Use `DEFAULT` (0.25rem) rounding for a sharper, architectural look.
*   **Secondary:** `surface-container-highest` with a `primary` text label.
*   **Interaction:** On hover, shift to `primary-dim`.

### Cards (The "Freshness" Container)
*   **Rule:** No dividers. Separate content using `16` (4rem) vertical spacing from the Spacing Scale.
*   **Styling:** Use `surface-container-high` as the card base. Product images should be high-contrast, professional photography that "bleeds" off the top edge of the card.

### Chips (The "Ingredient" Tags)
*   Use `tertiary-container` (#d1fc00) for "Fresh" or "Spicy" tags. These should be small (`label-sm`) and use `full` (9999px) rounding to contrast against the sharper architectural corners of buttons.

### Input Fields
*   **State:** Understated. Use `surface-container-lowest` as the fill. 
*   **Focus:** Instead of a thick border, use a subtle 1px "Ghost Border" and change the label color to `primary`.

### Navigation (Street-Food Chic)
*   Avoid a standard top header. Use a floating, glassmorphic bottom bar or a side-aligned editorial menu to keep the focus on the food imagery.

## 6. Do's and Don'ts

### Do:
*   **Use Asymmetry:** Place a product image 10% off-center to create kinetic energy.
*   **Embrace Negative Space:** Use `24` (6rem) spacing between major sections to let the "premium" feel breathe.
*   **Color Blocking:** Use large blocks of `surface-container-low` to group related content.

### Don't:
*   **No Dividers:** Never use a line to separate menu items. Use white space (`8` or `10` scale tokens).
*   **No Generic Icons:** Use ultra-thin, contemporary icons that match the `outline` (#767575) weight.
*   **No Flat Grids:** Avoid the "3-column card grid" look. Vary the widths of cards (e.g., 60% width for a featured roll, 40% for a side) to create an editorial rhythm.
*   **No Pure Black Shadows:** Shadows must always be low-opacity and slightly tinted to maintain the "Urban Gastronomy" sophistication.