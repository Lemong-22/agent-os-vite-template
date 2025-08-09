# Design System & UI Guidelines: LE-REMINDER

This document outlines the visual style, components, and user experience principles for the application, inspired by a high-tech "Gundam" aesthetic applied to a modern note-taking app layout.

## 1. General Design Philosophy
- **Style:** Elegant, high-tech, modern, and clean.
- **Goal:** An intuitive and easy-to-understand interface with a strong, memorable visual identity. The UI should feel engineered and precise, yet simple to navigate.
- **Core Principle:** Functionality is paramount, with visual flair used to enhance, not distract.

## 2. Color Palette ("Gundam Scheme")
- **Primary Background:** `#212328` (A very dark charcoal, not pure black, giving a "hangar" or "cockpit" feel).
- **Component/Card Background:** `#E0E0E0` (An off-white, light grey like the main body of a mech, which we'll call "Mecha White").
- **Primary Accent (for main actions):** `#D92525` (A strong, heroic red, inspired by the Gundam's accents, which we'll call "Gundam Red").
- **Secondary Accent (for highlights/focus):** `#1E88E5` (A deep, vibrant blue, also from the Gundam, which we'll call "Gundam Blue").
- **Main Text (on dark background):** `#F0F0F0` (A clear, bright off-white).
- **Primary Text (on light background):** `#1C1C21` (Dark charcoal text for use on "Mecha White" cards).
- **Secondary Text (for dates/metadata):** `#8A8F98` (A muted, "stealth" grey).

## 3. Typography
- **Font Family:** "Inter" or another clean, modern sans-serif font.
- **Headings (h1, h2):** Font weight `bold` (700) using the Main Text color.
- **Body Text:** Font weight `regular` (400).
- **Folder Titles:** Font weight `semibold` (600).

## 4. Core Components Style
- **Buttons (Primary Action):**
  - Such as a "New Note" (+) button.
  - Background: "Gundam Red" (`#D92525`).
  - Text: White.
  - Shape: Circular or a square with slightly rounded corners (`rounded-lg`).
- **Folder Cards (Grid View):**
  - Layout: A grid of squares with rounded corners, as seen in the reference app.
  - Background: Use a set of predefined, bold colors for each category folder (e.g., green for Recipes, blue for UI/UX, etc.) to make them easily distinguishable.
  - Icon: A simple folder icon inside, with the folder title below it.
- **Note Cards (List View):**
  - Background: "Mecha White" (`#E0E0E0`).
  - Text: "Primary Text" (`#1C1C21`).
  - Header/Tag: Each note can have a colored tag at the top, similar to "Password List" in the reference image. Use "Gundam Red" for important tags.
  - Shadow: A very subtle shadow to make the cards feel like they are floating above the "Charcoal Hangar" background.
- **Search Bar / Input Fields:**
  - Background: A slightly darker shade than the main background (`#1C1C21`).
  - Border: A 1px solid border in "Stealth Grey" (`#8A8F98`).
  - On Focus: The border color should change to "Gundam Blue" (`#1E88E5`).