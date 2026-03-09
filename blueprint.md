
# Lotto Number Generator

## Overview

A simple, visually appealing web application to generate and display random lotto numbers. The application will feature a clean, modern design with interactive elements.

## Project Outline

### Style and Design

*   **Layout:** A centered, card-based layout on a textured background.
*   **Color Palette:** A vibrant and energetic color scheme with gradients and drop shadows.
*   **Typography:** Expressive and clear typography to enhance readability.
*   **Visual Effects:**
    *   Multi-layered drop shadows for a sense of depth.
    *   Soft, deep shadows on cards to make them appear "lifted."
    *   A subtle noise texture on the main background for a premium feel.
*   **Interactivity:** Buttons and other interactive elements will have a "glow" effect.
*   **Iconography:** Icons will be used to improve user understanding and navigation.

### Features

*   **Number Generation:** Generate 6 unique random numbers between 1 and 45.
*   **Animated Drawing:** Animate the display of the generated numbers.
*   **Web Components:** Use a custom `<lotto-ball>` element to display each number, encapsulating its style and behavior.

## Current Plan

1.  **`blueprint.md`:** Create this blueprint file to document the project.
2.  **`index.html`:** Set up the basic HTML structure with a title, a container for the lotto balls, and a "Generate Numbers" button.
3.  **`style.css`:** Apply modern CSS for a visually rich and responsive design, including a textured background, centered layout, and styled components.
4.  **`main.js`:**
    *   Implement the `generateNumbers` function.
    *   Create a `<lotto-ball>` custom element to display the numbers.
    *   Add an event listener to the button to trigger the number generation and display.
