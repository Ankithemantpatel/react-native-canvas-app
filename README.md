
# React Native SVG Drawing Canvas

A simple freehand drawing canvas built with React Native using `PanResponder` and `react-native-svg`.

## Features

* Draw with touch gestures
* Smooth curves using SVG quadratic Bézier paths
* Real-time stroke rendering
* Lightweight implementation with no external drawing libraries
* Rounded line caps and joins for a natural handwriting effect

## Demo

The canvas allows users to draw directly on the screen by dragging their finger across the drawing area. Points are collected during touch movement and converted into a smooth SVG path.

## Dependencies

```bash
npm install react-native-svg
```

or

```bash
yarn add react-native-svg
```

## How It Works

### Touch Handling

The component uses React Native's `PanResponder` to capture touch events:

* `onPanResponderGrant` — starts a new stroke
* `onPanResponderMove` — records touch points while drawing
* `onPanResponderRelease` — completes the stroke

### Point Collection

Each touch position is stored as:

```javascript
{
  x: locationX,
  y: locationY
}
```

Small movements below a threshold are ignored to reduce noise and improve performance.

### Path Smoothing

Instead of connecting points with straight lines, the implementation generates smooth quadratic Bézier curves:

```svg
Q controlX controlY endX endY
```

Midpoints between consecutive points are used to create a smoother drawing experience.

Example:

```javascript
const midX = (prev.x + curr.x) / 2;
const midY = (prev.y + curr.y) / 2;
```

Resulting SVG path:

```text
M x y
Q controlX controlY endX endY
T nextX nextY
```

### Rendering

The generated path is rendered using:

```jsx
<Path
  d={path}
  stroke="#222"
  strokeWidth={5}
  fill="none"
  strokeLinecap="round"
  strokeLinejoin="round"
/>
```

## Project Structure

```text
App.js
├── PanResponder
├── Point Collection
├── Smooth Path Generation
└── SVG Rendering
```

## Future Improvements

* Multiple strokes support
* Undo/Redo functionality
* Eraser tool
* Stroke color picker
* Adjustable stroke width
* Save drawing as SVG or image
* Pressure-sensitive drawing support
* Performance optimizations for large drawings

## Technologies Used

* React Native
* PanResponder
* react-native-svg

## License

MIT License
