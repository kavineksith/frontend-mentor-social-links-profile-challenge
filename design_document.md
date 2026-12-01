# Design Requirements: Social Links Profile Challenge

This document outlines the exact design specifications needed to build the Frontend Mentor "Social Links Profile" component from scratch. 

## 🎨 1. Color Palette & CSS Variables

You can use the exact colors specified in the official style guide. Below are the HSL values and their Hex equivalents, along with the requested CSS `:root` variables.

| Color Role | HSL Value | Hex Equivalent |
| :--- | :--- | :--- |
| **Green (Accent)** | `hsl(75, 94%, 57%)` | `#C5F82A` |
| **White (Text)** | `hsl(0, 0%, 100%)` | `#FFFFFF` |
| **Grey 700 (Buttons)** | `hsl(0, 0%, 20%)` | `#333333` |
| **Grey 800 (Card)** | `hsl(0, 0%, 12%)` | `#1F1F1F` |
| **Grey 900 (Page)** | `hsl(0, 0%, 8%)` | `#141414` |

### Required CSS Variables
```css
:root {
  /* Colors */
  --green: hsl(75, 94%, 57%);
  --white: hsl(0, 0%, 100%);
  --grey-700: hsl(0, 0%, 20%);
  --grey-800: hsl(0, 0%, 12%);
  --grey-900: hsl(0, 0%, 8%);

  /* Typography */
  --font-family: 'Inter', sans-serif;
  --fw-regular: 400;
  --fw-semibold: 600;
  --fw-bold: 700;
}
```

---

## 🔤 2. Typography Requirements

*   **Font Family**: `Inter` (Imported from Google Fonts).
*   **Font Weights**: 400 (Regular), 600 (Semi-Bold), 700 (Bold).

### Font Sizes & Styling
These font sizes remain **identical** for both Mobile (375px) and Desktop (1440px) views.

1.  **Name (H1)**
    *   **Size**: `24px`
    *   **Weight**: 600 (Semi-Bold) or 700 (Bold)
    *   **Line Height**: `1.2`
    *   **Color**: `--white`
2.  **Location (Subtitle)**
    *   **Size**: `14px`
    *   **Weight**: 600 (Semi-Bold)
    *   **Color**: `--green`
3.  **Bio (Quote)**
    *   **Size**: `14px`
    *   **Weight**: 400 (Regular)
    *   **Line Height**: `1.5`
    *   **Color**: `--white`
4.  **Social Buttons**
    *   **Size**: `14px`
    *   **Weight**: 600 (Semi-Bold) or 700 (Bold)
    *   **Color**: `--white`

---

## 📐 3. Layout, Margins & Paddings

### Desktop Layout (1440px)
*   **Page Background**: `--grey-900`
*   **Card Background**: `--grey-800`
*   **Card Width**: `384px` (Max-width)
*   **Card Padding**: `40px` (All sides)
*   **Card Border Radius**: `12px`
*   **Alignment**: Centered horizontally and vertically on the screen.
*   **Profile Image (Avatar)**: `88px` by `88px`, Border Radius `50%` (Perfect circle).
*   **Gaps**:
    *   Between Avatar, Name block, Bio, and Buttons: `24px` (`1.5rem`).
    *   Between Name and Location: `4px` to `8px`.
    *   Between each Social Button: `16px` (`1rem`).
*   **Button Specs**:
    *   **Padding**: `14px` Top & Bottom (to achieve the right height), `0` Left & Right (text is center-aligned).
    *   **Border Radius**: `8px`.
    *   **Background**: `--grey-700`.

### Mobile Layout (375px)
*   **Body Padding**: `24px` (to prevent the card from touching the screen edges).
*   **Card Width**: `100%` (Max-width remains `384px`).
*   **Card Padding**: `24px` (All sides).

### Interactive Hover States
*   **Social Buttons (Hover)**:
    *   **Background**: Changes to `--green`
    *   **Text Color**: Changes to `--grey-900`
    *   **Transition**: Smooth transition on `background-color` and `color` (e.g., `0.3s ease`).

---

## 📱 4. Media Queries Setup

The standard approach for this challenge is to build a Mobile-First layout. 
*   **Mobile viewport**: 375px
*   **Desktop viewport**: 1440px
*   **Breakpoint**: The layout changes at approximately `600px` (or `48em`).

### Required Media Query Structure
Here is the media query structure you will need in your CSS to handle the responsive padding changes. 

```css
/* =========================================
   Mobile Default (Base CSS)
   ========================================= */
.card {
  /* Apply mobile padding here */
  padding: 24px; 
  width: 100%;
  max-width: 384px;
}

/* =========================================
   Desktop Breakpoint (min-width: 600px)
   ========================================= */
@media (min-width: 600px) {
  .card {
    /* Increase padding for desktop */
    padding: 40px; 
  }
}
```
*(Note: The font sizes do not change between mobile and desktop, so there is no need to put font-size overrides inside the media query).*