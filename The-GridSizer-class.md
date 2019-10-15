A grid sizer combines both horizontal and vertical sizers, which leads to items being arranged into rows and columns. Its added complexity warrants some additional explanation.


## Adding and removing items

There are two ways to add items to a grid sizer: horizontally or vertically. This depends on the creation of the grid sizer; the GridSizer constructor takes two arguments to determine this direction: `rows` and `columns`. One (and **only** one) of these **must** be zero; if `rows` is zero, items will be added horizontally and new rows will be created automatically whenever an item would be added to the current row beyond the limit imposed by the value set for `columns`. Similarly, if `columns` is zero, items will be added vertically and new columns will be created automatically whenever an item would be added to the current column beyond the limit imposed by the value set for `rows`.

```python
# items will be added horizontally, with a maximum of 3 items per row
sizer1 = GridSizer(rows=0, columns=3)

# items will be added vertically, with a maximum of 4 items per column
sizer2 = GridSizer(rows=4, columns=0)
```

Unlike regular sizers, a grid sizer needs to be rebuilt after an item is inserted (not after an item is appended).
A rebuild is also needed after the removal of an item. (Also note that removing an item might cause any items added after it to move into a different row or column, with potentially undesirable results.)

The methods to add/insert and remove items take a `rebuild` argument which is `True` by default. However, if a piece of code contains multiple calls to such methods, it is more efficient to pass in `False` for this argument and call `GridSizer.rebuild` explicitly afterwards, as rebuilding can be slow if the grid sizer contains many items.

IMPORTANT: the SizerItem instance referenced by a widget or sub-sizer in a GridSizer is **replaced** with a new one each time the grid sizer is rebuilt. Therefore, it is not advisable to keep a pointer to it with the intent to pass it into a call to `GridSizer.remove_item` as this will result in a crash if the grid sizer has been rebuilt in the meantime.

```python
# an item is appended; the rebuild argument is ignored
sizer.add(widget1)
# an item is inserted; rebuilding is required, but it should not be done in
# successive calls, as this would unnecessarily slow things down; it will be
# requested explicitly after those calls
sizer.add(widget2, index=2, rebuild=False)
sizer.add(widget3, index=4, rebuild=False)
sizer.remove_item(undesired_widget.sizer_item, rebuild=False)
# now request a rebuild of the grid sizer
sizer.rebuild()
```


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

Sometimes it may be desirable to have a row or column resize proportionately, but not any of its items (e.g. because they are all intended to be right-aligned within a column). To that end, an explicit proportion can be applied to a row or column:

```python
# create a grid sizer with 2 columns
sizer = GridSizer(columns=2)
# set an explicit horizontal proportion for the first column
# (note that set_*_proportion methods also take a rebuild argument, but in
# this example the grid sizer is still empty, so it can be left to its
# default value of True to rebuild the grid sizer twice in succession
# without any noticeable slowdown)
sizer.set_column_proportion(index=0, proportion=.5)
# set an explicit horizontal proportion for the second column
sizer.set_column_proportion(index=1, proportion=1.)
# widget1 (added to the first column) will use a horizontal proportion of 0.5,
# *NOT* 2.0!
sizer.add(widget1, proportion_h=2.)
# widget2 (added to the second column) will not use a horizontal proportion
# at all, but will instead be right-aligned
sizer.add(widget2, alignment_h="right")
```

When an explicit proportion is set for a row or column, it overrides the corresponding proportions that have been requested for the items themselves.

It is also possible to clear an explicitly set proportion, in which case the largest of the corresponding proportions requested for the items themselves is used instead:

```python
# clear the explicit horizontal proportion that was set for the third column
sizer.clear_column_proportion(index=2, rebuild=False)
# clear the explicit vertical proportions that were set for any rows
sizer.clear_row_proportions(rebuild=False)
sizer.rebuild()
```

```python
# clear the explicit proportions that were set for any rows or columns
sizer.clear_proportions()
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