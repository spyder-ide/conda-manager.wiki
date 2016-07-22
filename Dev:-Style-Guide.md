# Based on
* [In depth coding guidelines](http://bitesofcode.blogspot.com.co/2011/10/in-depth-coding-guidelines.html)
* [pyqt coding style guidelines](http://bitesofcode.blogspot.com.co/2011/10/pyqt-coding-style-guidelines.html)

# Imports 

```python
from qtpy import PYQT5
from qtpy.QtCore import QEvent, QPoint, QSize, Qt, QUrl, Signal
from qtpy.QtGui import QBrush, QColor, QDesktopServices, QIcon, QPen
from qtpy.QtWidgets import (QAbstractItemView, QItemDelegate, QMenu,
                            QTableView, QWidget)
```

# Methods
When developing PyQt applications - as mentioned before - its good to follow the naming style that Qt uses for your classes.

1. There should not be any public member properties - all properties should be accessed via getter and setter methods, and should start with an underscore to denote that they are protected.
2. Getters are camelHumped, without a 'get' in front.  `self.firstName()` vs. `self.get_first_name()` or `self.getFirstName()`
3. Getters for boolean properties should start with 'is' or 'has' if it makes sense with the rest of the method name: `self.isActive()` or `self.hasPermissions()`.  This makes it more understandable that you are getting a boolean back.  Seeing `self.permissions()` would make you think you'd get a list of permissions back instead of a boolean.
4. Setters are camelHumped for the same name as the getter method, and start with 'set': `self.setFirstName(str)` vs. `self.set_first_name(str)`
5. Setters for booleans should strip the beginning 'is' or 'has' if it makes sense with the rest of the method name: `self.setActive(bool)` vs. `self.setIsActive(bool)`.  However, if it is more confusing without it, then it should keep the prefix: `self.setHasPermissions(bool)` vs. `self.setPermissions(bool)`.
6. Methods that have to search for a value vs. directly accessing it should begin with 'find': `self.findChild(str)` if a method looks through a list and returns a result for example, vs. `self.child(str)` if the method can directly access the member by its name as a key.  This will signal to the developer that one method may be slower than another.
7. Deletion methods should begin with 'remove', popping methods (that would take an object off of a stack or list and return it but not remove the memory) should begin with 'take': `self.removeChild(str)` vs. `self.takeChild(str)`.  Removal methods should return either a boolean (success/fail) or an integer (number of items removed) based on what makes logical sense.  Take methods should return either a node, `None`, or a list of nodes depending on its plurality.
8. When possible, try to organize your code alphabetically.  This makes it easy to find your methods.  If you get into the proper naming convention habit - this will end up auto-grouping your methods together for the most part.
9. **Never** mix return types.  Even though Python is a non-typed language, you shouldn't mix a return type.  If your method returns an object - don't return `False` if it can't find one - return `None`.  If you need to return a boolean to flag if something succeeded or failed, then always return that value - return a tuple with the result of the method, and whether or not it succeeded.  This makes it much easier on those using your code to only have to worry about one output type.


# Instance variables
Variables inside a subclassed widget should be private and define the general scheme:

```python
self._[typesubtype]_[description]  # Subtype if it applies
```

## Button widgets

All of the different button classes that you see in designer under the Buttons group in the widget box inherit from the same base class: QAbstractButton.  As such - there is a lot of commonly shared properties between them. 

```python
self._button_description           # QPushButton
self._buttontool_description       # QToolButton
self._buttonradio_description      # QRadioButton
self._check_description            # QCheckBox
self._buttonbox_description        # QDialogButtonsBox
```
## Input widgets

The input widgets provide the application with some input from the user.

```python
self._combo_description            # QComboBox
self._edit_description             # QLineEdit
self._text_description             # QTextEdit
self._spin_description             # QSpinBox
self._spindouble_description       # QDoubleSpinBox
self._time_description             # QTimeEdit
self._date_description             # QDateEdit
self._datetime_description         # QDateTimeEdit
self._slider_description           # QSlider

```

## Container widgets

The container widget types are the widgets that can contain layouts (as we explored in previous tutorials).  The nature of exactly how these contained widgets interact both with themselves and with the container widget itself depends on the nature of the container.

```python
self._widget_description           # QWidget
self._frame_description            # QFrame
self._group_description            # QGroupBox
self._area_description             # QScrollArea
self._stack_description            # QStackedWidget
self._toolbox_description          # QToolBox
self._tab_description              # QTabWidget
self._mdi_description              # QMdiArea
```

## Views, Widgets and models

```python
self._list_description             # QListWidget
self._tree_description             # QTreeWidget
self._table_description            # QTableWidget
self._listview_description         # QTableWidget
self._treeview_description         # QTreeView
self._tableview_description        # QTableView
```

## Miscelaneous Widgets
```python
self._progress_description         # QProgressBar
self._scroll_description           # QScrollBar
self._view_description             # QGraphicsView
self._browser_description          # QTextBrowser
self._web_description              # QWebView
```

## Layouts

```python
self._layoutv_description            # QVBoxLayout
self._layouth_description            # QHBoxLayout
self._layoutg_description            # QGridLayout
self._layoutf_description            # QFormLayout
```
