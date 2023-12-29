Here are the most important things surrounding the GUI-Framework in MaslOS2.

## Basics

### Important Classes

### Components and how to create/add them

### Event Handling

### The Render Loop

## Creating your first GUI program


## The Gui Instance
You can learn how to create a simple program [here](https://github.com/marceldobehere/MaslOS-2/wiki/Application-Development-for-MaslOS2#creating-your-first-program).

Here is the code for a simple GUI program:
```cpp
#include <libm/gui/guiInstance.h>
#include <libm/gui/guiStuff/components/rectangle/rectangleComponent.h>
#include <libm/wmStuff/wmStuff.h>
#include <libm/cstrTools.h>
#include <libm/heap/heap.h>

using namespace GuiComponentStuff;

int main(int argc, char** argv)
{
    initWindowManagerStuff();
 
    // Request Window
    Window* window = requestWindow();
    if (window == NULL)
        return -1;
    
    // Set the title
    _Free(window->Title);
    window->Title = StrCopy("Hello World!");

    // Set the width and height to 200x200
    window->Dimensions.width = 200;
    window->Dimensions.height = 200;

    // Actually send the changes to the desktop
    setWindow(window);

    // Create the GUI Instance and initialize it
    GuiInstance* gui = new GuiInstance(window);
    testGui->Init();

    // Create a purple rectangle with the size 60x20 which is a child of the main screen component.
    RectangleComponent* testRect = new RectangleComponent(Colors.purple, ComponentSize(60, 20), testGui->screen);
    // Set the position to (100, 20)
    testRect->position = Position(100, 20);
    
    // Add the rectangle to the actual screen component.
    testGui->screen->children->Add(testRect);

    // Our program should run as long as our main window is open
    while (!CheckForWindowClosed(window))
    {
        // Update and render the frame
        testGui->Render(true);

        // Wait until we get a message
        programWaitMsg();
    }

    return 0;
}
```


## Components

### Base Component

### Rectangle Component

### Box Component

### Button Component

### Text Component

### Advanced Text Component

### Textfield Component

### Image Rectangle Component

### Canvas Component

### Screen Component

## Component Renderer

## MAAB Bindings

[MAAB](https://github.com/marceldobehere/MAAL-Marcels-Amazing-Assembly-Language) also has access to the GUI Framework, same as in MaslOS.

You can find the documentation for that stuff in the [Wiki for MaslOS](https://github.com/marceldobehere/MaslOS/wiki).