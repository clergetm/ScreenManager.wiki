# The ScreenManager library

###### The current version is v1.0.0.

The ScreenManager library is currently separated into 4 parts.<br>
The methods consists of ANSI Escape code to manipulate the cursor, the terminal... Methods from the `windows.h` header are used.

Please look at:
- [ANSI Wikipedia page](https://en.wikipedia.org/wiki/ANSI_escape_code).
- [Windows console documentation](https://learn.microsoft.com/en-us/windows/console/).
<div id="top"></div>

## ScreenManager header

This header is composed of only two things:

- The typedef of the coordinates used in the library.
- The ANSI Escape CSI _Control Sequence Introducer_

```cpp
typedef tuple<short, short> coordinates; // Tuple of coordinates.
const string ESC = "\033";		 // Escape ANSI Code.
```

<p align="right">(<a href="#top">back to top</a>)</p>

## Border namespace

The Border namespace consists of methods for drawing lines and rectangles (borders) in the terminal.

### Borders

These methods are currently used in two ways:

- Simple border `│`
- Double border `║`

The border is drawn with characters from the list of extended ascii characters. <br>
These borders _can’t_ be combined currently: No characters such as `╡` or `╢` are used.

### Methods

#### Horizontal lines

```cpp
void draw_simple_horizontal_line(short); // Simple border horizontal line.
void draw_double_horizontal_line(short); // Double border horizontal line.
```

Calling these methods will draw from the current position of the _Cursor_ from _left to right_ a horizontal line.

#### Vertical lines

```cpp
void draw_simple_vertical_line(short);	// Simple border vertical line.
void draw_double_vertical_line(short);	// Double border vertical line.
```

Calling these methods will draw from the current position of the _Cursor_ from _top to bottom_ a vertical line.

#### Draw Borders

```cpp
void draw_simple_border(short, short, short, short); // Simple border rectangle.
void draw_simple_border(coordinates, coordinates);   // Simple border rectangle with coordinates tuples.
void draw_double_border(short, short, short, short); // Double border rectangle.
void draw_double_border(coordinates, coordinates);   // Double border rectangle with coordinates tuples.
```

Calling these methods will draw a border (rectangle) _between two points_. <br>

- A point is represented by
  - two _short typed parameters_ or
  - a _coordinates typed parameter_
- The second point **must be further** than the first point

<p align="right">(<a href="#top">back to top</a>)</p>

## Cursor namespace

The Cursor namespace consists of methods for moving the cursor and writing text at a given position.

### Methods
The methods **returning a string** are methods that **must be used** with `cout` in order to be applied.

#### Getter and setters

```cpp
coordinates get_coordinates();		// Getter of coordinates.
string set_coordinates(short, short);	// Setter of coordinates with x and y.
string set_coordinates(coordinates);	// Setter of coordinates with tuple.
```

#### Move the cursor

```cpp
string move_up(short);       // Move the cursor up by a number of lines.
string move_down(short);     // Move the cursor down by a number of lines.
string move_forward(short);  // Move the cursor forward by a number of lines.
string move_backward(short); // Move the cursor backward by a number of lines.
```
The cursor can be moved in the four directions by a `short type parameter named l`:
- l **must** be positive.
- l **cannot be larger** than 32,767 (maximum short value).
More information [here](https://learn.microsoft.com/en-us/windows/console/console-virtual-terminal-sequences#cursor-positioning).

### Writing on position

```cpp
void cout_on_pos(short, short, string);	// Set the coordinates with x and y and write the given message.
void cout_on_pos(coordinates, string);	// Set the coordinates with tuple and write the given message.
```
These methods move the cursor and write the *string type parameter*.

<p align="right">(<a href="#top">back to top</a>)</p>

## Terminal namespace
The Cursor namespace consists of methods related to the Terminal.

### Methods
#### Getters

```cpp
short get_width();	        // Get current Width.
const auto x = get_width;	// Alias of get_witdh.
short get_height();		// Get current Height.
const auto y = get_height;	// Alias of get_height.
coordinates get_size();		// Get current Width and Height.
```

#### Titled the terminal
```cpp
string set_title(string);	// Set the title.
```
Change the title of the terminal (User **must** cout the returned string).

#### Clear the terminal
```cpp
string clear();				// Clear the terminal.
```
Remove every typed character from the terminal (User **must** cout the returned string).

<p align="right">(<a href="#top">back to top</a>)</p>
