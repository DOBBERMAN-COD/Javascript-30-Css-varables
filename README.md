# CSS Variables Project - JavaScript30 Day 3

## Overview

This project demonstrates how to use CSS Custom Properties (CSS Variables) with JavaScript to create an interactive image editor. Users can adjust image spacing, blur effect, and background color in real-time using intuitive controls.

## Features

- **Real-time Updates**: Changes are applied instantly as you adjust controls
- **CSS Variables**: Modern CSS Custom Properties for dynamic styling
- **Interactive Controls**: Range sliders and color picker for image manipulation
- **Responsive Design**: Clean, centered layout that works on all devices
- **Visual Feedback**: Immediate visual changes as you interact with controls

## Demo

The project displays a high-resolution image from Pexels that users can manipulate using three controls:

- **Spacing**: Controls the padding around the image
- **Blur**: Applies a Gaussian blur filter
- **Base Color**: Changes the background color behind the image

## Project Structure

```
03 - CSS Variables/
├── index-START.html    # Complete working implementation
├── index-FINISHED.html # Alternative finished version
└── README.md          # This documentation
```

## How It Works

### CSS Variables

The project uses CSS Custom Properties defined in the `:root` selector:

```css
:root {
  --base: #ffc600;
  --spacing: 10px;
  --blur: 10px;
}
```

### JavaScript Integration

The JavaScript code listens for changes on all input controls and updates CSS variables dynamically:

```javascript
const input = document.querySelectorAll(".controls input");

function handleUpdate() {
  const suffix = this.dataset.sizing || "";
  document.documentElement.style.setProperty(
    `--${this.name}`,
    this.value + suffix
  );
}

input.forEach((input) => input.addEventListener("change", handleUpdate));
input.forEach((input) => input.addEventListener("mousemove", handleUpdate));
```

## Controls

### Spacing Control

- **Type**: Range slider
- **Range**: 10px to 200px
- **Default**: 10px
- **Effect**: Adjusts padding around the image

### Blur Control

- **Type**: Range slider
- **Range**: 0px to 25px
- **Default**: 10px
- **Effect**: Applies blur filter to the image

### Base Color Control

- **Type**: Color picker
- **Default**: #ffc600 (golden yellow)
- **Effect**: Changes the background color behind the image

## Technical Implementation

### HTML Structure

- Semantic HTML5 structure
- Accessible form controls with proper labels
- Responsive image sizing (500px height, auto width)

### CSS Features

- CSS Custom Properties (variables)
- Flexbox for centering layout
- CSS filters (blur effect)
- Dark theme styling (#193549 background)
- Helvetica Neue font for clean typography

### JavaScript Features

- `querySelectorAll` for efficient element selection
- Event delegation with `forEach`
- Template literals for dynamic property names
- Data attributes (`data-sizing="px"`) for unit handling
- Real-time updates on both `change` and `mousemove` events

## Browser Compatibility

- **Modern Browsers**: Full support for CSS Custom Properties
- **Mobile**: Touch-friendly controls
- **Performance**: Smooth real-time updates

## Learning Objectives

By studying this project, you'll learn:

- How CSS Custom Properties work
- JavaScript DOM manipulation techniques
- Event handling for user interactions
- Real-time CSS updates with JavaScript
- Modern web development patterns

## Getting Started

1. Open `index-START.html` in any modern web browser
2. Use the controls to adjust the image appearance
3. Examine the source code to understand the implementation
4. Try modifying values to see different effects

## Code Flow

1. **Initialization**: JavaScript selects all input elements
2. **Event Binding**: Adds event listeners for change and mousemove
3. **User Interaction**: User adjusts sliders or color picker
4. **Update Function**: Reads values and updates CSS variables
5. **Visual Update**: CSS re-renders with new variable values
6. **Real-time Feedback**: Image appearance changes immediately

## Customization Ideas

- Add more image filters (brightness, contrast, saturation)
- Include multiple images with individual controls
- Add preset combinations
- Save/load configurations
- Export edited image

## Resources

- [MDN: CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/--*)
- [Can I Use: CSS Variables](https://caniuse.com/css-variables)
- [JavaScript30 Course](https://javascript30.com/)

## Image Credit

- Photo by Pexels from https://images.pexels.com/
- Image ID: 31211049

## License

This project is part of the JavaScript30 course by Wes Bos. Feel free to use for learning purposes.
