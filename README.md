# Brew & Bloom Cafe

A contemporary, multi-page landing website built for **Brew & Bloom**—an urban sanctuary bridging the gap between artisanal coffee culture and botanical serenity.

This project is styled with **Warm Minimalism**, focusing on heavy whitespace for mental clarity and organic earth tones.

## 🌿 Live Local Demo
The project is hosted as a local static website. 

To run it locally:
1. Navigate to the folder:
   ```bash
   cd brew_and_bloom
   ```
2. Start a simple web server (e.g., Python or Node.js):
   * Using Python 3:
     ```bash
     python -m http.server 8080
     ```
   * Using Node.js:
     ```bash
     npx http-server -p 8080
     ```
3. Open [http://localhost:8080](http://localhost:8080) in your browser.

---

## ✨ Features

- **Home Page (`index.html`)**: Features an editorial hero banner with translucent glassmorphic typography card, locations overview, let's connect form, and a dynamic workshop scheduling system.
- **Menu Page (`menu.html`)**: Showcases botanical and artisanal sections (Coffee, Salads, Soups, Desserts) styled with dotted leader pricing grids.
- **Dotted Price Leaders**: Precise align-to-right dotted layout for menu items.
- **Owner-Only Authentication Modal**: Clicking **Manage Events** opens a secure login prompt.
  - **Passkey**: `bloom123`
  - **Fail state**: Entering an incorrect key clears the input and warns: `kindly reachout to us for any inquiries`.
  - **Faint Background Overlay**: Uses a semi-transparent blur filter overlay backdrop, leaving the event section visible behind the login box.
- **Dynamic Local Event Manager**: Once authenticated, the owner can add, edit, or delete scheduled events which persist on-the-fly via `localStorage`.

---

## 🎨 Design System

### Colors
- **Primary Coffee (#502f15)**: branding elements, primary buttons, high-level headers.
- **Background Cream (#fff8f5)**: off-white parchment background.
- **Secondary Taupe (#715a46)**: cards, borders, and subtitle styling.
- **Accent Sage Green (#a3b18a)**: botanical chips and tag items.

### Typography
- **Headlines & Display titles**: *Literata* (serif)
- **Body & Captions**: *DM Sans* (sans-serif)
- **Overlines**: uppercase *DM Sans* with generous letter spacing.

### Layout Details
- Standardized `1120px` max-width 12-column grid container.
- Large section whitespace margins (`80px` gaps on desktop, `40px` on mobile viewports).
- Thin secondary outlines (`1px solid 20% opacity`) and tonal depth layering instead of heavy drop shadows.
