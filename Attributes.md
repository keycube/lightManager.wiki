# Attributes

### RAIMBOW_COLOR
This integer is a number between 0 and 255 which is incremented or decremented with the [RAIMBOW_INCREASE](https://github.com/keycube/lightManager/blob/main/README.md#raimbow_increase) variable and updated in the [updateRaimbowColor](https://github.com/keycube/lightManager/blob/main/README.md#updateraimbowcolorself) function.  

| Type | Default |
|--|--|
| [int](https://docs.python.org/3/library/typing.html) | 0 |

### RAIMBOW_INCREASE
This integer is used in the [updateRaimbowColor](https://github.com/keycube/lightManager/blob/main/README.md#updateraimbowcolorself) function to update each [RAIMBOW_COLOR](https://github.com/keycube/lightManager/blob/main/README.md#raimbow_color) step (1 in one direction and -1 in the other).

| Type | Default |
|--|--|
| [int](https://docs.python.org/3/library/typing.html) | 1 |

### BRIGHTNESS
This float is a number between 0 and 0,1 which is incremented or decremented with the [BRIGHTNESS_INCREASE](https://github.com/keycube/lightManager/blob/main/README.md#raimbow_direction) variable and updated in the [updateBrightness](https://github.com/keycube/lightManager/blob/main/README.md#updatebrightnessself) function.  

| Type | Default |
|--|--|
| [float](https://docs.python.org/3/library/typing.html) | 0,1 |

### BRIGHTNESS_INCREASE
This integer is used in the [updateBrightness](https://github.com/keycube/lightManager/blob/main/README.md#updatebrightnessself) function to update [BRIGHTNESS](https://github.com/keycube/lightManager/blob/main/README.md#brightness) (-0,0005 in one direction and 0,0005 in the other).

| Type | Default |
|--|--|
| [float](https://docs.python.org/3/library/typing.html) | -0,0005 |

### COLOR_EFFECT_NUMBER
Generate with the list of effects loaded on the cube, this integer corresponds to the number of light effects loaded on the cube.

| Type | Default |
|--|--|
| [int](https://docs.python.org/3/library/typing.html) |  |

### COLOR_EFFECT_ACTUAL
Corresponds to the current ID of the lighting effect played on the cube and incremented when the button set to [COLOR_SWITCH](https://github.com/keycube/lightManager/blob/main/README.md#color_switch) is pressed.

| Type | Default |
|--|--|
| [int](https://docs.python.org/3/library/typing.html) | 0 |

### COLOR_SWITCH
This is the button which, when pressed, modifies the lighting effect played on the cube.

| Type | Default |
|--|--|
| [int](https://docs.python.org/3/library/typing.html) | TP[0][0] |

### SIZE
It corresponds to the size of the cube and is one of the parameters of the constructor.

| Type | Default |
|--|--|
| [int](https://docs.python.org/3/library/typing.html) |  |

### P
It corresponds to neopixel pixels and is one of the parameters of the constructor.

| Type | Default |
|--|--|
| [neopixel.NeoPixel](https://docs.circuitpython.org/projects/neopixel/en/latest/api.html#neopixel.NeoPixel) |  |

### K
It corresponds to the keyMatrix of keypad and is one of the parameters of the constructor.

| Type | Default |
|--|--|
| [keypad.KeyMatrix](https://docs.circuitpython.org/en/latest/shared-bindings/keypad/index.html#keypad.KeyMatrix) |  |

### TF
It corresponds to the top face matrix and is one of the parameters of the constructor.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### NF
It corresponds to the north face matrix and is one of the parameters of the constructor.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### SF
It corresponds to the south face matrix and is one of the parameters of the constructor.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### EF
It corresponds to the east face matrix and is one of the parameters of the constructor.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### WF
It corresponds to the east face matrix and is one of the parameters of the constructor.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### _CTV
It corresponds to the matrix of the cube's top view and is generated using the [createCubeWestView](https://github.com/keycube/lightManager/blob/main/README.md#createcubetopviewself) function.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### _CNV
It corresponds to the matrix of the cube's north view and is generated using the [createCubeNorthView](https://github.com/keycube/lightManager/blob/main/README.md#createcubenorthviewself) function.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### _CSV
It corresponds to the matrix of the cube's south view and is generated using the [createCubeSouthView](https://github.com/keycube/lightManager/blob/main/README.md#createcubesouthviewself) function.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### _CEV
It corresponds to the matrix of the cube's east view and is generated using the [createCubeEastView](https://github.com/keycube/lightManager/blob/main/README.md#createcubeeastviewself) function.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### _CWV
It corresponds to the matrix of the cube's west view and is generated using the [createCubeWestView](https://github.com/keycube/lightManager/blob/main/README.md#createcubewestviewself) function.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |

### _RP
It corresponds to the rainbow sequence matrix and is generated using the [createRaimbow](https://github.com/keycube/lightManager/blob/main/README.md#createraimbowself) function.

| Type | Default |
|--|--|
| [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |