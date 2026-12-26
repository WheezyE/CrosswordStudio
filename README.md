# Crossword Studio

A single-file browser app (.html file) that turns scanned crossword pages into editable puzzles and saves them as `.puz` or `.ipuz`.

<img width="1607" height="807" alt="image" src="https://github.com/user-attachments/assets/4d6645c7-3656-47b2-b2a3-aaf2bdffc9ee" />

## Use

Download `crossword-studio.html` from this repo, then open it in a modern browser. There is nothing to install. OCR needs an internet connection to download Tesseract.js.

## Features
 
- Import JPEG, PNG and HEIC images, or `.puz`, `.ipuz` and `.json` puzzles
- Automatic guessing of the grid and clue boxes and of the grid size
- Correction of tilt, keystone and smile (curved page) distortion within the boxes you analyze
- A solved grid doubles as a check on black and white squares
- OCR of clues and of a solved grid, with a spell-check and a second reading of doubtful words
- Grids from 3 to 40 squares wide and high
- Circled squares and multi-letter squares (up to 8 letters)
- Title, author and an optional custom background (image file or URL)
 
## Importing a puzzle from photos
 
1. Click **Import Puzzle** and choose the page with the grid and clues.
2. For a solved grid on another page, click **Add another page**. The **✕** beside a page tab deletes it.
3. Check the boxes. Drag a box to move it, or drag an edge or corner to resize it. Keep the grid box close to the grid's outer edge.
4. To add a box, choose a **Draw** button and drag on the page. The **✕** on the Across or Down button deletes the newest box of that type on the current page.
5. Draw a **Solved Grid** box if you have the answers.
6. Check **Columns** and **Rows**, which are counted from the grid box when you import or draw it.
7. Click **Analyze Defined Regions**, then **Apply to Grid**. Adding or removing an Across or Down box during analysis stops it.

The blank grid decides which squares are black. The solved grid settles squares that are hard to read, unless the two grids differ too much (for example, a solution to a different puzzle).

Several Across or Down boxes are joined into one list, read by page and then left to right (top to bottom if stacked). The imported page is shown as photographed; distortion is corrected only inside the boxes.
 
After applying, the straightened solved grid appears beside the puzzle and the clue images beside the clue lists.
 
## Editing
 
| Action | How |
|---|---|
| Fill a word | Click a square and type |
| Switch across/down | Click the square again, or press Space |
| Move around | Arrow keys |
| Several letters in one square | Hold Shift while typing, then release |
| Black square | Right-click, or press `#` |
| Circle | Shift-click, press `.`, or long-press on a touch screen |
 
| Colour | Meaning |
|---|---|
| Green | Current word |
| Yellow | Imported text that may be wrong |
| Light blue | Edited by you; later scans will not overwrite it |
 
The colours are not saved in puzzle files.

Only clue numbers that exist in the grid are shown and exported. If you change black squares, text for a removed number is listed under its column and returns if the number does. Clues stay with their number, so check them after any renumbering.

**New Grid** clears the puzzle and any scanned pages. Importing a new scan without it merges into the current puzzle.
 
## Saving
 
Click **Save puzzle** and choose a format.
 
- `.ipuz` is best for unfinished work, because empty squares stay empty.
- `.puz` needs a letter in every square, so empty ones are saved as `X`. A puzzle with no answers at all reopens blank.
 
## Tips for good results
 
Use even light, lay the page as flat as you can, fill the frame with the puzzle and keep your fingers off the print. Always proofread against the preview images.
 
## Known limitations
 
- OCR makes mistakes, including ones that are not highlighted. Correct words and names can also be highlighted.
- Very faint grid lines or a strongly curled page can cause wrong black squares.
- Smile correction assumes one smooth curve. Sharp bends near a book's spine may not be corrected, and bowed clue text is less reliable than bowed grids.
- Leading dots (`...`) and apostrophes in clues are sometimes lost.
- OCR is set up for printed English, not handwriting.
- Scrambled (locked) `.puz` answers are left blank.


## Credits
100% vibecoded with Google and Claude for my own personal use, but I wanted to share this cool thing with anybody else who needed it.

