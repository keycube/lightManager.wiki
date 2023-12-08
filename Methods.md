# Methods

### matFlat(self, matrix)
Convert a matrix into a list.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| matrix | [list[list[Any]]](https://docs.python.org/3/library/typing.html) |  |  | A matrix of integer |

returns : [list[Any]](https://docs.python.org/3/library/typing.html)
![cube pattern centered on the top face](https://github.com/keycube/lightManager/blob/main/assets/Cube_Size_Mat_Flat.png?raw=true)

### matDist(self, matrix)
Get the distance from the center of an even or odd matrix.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| matrix | [list[list[int]]](https://docs.python.org/3/library/typing.html) |  |  | A matrix of integer |

returns : [list[list[int]]](https://docs.python.org/3/library/typing.html)
![cube pattern centered on the top face](https://github.com/keycube/lightManager/blob/main/assets/Cube_Size_Mat_Dist.png?raw=true)

### matRot(self, matrix, n)
Convert a matrix into a list.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| matrix | [list[list[Any]]](https://docs.python.org/3/library/typing.html) |  |  | A matrix of integer |
| n | [int](https://docs.python.org/3/library/typing.html) |  |  | an integer corresponding to the number of rotations by 90 |

returns : [list[list[Any]]](https://docs.python.org/3/library/typing.html)
![cube pattern centered on the top face](https://github.com/keycube/lightManager/blob/main/assets/Cube_Size_Mat_Rot.png?raw=true)

### createCubeTopView(self)
Create a cube centered on the top face using the [face attributes](https://github.com/keycube/lightManager/blob/main/README.md#tf) imported when the object was created.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| No Parameter |  |  |  |  |

returns : [list[list[int]]](https://docs.python.org/3/library/typing.html)
![cube pattern centered on the top face](https://github.com/keycube/lightManager/blob/main/assets/Cube_Top.png?raw=true)

### createCubeNorthView(self)
Create a cube centered on the north face using the [matRot](https://github.com/keycube/lightManager/blob/main/README.md#matrotself-matrix-n) function and the [face attributes](https://github.com/keycube/lightManager/blob/main/README.md#tf) imported when the object was created.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| No Parameter |  |  |  |  |

returns : [list[list[int]]](https://docs.python.org/3/library/typing.html)
![cube pattern centered on the top face](https://github.com/keycube/lightManager/blob/main/assets/Cube_North.png?raw=true)

### createCubeSouthView(self)
Create a cube centered on the south face using the [matRot](https://github.com/keycube/lightManager/blob/main/README.md#matrotself-matrix-n) function and the [face attributes](https://github.com/keycube/lightManager/blob/main/README.md#tf) imported when the object was created.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| No Parameter |  |  |  |  |

returns : [list[list[int]]](https://docs.python.org/3/library/typing.html)
![cube pattern centered on the top face](https://github.com/keycube/lightManager/blob/main/assets/Cube_South.png?raw=true)

### createCubeEastView(self)
Create a cube centered on the east face using the [matRot](https://github.com/keycube/lightManager/blob/main/README.md#matrotself-matrix-n) function and the [face attributes](https://github.com/keycube/lightManager/blob/main/README.md#tf) imported when the object was created.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| No Parameter |  |  |  |  |

returns : [list[list[int]]](https://docs.python.org/3/library/typing.html)
![cube pattern centered on the top face](https://github.com/keycube/lightManager/blob/main/assets/Cube_East.png?raw=true)

### createCubeWestView(self)
Create a cube centered on the west face using the [matRot](https://github.com/keycube/lightManager/blob/main/README.md#matrotself-matrix-n) function and the [face attributes](https://github.com/keycube/lightManager/blob/main/README.md#tf) imported when the object was created.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| No Parameter |  |  |  |  |

returns : [list[list[int]]](https://docs.python.org/3/library/typing.html)
![cube pattern centered on the top face](https://github.com/keycube/lightManager/blob/main/assets/Cube_West.png?raw=true)

### createRaimbow(self)
Create a rainbow sequence on the north face using the [matDist](https://github.com/keycube/lightManager/blob/main/README.md#matdistself-matrix) function and the [face attributes](https://github.com/keycube/lightManager/blob/main/README.md#tf) imported when the object was created.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| No Parameter |  |  |  |  |

returns : [list[list[int]]](https://docs.python.org/3/library/typing.html)

### updateRaimbowColor(self)
Update variable [RAIMBOW_COLOR](https://github.com/keycube/lightManager/blob/main/README.md#raimbow_color) using [RAIMBOW_INCREASE](https://github.com/keycube/lightManager/blob/main/README.md#raimbow_increase) variable every tick.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| No Parameter |  |  |  |  |

returns : [None](https://docs.python.org/3/library/typing.html)

### updateBrightness(self)
Update variable [BRIGHTNESS](https://github.com/keycube/lightManager/blob/main/README.md#brightness) using [BRIGHTNESS_INCREASE](https://github.com/keycube/lightManager/blob/main/README.md#brightness_increase) variable every tick.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| No Parameter |  |  |  |  |

returns : [None](https://docs.python.org/3/library/typing.html)

### detectFace(self, key)
Returns the view centered on the face matrix and the (x, y) coordinates of a key.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| key | [int](https://docs.python.org/3/library/typing.html) |  |  | the integer corresponding to a key value |

returns : [list[list[list[int]], tuple(int)]](https://docs.python.org/3/library/typing.html)

### rippleEffect(self, tab, actual, previous, counter)
Recursive function to create the ripple effect.

| Parameter | Type | Optional | Default | Description |
|--|--|--|--|--|
| tab | [int](https://docs.python.org/3/library/typing.html) |  |  | the view centered on a face matrix |
| actual | [list[tuple(int)]](https://docs.python.org/3/library/typing.html) |  |  | list of coordinates pixel to update |
| previous | [list[list[tuple(int)]]](https://docs.python.org/3/library/typing.html) | Yes | [] | sequence of all list of all steps of update |
| counter | [int](https://docs.python.org/3/library/typing.html) | Yes | 0 | steps of the effect |

returns : [list[list[list[int]], tuple(int)]](https://docs.python.org/3/library/typing.html)