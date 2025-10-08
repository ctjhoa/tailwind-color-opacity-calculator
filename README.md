# Tailwind CSS Color Opacity Calculator

A simple, powerful web-based tool to calculate the optimal CSS opacity needed to blend a base color onto a specific background to perfectly match a target color. This is especially useful for developers working with Tailwind CSS v4's new opacity modifier syntax (e.g., text-gray-900/85).

## ✨ Features

- **Optimal Opacity**: Finds the best opacity value (from 0 to 100) to achieve the desired visual color.
- **Color Space Aware**: Uses the OKLCH color space for calculations, ensuring perceptually accurate color blending and comparisons.
- **Tailwind Native Colors**: Includes a comprehensive list of the default Tailwind CSS color palette for easy lookup.
- **Custom Colors**: Supports custom color palettes by allowing you to paste your CSS content with oklch color variables (e.g., --color-steel-900: oklch(...)).
- **Visual Feedback**: Shows color swatches for the target color and the final blended color for easy comparison.
- **Instant Utility Class**: Provides the exact Tailwind CSS class with the calculated opacity modifier to use in your project.
- **No Dependencies**: Built with vanilla HTML, Tailwind CSS (via CDN), and JavaScript. No build step required.

## 🚀 How to Use

- **Open the Calculator**: Access the live tool hosted on GitHub Pages.
- **(Optional) Add Custom Colors**: If you use a custom color palette, paste the relevant CSS from your stylesheet into the "CSS File Content" text area.
- **Set Background**: Enter the hex code for the background color your element will be placed on (e.g., #ffffff).
- **Define Base Color**: Enter the name of the color you want to apply opacity to (e.g., gray-900 or a custom name like steel-900).
- **Define Target Color**: Enter the name of the color you want the final result to look like (e.g., gray-700).
- **Calculate**: Click the "Calculate Opacity" button to get the result.

## 🛠️ Built With

- **HTML5**
- **Tailwind CSS** (via CDN)
- **Vanilla JavaScript**

The core logic involves converting hex and OKLCH color values, blending them based on an alpha channel, and iterating to find the value that results in the smallest perceptual distance between the blended color and the target color.
