# Brushshe add-ons

Starting from version 2.5.0 codename "Xalapa", it is possible to write add-ons for Brushshe in Python.

## How to launch add-on?

In the top menu, click **"More"** -> **"Run add-on"**. In the file dialog, select the add-on file with the `.py` extension.

> [!WARNING]
> Make sure that add-on is safe and that you trust it.

## Creating your own add-on

Minimal example that draw line (`example.py`):

```python
def register(brushshe):
    brushshe.draw_line(100, 100, 200, 200)
```

More code examples are available [here](https://github.com/limafresh/Brushshe/wiki/Add%E2%80%90ons-code-examples).

## Supported functions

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

So far, the ability to write add-ons is experimental, and what you want may be unavailable.