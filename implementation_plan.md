# CarePlus Diagnostics Website Plan

Goal: Build a premium, modern, conversion-focused static website for CarePlus Diagnostics in Patna.

## Proposed Changes

### Core Website Files

#### [NEW] d:\Projects\CarePlus Diagnostics\index.html
The main HTML file containing all the sections described by the user. Includes structured data for SEO, meta tags, semantic HTML5, and FontAwesome link for iconography. 

#### [NEW] d:\Projects\CarePlus Diagnostics\css\style.css
Custom CSS file incorporating modern design principles:
- **Colors**: Soft blue (`#f0f7fb` to `#0d6efd`), light green (`#e8f5e9` to `#2e7d32`), white.
- **Typography**: `Inter` and `Outfit` for a clean medical look.
- **Design system**: Soft shadows (`box-shadow`), rounded corners (`border-radius`), smooth transitions.

#### [NEW] d:\Projects\CarePlus Diagnostics\js\script.js
Vanilla JavaScript for:
- Scroll animations using `IntersectionObserver`.
- Sticky header background change on scroll.
- Mobile navigation menu toggle.

## Additional Features
- Floating WhatsApp button.
- Embedded Google Maps for Patna location.
- "Website developed by Harsh" in footer.

## Verification Plan
### Automated Tests
- N/A (Static files)

### Manual Verification
- Open `index.html` in browser.
- Verify responsiveness across mobile, tablet, and desktop views.
- Check Lighthouse scores for SEO, Performance, and Accessibility.
- Ensure all animations trigger correctly upon scrolling.
