# Welcome to the ScreenManager wiki!

<div id="top"></div>

# Install the static Library using Visual Studio
The steps followed are from [here](https://learn.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-static-library-cpp?view=msvc-170#UseLibInApp).

## Step one: Add the reference
Before using the static library, you **must** reference it. 
1. **Right click** on the _Client project_
2. **Choose** _Add > Reference_
3. **Select** ScreenManager in the dialog box and then **click** on OK.

![step_1](https://user-images.githubusercontent.com/72934560/209449501-852c7449-ef78-4dd0-b838-2b75dcdb3c5f.gif)

<p align="right">(<a href="#top">back to top</a>)</p>

## Step two: Modify the included directories path
1. **Right click** on the _Client project_
2. **Choose** _Properties_
3. **Choose** _Configuration Properties > C/C++ > General_
4. **Select** _Additional Include Directories_
5. **Add** `$(SolutionDir)`

![step_2](https://user-images.githubusercontent.com/72934560/209449748-bdd43e8b-1f62-4274-a1b6-76804b6cfc32.gif)

## Now
You can include ScreenManager’s header in your Client Project
```cpp
#include "Cursor.h"
```

<p align="right">(<a href="#top">back to top</a>)</p>
