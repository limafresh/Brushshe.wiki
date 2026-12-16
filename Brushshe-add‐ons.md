> [!NOTE]
> This document is written for Brushshe 2.9.0 "Bucharest" and later versions. For older versions, the add-on system turned out to be faulty.

Starting from version 2.5.0 codename "Xalapa", it is possible to write add-ons for Brushshe in Python.

## Running an add-on

In the top menu, click "Add-ons". In the window that opens, you can install the add-on or run it without installation.

## Creating your own add-on

Minimal example that draws a line (`example.py`):

```python
def register(brushshe):
    brushshe.draw_line(100, 100, 200, 200)
    brushshe.canvas.update_canvas()
    brushshe.record_action()  # Optional. Saves the action to history for undo/redo.
```

Just 4 lines! 😀

You can view examples of add-ons [here](https://github.com/limafresh/Brushshe/tree/main/Brushshe/addons).

## Metadata

```python
metadata = {
    "author": "Bill Smith",
    "version": "0.7",
    "description": "Awesome paint tool",
    "tool": ("Heart", 2, 1, 50, "cross")  # Adds a slider for changing the tool size to the top bar
}

def register(brushshe):
    do_something()
```

### "tool" tuple items

1. Tool name: *str*
2. Tool thickness: *int | None*
3. From (tool thickness): *int | None*
4. To (tool thickness): *int | None*
5. Cursor: *str*
6. Percent (optional): *bool*
7. Add change brush shape button (optional): *bool*

## Functions

+ **draw_line(x1: float, y1: float, x2: float, y2: float, color: str | None = None, thickness: float | None = None, shape: str | None = None)**
+ **new_picture(color: str = "#FFFFFF", mode: str = "RGB", size: tuple[int, int] = (640, 480))**

```python
brushshe.new_picture("red", "RGB", (400, 400))
```

+ **crop_picture(x1: float, y1: float, x2: float, y2: float)**
+ **record_action()**
+ **get_contrast_color() -> str**
+ **get_tool_size() -> int**
+ **get_brush_shape() -> str**
+ **snap_to_square(x0: float, y0: float, x1: float, y1: float) -> tuple[float, float]**

## Variables

+ **tool_config_docker: customtkinter.CTkFrame**

A place where you can add widgets, for example, buttons:

```python
import customtkinter as ctk

def register(brushshe):
    btn = ctk.CTkButton(brushshe.tool_config_docker, text="My button")
    btn.pack(side="left", padx=1)
```

+ **canvas: [BrCanvas](https://github.com/limafresh/Brushshe/blob/main/Brushshe/ui/br_canvas.py)**
