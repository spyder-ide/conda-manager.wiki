Variables inside a subclassed widget should be private and define the general scheme:

# Button widgets

All of the different button classes that you see in designer under the Buttons group in the widget box inherit from the same base class: QAbstractButton.  As such - there is a lot of commonly shared properties between them. 

```python
self._[typesubtype]_[description]  # Subtype if it applies

self._button_description           # QPushButton
self._buttontool_description       # QToolButton
self._buttonradio_description      # QRadioButton
self._check_description            # QCheckBox
self._buttonbox_description        # QDialogButtonsBox
```
# Input widgets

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

# Container widgets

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


