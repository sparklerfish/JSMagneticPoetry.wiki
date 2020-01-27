# JavaScript Project Proposal: Magnetic Poetry
## Background:
Magnetic Poetry is an activity that consists of small magnetic tiles with words printed on them that can be used to assemble sentences/poems.  They are available in different sets of word themes.  This project will mimic this experience with drag-and-drop word tiles that can be placed on a virtual "fridge".

## Functionality and MVP:
With this Magnetic Poetry application, users will be able to:
- Drag and drop word tiles to form arrangements of sentences/poems
- "Reset" the board to clear current poems and wipe the fridge clean
- Select different themes to generate a new set of thematic word tiles

## Wireframes:
![](https://github.com/sparklerfish/JSMagneticPoetry/blob/master/js-proposal-wireframe.jpg?raw=true)

## Architecture and Technologies:
This project will be implemented with the following technologies:

- JavaScript for application logic
- HTML5 canvas for rendering the word tiles and "fridge" environment
- DataMuse API for sourcing word collections

## Implementation Timeline:
### Day 1:
- Draw the fridge and general layout for word "bin".
- Learn how to use JS along with Canvas to make clickable and draggable rectangles.
- Explore word API and decide on appropriate queries for creating themed poetry sets.
### Day 2:
- Get the words to render on the rectangles and have the rectangle size set dynamically depending on the length of the word.
- Make sure the word and rectangle both drag together!
- Add reset or clear button to clear the fridge of words.
### Day 3:
- Implement toggleable options to change the word themes.
- Selecting a new theme will clear the current words and provide a new set of thematic words.
### Day 4:
- Style and polish all elements. Tackle any lingering bugs.
- If time: implement font, color, other style customizations that user can select.
