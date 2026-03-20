# Brushshe add-ons

Starting from version 2.5.0 codename "Xalapa", it is possible to write add-ons for Brushshe in Python.

## How to launch addon?

In the top menu, click **"More"** -> **"Run addon"**. In the file dialog, select the add-on file with the `.py` extension.

> [!WARNING]
> Make sure that add-on is safe and that you trust it.

## Creating your own add-on

Minimal example that draw line (`example.py`):

```python
def register(brushshe):
    brushshe.draw_line(100, 100, 200, 200)
```

So far, the ability to write add-ons is experimental, and what you want may be unavailable.