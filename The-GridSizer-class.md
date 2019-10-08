A grid sizer combines both horizontal and vertical sizers, which leads to items being arranged into rows and columns. Its added complexity warrants some additional explanation.


## Adding and removing items

There are two ways to add items to a grid sizer: horizontally or vertically. This depends on the creation of the grid sizer; the GridSizer constructor takes two arguments to determine this direction: `rows` and `columns`. One (and **only** one) of these **must** be zero; if `rows` is zero, items will be added horizontally and new rows will be created automatically whenever an item would be added to the current row beyond the limit imposed by the value set for `columns`. Similarly, if `columns` is zero, items will be added vertically and new columns will be created automatically whenever an item would be added to the current column beyond the limit imposed by the value set for `rows`.

```python
# items will be added horizontally, with a maximum of 3 items per row
sizer1 = GridSizer(rows=0, columns=3)

# items will be added vertically, with a maximum of 4 items per column
sizer2 = GridSizer(rows=4, columns=0)
```

Unlike with regular sizers, items cannot be inserted, only appended. Also note that removing an item might cause any items added after it to move into a different row or column, with potentially undesirable results.


## Internal borders

It is possible to define horizontal and vertical space between rows and columns of a grid sizer. This is similar to the borders around an item, but they are not used at the edges of the grid sizer. Another difference is that they do not cause unexpected size differences when resizing rows or columns proportionately.
These "gaps" are controlled with the `gap_h` (space between columns) and `gap_v` (space between rows) arguments of the GridSizer constructor:

```python
# create a grid sizer with different space (gaps) between rows and columns
sizer = GridSizer(rows=0, columns=3, gap_h=20, gap_v=10)
```


## Requesting space for a widget

As with regular sizers, grid sizer items can be resized proportionately or expanded to fill the available space. However, since they are laid out in a grid, they can do so in two directions at once.

### Proportions

To resize a grid sizer item horizontally, resp. vertically using proportions, add it using the keyword arguments `proportion_h`, resp. `proportion_v`.

```python
# request for widget1 to use a horizontal proportion
sizer.add(widget1, proportion_h=1.)
# request for widget2 to use both a horizontal and a vertical proportion
sizer.add(widget2, proportion_h=1., proportion_v=2.)
```

It is important to note that the largest of all horizontal proportions set for the widgets of one and the same column will be applied to all of those widgets (for which a non-zero proportion is requested). Similarly, the largest of all vertical proportions set for the widgets of one and the same row will be applied to all of those proportionately-sized widgets.

Sometimes it may be desirable to have a column resize proportionately, but not any of its items (e.g. because they are all intended to be right-aligned within that column). It is not possible to apply a proportion to a row or column directly, but a workaround is to add a `(0, 0)` size with that proportion (the size will not be visible, as it will only be resized horizontally):

```python
# create a grid sizer with 2 columns
sizer = GridSizer(columns=2)
# initialize the proportion of the first column to 1.
sizer.add((0, 0), proportion_h=1.)
# initialize the proportion of the second column to 2.
sizer.add((0, 0), proportion_h=2.)
# widget1 (added to the first column) will use a horizontal proportion of 1.,
# *NOT* .5!
sizer.add(widget1, proportion_h=.5)
# widget2 (added to the second column) will not use a horizontal proportion
# at all, but will instead be right-aligned
sizer.add(widget2, alignment_h="right")
```

### Expanding

To expand a grid sizer item horizontally, resp. vertically, add it using the keyword arguments `expand_h`, resp. `expand_v`.

```python
# request for widget1 to expand horizontally
sizer.add(widget1, expand_h=True)
# request for widget2 to expand both horizontally and vertically
sizer.add(widget2, expand_h=True, expand_v=True)
```


## Aligning a widget

To align a grid sizer item horizontally, resp. vertically, add it using the keyword arguments `alignment_h`, resp. `alignment_v`.
The available values are:
* for `alignment_h`: "left", "right", "center_h";
* for `alignment_v`: "top", "bottom", "center_v".

```python
# request for widget1 to align itself to the right of its column
sizer.add(widget1, alignment_h="right")
# request for widget2 to align itself to the bottom of its row, and to
# center it horizontally within its column
sizer.add(widget2, alignment_h="center_h", alignment_v="bottom")
```

Note that if a widget is set to expand in a particular direction, its alignment along that same direction is ignored.