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

## Metadata

```python
metadata = {
    "author": "Bill Smith",
    "version": "0.7",
    "description": "Awesome paint tool",
    "tool": ["Heart", 2, 1, 50, "cross"] # 1) tool name 2) brush thickness 3) from (brush thickness) 4) to 5) cursor
}

def register(brushshe):
    do_something()
```

## Functions

+ **draw_line(x1, y1, x2, y2[, color])**
+ **undo()**
+ **redo()**
+ **new_picture([color[, mode[, size]]])**

```python
brushshe.new_picture("red", "RGB", (400, 400))
```

+ **rotate(degree)**
+ **other_bg_color()**
+ **change_color(new_color)**
+ **crop_picture(x1, y1, x2, y2)**
+ **open_from_file()**
+ **flip_brush_colors()**
+ **remove_white_background()**
+ **set_addon_tool_size(size)**
+ **record_action()**
+ **get_contrast_color()**
+ **get_tool_size()**
+ **snap_to_square(x1, y1, x2, y2)**

## Variables

+ **tool_config_docker**

A place where you can add widgets, for example, buttons:

```python
import customtkinter as ctk

def register(brushshe):
    btn = ctk.CTkButton(brushshe.tool_config_docker, text="My button")
    btn.pack(side="left", padx=1)
```

+ **canvas**