Starting from version 2.5.0 codename "Xalapa", it is possible to write add-ons for Brushshe in Python.

## Running an add-on

In the top menu, click **"More"** -> **"Run add-on"**. In the file dialog, select the add-on file with the `.py` extension.

> [!WARNING]
> Make sure that add-on is safe and that you trust it.

## Creating your own add-on

Minimal example that draws a line (`example.py`):

```python
def register(brushshe):
    brushshe.draw_line(100, 100, 200, 200)
```

## Metadata
Starting from version 2.7.0 "Zviahel", you can add an optional `metadata` dictionary. If you add it, it will be displayed in the Add-on Manager.

```python
metadata = {
    "author": "Bill Smith",
    "version": "0.7",
    "description": "Awesome paint tool",
}

def register(brushshe):
    do_something()
```

## Functions

+ **draw_line(x1, y1, x2, y2)**
+ **undo()**
+ **redo()**
+ **new_picture(color, mode)**

```python
brushshe.new_picture("red", "RGB")
```

+ **rotate(degree)**
+ **other_bg_color()**
+ **change_color(new_color)**
+ **crop_picture(x1, y1, x2, y2)**
+ **open_from_file()**
+ **flip_brush_colors()**
+ **remove_white_background()**
+ **set_addon_tool_size(size)**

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

So far, the ability to write add-ons is experimental, and what you want may be unavailable.