# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a static website project for a Golden Anniversary (50th wedding anniversary) invitation. The project consists of a single-page responsive website with an elegant golden theme designed to celebrate milestone anniversaries.

## Architecture & Structure

**Simple Static Website Architecture:**
- Single HTML page (`index.html`) with semantic structure
- CSS-only styling (`styles.css`) using modern techniques (Flexbox, Grid, CSS gradients)
- No build system, bundler, or JavaScript framework required
- External dependency: Google Fonts (Playfair Display & Open Sans) loaded via CDN

**Design System:**
- Golden color palette: Primary gold (#d4af37), accents (#ffd700, #b8860b), brown text (#8b4513)
- Typography hierarchy: Playfair Display (headings), Open Sans (body text)
- Responsive breakpoints: 768px (tablet), 480px (mobile)
- Print-friendly design considerations

## Common Development Commands

**Viewing the Website:**
```bash
# Open directly in browser
open index.html

# Or serve locally with Python (if modifications need live testing)
python3 -m http.server 8000
# Then visit http://localhost:8000
```

**Content Customization:**
The website uses placeholder text that needs to be replaced in `index.html`:
- `[Bride's Name]` and `[Groom's Name]` - Couple's names
- `[Wedding Anniversary Date]` - Anniversary celebration date  
- `[Event Time]` - Celebration time
- `[Venue Name & Address]` - Event location
- `[RSVP Date]` - Response deadline
- `[Contact Phone]` and `[Contact Email]` - Contact information
- `[Original Wedding Date]` - Their original wedding date

**Style Modifications:**
- Colors are defined as CSS custom properties and hex values throughout `styles.css`
- Responsive behavior controlled via media queries at 768px and 480px breakpoints
- Typography scaling and layout adjustments happen automatically

## Key Implementation Details

**Responsive Design Pattern:**
- Container max-width of 800px with auto margins for centering
- Flexbox used for detail items that stack on mobile
- CSS Grid not heavily utilized (simple layout doesn't require it)

**Visual Effects:**
- Layered golden borders using `::before` pseudo-elements
- Linear gradients for backgrounds and decorative elements
- Text shadows and box shadows for depth
- CSS transforms and positioning for ornamental details

**Browser Compatibility:**
- Modern CSS features used (Flexbox, gradients, border-radius)
- Google Fonts loaded with fallbacks
- No JavaScript dependencies means broad compatibility

## File Modification Patterns

When editing this project:
- **Content changes**: Modify placeholder text in `index.html`
- **Styling changes**: Update `styles.css` - colors are consistently used throughout
- **Layout changes**: Focus on the semantic HTML structure in `index.html`
- **Responsive adjustments**: Modify media queries in `styles.css`

The design is intentionally simple and self-contained - avoid adding build processes, JavaScript frameworks, or complex dependencies unless specifically required for new functionality.
