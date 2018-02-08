# (UML) Shapes in Bloc


<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [ ] [(UML) Shapes in Bloc](#uml-shapes-in-bloc)
	- [ ] [Shapes](#shapes)
		- [x] [Layouting Within Shapes](#layouting-within-shapes)
		- [x] [Shapes Within Shapes](#shapes-within-shapes)
	- [ ] [Lines](#lines)
		- [ ] [Line Manual Routing](#line-manual-routing)
		- [ ] [Line End Markers](#line-end-markers)
		- [ ] [Line Ends Follow Shape](#line-ends-follow-shape)
		- [ ] [Styled Lines](#styled-lines)
		- [ ] [Line Labels](#line-labels)
		- [ ] [Lines Between Lines](#lines-between-lines)
		- [ ] [Line To Line](#line-to-line)
		- [ ] [Unified Lines](#unified-lines)
		- [ ] [Lines Across Boundaries](#lines-across-boundaries)
	- [ ] [Interactions](#interactions)
		- [ ] [Dragging](#dragging)
		- [x] [Resizable Elements](#resizable-elements)
		- [ ] [Selectable Elements](#selectable-elements)
		- [ ] [Marquee Selection](#marquee-selection)
	- [ ] [View](#view)
		- [ ] [Zooming](#zooming)
		- [ ] [Panning](#panning)
	- [Advanced](#advanced)
		- [ ] [Drag And Drop](#drag-and-drop)
		- [ ] [In-place Text Editing](#in-place-text-editing)

<!-- /TOC -->

## Shapes

### Layouting Within Shapes

- [x] Layouting Within Shapes

![](figures/class-box.png)

* independent font sizes and styles
* independent text alignment
* compartments separated by horizontal lines
* the outer box can be resized

### Shapes Within Shapes

- [x] Shapes Within Shapes (also dynamically added and removed)

![](figures/compartments.png)
![](figures/statemachine.png)

## Lines

### Line Manual Routing

- [ ] Movable endpoints

![](figures/movable-endpoints.png)

- [ ] Segmented line

![](figures/segmented-line.png)

- [ ] Self-edge (rectangular and circular/bezier)

### Line End Markers

- [ ] Line end markers

(non-exhaustive list; also confusing names for arrows :))
![](figures/line-end-markers.png)
![](figures/custom-markers.png)

- [ ] Combination of markers

![](figures/multiple-markers.png)

- [ ] Markers anywhere on the line

![](figures/line-markers-any.png)

### Line Ends Follow Shape

- [ ] Line Ends Follow Shape - rectangle, ellipse, rectangle with rounded corners
- [ ] Line Ends Follow Shape - arbitrary shapes

![](figures/lines-follow-shape.png)

### Styled Lines


- [x] Styled Lines - Color, Thickness
- [x] Styled Lines - Dashes

![](figures/styled-lines.png)

### Line Labels

- [ ] Line Labels
- [ ] Line Labels do not overlap other labels or shapes when possible

![](figures/line-labels.png)

### Lines Between Lines

- [ ] Lines Between Lines (with labels)

![](figures/line-between-lines-1.png)
![](figures/line-between-lines-2.png)
![](figures/line-between-lines-3.png)

### Line To Line

- [ ] Line To Line

![](figures/line-to-line.png)

### Unified Lines

- [ ] Unified Lines
- [ ] Unified Lines with labels

![](figures/unified-lines.png)

### Lines Across Boundaries

- [ ] Lines Across Boundaries

(e.g. `/t2`)
![](figures/statemachine.png)


## Interactions

### Dragging

- [x] Draggable Elements (within parent)

- [ ] Grid-constrained

![](figures/grid-draggable.png)

- [ ] Outline dragging

![](figures/ghost-draggable.png)

### Resizable Elements

- [x] Resizable Elements
- [ ] Custom Cursors

![](figures/resizable.png)

### Selectable Elements

- [x] Selectable Elements

![](figures/selectable-elements.png)

### Marquee Selection

- [ ] Marquee Selection

![](figures/marquee-selection.png)

## View

- [ ] Zooming
- [ ] Panning

## Advanced

- [ ] Canvas Preview/Minimap

![](figures/canvas-preview.png)

### Drag And Drop


- [ ] Pickable/Droppable Elements

![](figures/dnd/dnd.gif)


### In-place Text Editing

- [ ] In-place Text Editing

![](figures/editable-text-1.png)
![](figures/editable-text-2.png)
![](figures/editable-text-3.png)
![](figures/editable-text-4.png)
