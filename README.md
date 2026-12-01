# Contact Us Form# Contact Us Form

A responsive, accessible HTML and CSS contact/registration form styled with a clean card layout on a deep blue background.

## Features

* **Responsive Design:** Adapts smoothly to mobile screens (`max-width: 480px`) with adjusted padding and container widths.
* **Accessibility (a11y):** Uses semantic HTML (`<main>`, `<fieldset>`, `<legend>`), ARIA attributes (`role="main"`, `aria-labelledby`, `aria-required`), and explicit label associations.
* **Form Fields:**
  * **Full Name** (`text`, required, `autocomplete="name"`)
  * **Email Address** (`email`, required, `autocomplete="email"`)
  * **Create Password** (`password`, required, `autocomplete="new-password"`)
  * **Gender** (`radio` group: Male / Female, required)
  * **Your Message** (`textarea`, required, vertically resizable)
* **Interactive States:** Smooth border/shadow focus rings on inputs and hover/focus states on the submit button.

## Project Structure

    contact-form/
    └── index.html    # Complete HTML structure and embedded CSS styles

## Getting Started

1. Save the HTML code as `index.html`.
2. Open `index.html` directly in any modern web browser.
3. *(Optional)* Import the `Inter` font from Google Fonts in the `<head>` if you want it rendered on devices without it installed locally:

    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">

## Customization & Notes

* **CSS Selector Bug:** In the `<style>` block, `- { box-sizing: border-box; }` should be updated to `* { box-sizing: border-box; }` so the universal box-sizing rule applies properly.
* **Input Height:** `min-height: 80px` is currently applied to all text, email, and password inputs alongside `textarea`. If you want standard single-line inputs, move `min-height: 80px; resize: vertical;` into a separate `textarea` rule.
* **Form Submission:** The `<form>` currently uses `action="#"` and `novalidate`. Update the `action` attribute with your backend endpoint and remove `novalidate` (or add JavaScript validation) before deploying to production.tandard single-line inputs, move `min-height: 80px; resize: vertical;` into a separate `textarea` rule.
* **Form Submission:** The `<form>` currently uses `action="#"` and `novalidate`. Update the `action` attribute with your backend endpoint and remove `novalidate` (or add JavaScript validation) before deploying to production.
