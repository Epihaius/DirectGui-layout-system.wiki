The provided layout system allows any kind of objects that can be given a position and a size to be easily laid out in an intuitive manner. It just needs to be told how those objects should be aligned and sized, relative to each other and to the available space, and what the minimum distances between them should be. These relationships are then maintained, no matter how certain aspects of those objects (e.g. text size) are changed or how the window is resized.


## Overview

This layout system makes use of two basic classes: the `Widget` class and the `Sizer` class.

The Widget class is a wrapper class for widget objects of an existing GUI system. It is meant to be modified; specifically, its `set_pos` and `set_size` methods should be adapted to apply the correct position and size to the actual widget object. Other code that deals directly with the object's position and size will also need to be adjusted.
In short, the Widget class is the "glue" between the existing GUI system and the layout system.

The Sizer class is responsible for computing the layout. All items that are part of the layout need to be added to a sizer.

When the `gui` package is imported and the GUI class is instantiated, one sizer is already created and available:

```python
from gui import *

...
gui = GUI(gui_framework)
main_sizer = gui.sizer
```

Sometimes it can be useful to have a sizer with a minimum size, regardless of its contents. For this purpose, a sizer can be given a "default size", i.e. its minimum size without any items:

```python
sizer.set_default_size((width, height))
```

When a layout is complete or edited, or the minimum size of a widget has changed due to a property change, `GUI.layout` needs to be called to update the layout:

```python
from gui import *

...
gui = GUI(gui_framework)
main_sizer = gui.sizer
...
# Build the layout
...
# update the layout
gui.layout()
```


## Adding and removing items

Three types of items can be added to a sizer:
* Widget class instances;
* `(width, height)` size tuples (to add empty space);
* other (sub-)sizers.

When items are added, the sizer "grows" in a certain direction: either horizontally (left to right) or vertically (top to bottom).

```python
# create a horizontally growing sizer
sizer = Sizer("horizontal")
# wrap an existing GUI object in a Widget instance, so it can be added to
# a sizer
widget = Widget(gui_obj)
# create a vertical sub-sizer
subsizer = Sizer("vertical")
# add the widget to the horizontal sizer...
sizer.add(widget)
# ...followed by some empty space...
sizer.add((20, 0))
# ...to separate it from the sub-sizer
sizer.add(subsizer)
```

Items can also be inserted into a sizer, between previously added items:
 
```python
# insert a widget before the third item in the sizer
sizer.add(widget, index=2)
```

Items can be retrieved from a sizer, but the object returned will be an instance of a special `SizerItem` class, which is dedicated to managing certain sizer-related properties associated with the item. This class also serves as an abstraction of the three types of sizer items, so they can be handled in the same way.
A Widget or Sizer instance also keeps a reference to the SizerItem that manages it.

```python
# retrieve the third item in the sizer
sizer_item = sizer.get_item(2)

# do something with the actual item that was added, but only if it's a widget
# (and not a size or sub-sizer)
if sizer_item.type == "widget":
    widget = sizer_item.object
    ...
```

Some widgets might have child widgets. To have these controlled by the layout system as well, the sizer they need to be added to has to be assigned to the parent widget, instead of being made a sub-sizer of another sizer:

```python
parent_widget = Widget(parent_obj)
children_sizer = Sizer("vertical")
parent_widget.sizer = children_sizer
```

Only SizerItem instances can be removed from a sizer, with the option to destroy it and whatever object it manages:

```python
sizer_item = widget.sizer_item
sizer.remove_item(sizer_item, destroy=True)
```


## Requesting space for a widget

The available space in a layout depends on the minimum sizes of its widgets. When there is more than strictly needed by a widget, a choice needs to be made regarding the use of this space.

### Proportions

**Along the grow direction** of the containing sizer, a proportion is used to decide how much of the available space will be taken up by a widget:

```python
sizer.add(widget, proportion=1.)
```

If no explicit proportion is requested, it is implicitly set to zero by default, meaning that the widget will not make use of the excess space at all; it will simply keep its minimum size.

A proportion is only meaningful in the presence of other widgets with a proportion. If only one widget has a non-zero proportion, it will take up **all** available space, no matter how small the given value actually is. When there are multiple widgets with non-zero proportions, the available space is divided between them, depending on the ratio of those proportions:

```python
sizer = Sizer("horizontal")
# request for widget1 to take up 1/3 of the available horizontal space
sizer.add(widget1, proportion=1.)
# request for widget2 to take up 2/3 of the available horizontal space
sizer.add(widget2, proportion=2.)
```

In the above example, `widget1` gets one third of the available space, while `widget2` gets two thirds.
The actual values don't matter that much; they could be 2.0 and 4.0 or 0.5 and 1.0 instead of 1.0 and 2.0 and the result would be the same.

### Expanding

**Along the non-growable direction** of the containing sizer, a widget can be set to expand. If set to `True`, it will take up all available space in that direction. If set to `False` (the default), its corresponding dimension will stay at its minimum value.

```python
sizer = Sizer("horizontal")
# request for the widget to take up all available vertical space
sizer.add(widget, expand=True)
```


## Aligning a widget

Instead of having a widget take up available space by resizing it, the widget can be left at its minimum size and then it can be aligned to a specific side of the containing sizer.

Aligning is easily done along the non-growable direction of the sizer; the available values for the different directions are:
* for a horizontal sizer: `"top"`, `"bottom"`, `"center_v"`;
* for a vertical sizer: `"left"`, `"right"`, `"center_h"`.

```python
sizer = Sizer("horizontal")
# request for the widget to align itself to the bottom of the sizer:
sizer.add(widget, alignment="bottom")
```

Note that if a widget is set to expand, its alignment is ignored.

Along the grow direction, aligning a widget is a bit more tricky. For widgets that are not closest to a particular side (or center) of the sizer, alignment doesn't even really make sense. But in cases where it does, it can be accomplished by adding empty space (size tuples) with a non-zero proportion. For example, a solitary widget in a horizontal sizer can be right- or even center-aligned as follows:

```python
sizer = Sizer("horizontal")
# make the widget align itself to the right of the sizer:
sizer.add((0, 0), proportion=1.)
sizer.add(widget)
# uncomment the following line to make the widget align
# itself to the center of the sizer:
#sizer.add((0, 0), proportion=1.)
```


## Adding borders

To keep a specific, minimum distance between items of a sizer, borders can be defined for them. These are the left, right, bottom and top offsets from the neighboring items at those sides.

```python
offset_left = 10
offset_right = 5
offset_bottom = 20
offset_top = 15
borders = (offset_left, offset_right, offset_bottom, offset_top)
sizer.add(widget, borders=borders)
```

Although borders are never scaled, they are considered to be an integral part of the item, which is important to keep in mind when setting proportions. Consider the following example:

```python
sizer = Sizer("horizontal")
sizer.add(widget1, proportion=1.)
sizer.add(widget2, proportion=1., borders=(20, 20, 0, 0))
sizer.add(widget3, proportion=1.)
```

The code above will produce a layout in which the middle widget looks smaller than the other two, due to the borders being taken into account when distributing the available width to them.
If this is a problem, it might be better to insert size tuples in between the items, even though these additional items will make computing the layout less efficient.
