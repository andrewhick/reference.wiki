How to create SVG (Scalable Vector Graphics) images.

**This page is a work in progress**

## SVG syntax

### Main tag

```HTML
<svg width="400" height="400" viewBox="0 0 400 400" aria-label="My first graphic">
<!-- svg content goes here -->
</svg>
```

### Common properties

The following properties are shared between elements.

TO DO: SVG1 doesn't allow all properties to be specified in a stylesheet.

|Property|What it's for|Can use as style?|
|---|---|---|
|fill|Specify a colour to fill a shape with, such as `#dd0`, `none` or other values|yes|
|stroke|Specify a stroke colour for a shape, such as `#222` or other values|yes|

### Rectangles

```HTML
<rect x="0" y="0" width="600" height="400" fill="#fff" />
```

* **x,y**: coordinates of the top left corner
* **width, height**: width and height in pixels
* **rx,ry**: the radius by which the corners will be rounded (split into horizontal and vertical)

### Circles and ellipses

### Styles

### Paths

## Guides

The following guides from Josh W Comeau are brilliant and helped me create my first SVG images:

* [A Friendly Introduction to SVG](https://www.joshwcomeau.com/svg/friendly-introduction-to-svg/)
* [An interactive guide to SVG paths](https://www.joshwcomeau.com/svg/interactive-guide-to-paths/)

