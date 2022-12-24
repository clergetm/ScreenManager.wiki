# How to use the ScreenManager Library
You will find here a few examples of how to use this library:
In the Visual Studio projet you will currently find three examples:

<div id="top"></div>

# First Example
## What is used
This first example shows you:
- Change the title of the terminal
    ```cpp
    Terminal::set_title("First test");
    ```
- How to move the cursor 
    ```cpp
    Cursor::set_coordinates(short, short);
    ```
- How to draw horizontal and vertical lines
    ```cpp
    Border::draw_simple_horizontal_line(short);
    Border::draw_double_horizontal_line(short);
    ```
- How to move the cursor and write a message
    ```cpp
    Cursor::cout_on_pos(40, 10, "Hello, world!");
    ```
## Outcome

![image](https://user-images.githubusercontent.com/72934560/209448529-f392b4b4-793a-42d0-a7f7-0cad9d4672a9.png)

<p align="right">(<a href="#top">back to top</a>)</p>

# Second Example
## What is used
This example shows you:
- How to draw border:
   ```cpp
   Border::draw_simple_border(short, short, short, short);
   ```
- How to refresh the terminal:
    ```cpp
    Terminal::clear();
     ```
## Outcome
![second_example](https://user-images.githubusercontent.com/72934560/209448805-57205fa2-1dd8-4a74-8154-286fba1632ad.gif)

<p align="right">(<a href="#top">back to top</a>)</p>

# Third Example
This example is a bit more complex than the other, please look further into the code.

## What is used

- Set the title
- Draw borders
- Draw lines
- Move the cursor
- Write messages

## Outcome

![image](https://user-images.githubusercontent.com/72934560/209448958-eac84ddf-d1bd-4da2-a490-5dddebc554b0.png)


<p align="right">(<a href="#top">back to top</a>)</p>
