# Table of Contents

* [lab\_2](#lab_2)
* [lab\_2.metrics](#lab_2.metrics)
  * [compute\_stats](#lab_2.metrics.compute_stats)
  * [rms](#lab_2.metrics.rms)
* [lab\_2.plot](#lab_2.plot)
  * [imshow](#lab_2.plot.imshow)
* [lab\_2.solver](#lab_2.solver)
  * [dlt](#lab_2.solver.dlt)
* [lab\_2.io](#lab_2.io)
  * [load\_data](#lab_2.io.load_data)
  * [load\_mesh](#lab_2.io.load_mesh)
  * [read\_xray](#lab_2.io.read_xray)
* [lab\_2.utils](#lab_2.utils)
  * [interpolate](#lab_2.utils.interpolate)
  * [sample\_n\_points](#lab_2.utils.sample_n_points)
* [lab\_2.geometry](#lab_2.geometry)
  * [build\_view\_geometry](#lab_2.geometry.build_view_geometry)
  * [to\_homogeneous](#lab_2.geometry.to_homogeneous)
  * [compute\_8points\_algorithm](#lab_2.geometry.compute_8points_algorithm)
  * [refine\_cam\_param](#lab_2.geometry.refine_cam_param)
  * [calculate\_3d\_point](#lab_2.geometry.calculate_3d_point)
  * [rectify](#lab_2.geometry.rectify)
  * [get\_dicom\_from\_calib](#lab_2.geometry.get_dicom_from_calib)
* [lab\_2.structures](#lab_2.structures)
  * [Pointcloud](#lab_2.structures.Pointcloud)
    * [\_\_init\_\_](#lab_2.structures.Pointcloud.__init__)
    * [vertices](#lab_2.structures.Pointcloud.vertices)
    * [skeleton](#lab_2.structures.Pointcloud.skeleton)
    * [skeleton\_labels](#lab_2.structures.Pointcloud.skeleton_labels)
    * [labels](#lab_2.structures.Pointcloud.labels)
    * [plot](#lab_2.structures.Pointcloud.plot)
  * [Mesh](#lab_2.structures.Mesh)
    * [\_\_init\_\_](#lab_2.structures.Mesh.__init__)
    * [faces](#lab_2.structures.Mesh.faces)
    * [isosurface](#lab_2.structures.Mesh.isosurface)
    * [plot\_compare](#lab_2.structures.Mesh.plot_compare)

<a id="lab_2"></a>

# lab\_2

This lib is built for the course GBM6700E at Polytechnique Montréal. It's meant to take over Matlab, which was used before, and provide easy access to Python tools for reading and processing the data. 

<a id="lab_2.metrics"></a>

# lab\_2.metrics

<a id="lab_2.metrics.compute_stats"></a>

#### compute\_stats

```python
def compute_stats(x: np.ndarray, y: np.ndarray) -> dict
```

Computes statistics on 1D series.

**Arguments**:

- `x` _np.ndarray_ - Data series 1.
- `y` _np.ndarray_ - Data series 2.
  

**Returns**:

- `dict` - Dictionary containing the measurements.

<a id="lab_2.metrics.rms"></a>

#### rms

```python
def rms(y_true: np.ndarray, y_pred: np.ndarray)
```

Calculates RMS.

**Arguments**:

- `y_true` _np.ndarray_ - Reference value.
- `y_pred` _np.ndarray_ - Calculated/predicted value.
  

**Returns**:

- `float` - The calculated RMS value.

<a id="lab_2.plot"></a>

# lab\_2.plot

<a id="lab_2.plot.imshow"></a>

#### imshow

```python
def imshow(points: np.ndarray,
           image_size: tuple[int],
           labels: np.ndarray = None,
           figure_title: str = None) -> None
```

Displays a scatter plot of points.

**Arguments**:

- `points` _np.ndarray_ - Array of points to plot.
- `image_size` _tuple[int]_ - Size of the image (width, height).
- `labels` _np.ndarray, optional_ - Labels for each point. Defaults to None.
- `figure_title` _str, optional_ - Title of the figure. Defaults to None.
  

**Returns**:

  None

<a id="lab_2.solver"></a>

# lab\_2.solver

<a id="lab_2.solver.dlt"></a>

#### dlt

```python
def dlt(a: np.ndarray)
```

Performs the DLT.

**Arguments**:

- `a` _np.ndarray_ - Linear equation system matrix so that AX = 0.
  

**Returns**:

- `np.ndarray` - X vector that solves AX = 0.

<a id="lab_2.io"></a>

# lab\_2.io

Process files, load .mat and save figures

<a id="lab_2.io.load_data"></a>

#### load\_data

```python
def load_data(mat_file: str) -> Dict
```

Reads a .mat file, and returns its content as nested dictionaries.

**Arguments**:

- `mat_file` _str_ - Path to the .mat file.
  

**Returns**:

- `dict` - Content of the .mat file.

<a id="lab_2.io.load_mesh"></a>

#### load\_mesh

```python
def load_mesh(filepath: str) -> Mesh
```

Loads a mesh from a file and returns it as a Mesh object.

**Arguments**:

- `filepath` _str_ - Path to the file containing the mesh data.
  

**Returns**:

- `Mesh` - A Mesh object containing vertices, faces, and skeleton data.

<a id="lab_2.io.read_xray"></a>

#### read\_xray

```python
def read_xray(filepath: str) -> np.ndarray
```

Reads an X-ray image from a file and returns it as a NumPy array.

**Arguments**:

- `filepath` _str_ - Path to the file containing the X-ray image.
  

**Returns**:

- `np.ndarray` - The X-ray image as a NumPy array.

<a id="lab_2.utils"></a>

# lab\_2.utils

<a id="lab_2.utils.interpolate"></a>

#### interpolate

```python
def interpolate(X: np.ndarray, n: int) -> np.ndarray
```

Uses cubic spline interpolation to increase the number of points.

**Arguments**:

- `X` _np.ndarray_ - Original points.
- `n` _int_ - Target number of points.
  

**Returns**:

- `np.ndarray` - New interpolated points.

<a id="lab_2.utils.sample_n_points"></a>

#### sample\_n\_points

```python
def sample_n_points(X: np.ndarray, n: int) -> np.ndarray
```

Samples evenly spaced points from an array.

**Arguments**:

- `X` _np.ndarray_ - Reference points, shape (N, D).
- `n` _int_ - Number of points to sample.
  

**Returns**:

- `np.ndarray` - Sampled array.

<a id="lab_2.geometry"></a>

# lab\_2.geometry

<a id="lab_2.geometry.build_view_geometry"></a>

#### build\_view\_geometry

```python
def build_view_geometry(sid: float, sod: float, dp: float, alpha: float,
                        beta: float,
                        im_size: tuple[float]) -> dict[str, np.ndarray]
```

Builds the view geometry parameters from DICOM parameters

**Arguments**:

- `sid(float)` - distance from source to detector (image plane) in mm
- `sod(float)` - distance from source to object (patient) in mm
- `dp(float)` - horizontal or vertical size of a pixel in mm
- `alpha(float)` - primary angle in degrees
- `beta(float)` - secondary angle in degrees
- `im_size(tuple[float])` - array of 2 integers giving image size in pixels
  

**Returns**:

- `geometry(dict)` - dict with two keys ('source', 'detector'). The 'source' key contains a dictionary with parameters used to build the view, such as u0, v0, f, K, R, T, P, world_position, sid, sod and angles.

<a id="lab_2.geometry.to_homogeneous"></a>

#### to\_homogeneous

```python
def to_homogeneous(points: np.ndarray) -> np.ndarray
```

Turns points to homogeneous coordinates

**Arguments**:

- `points(np.ndarray)` - Array of points, shape (N, D)
  

**Returns**:

- `points(np.ndarray)` - Homogeneous array of points, shape (N, D+1)

<a id="lab_2.geometry.compute_8points_algorithm"></a>

#### compute\_8points\_algorithm

```python
def compute_8points_algorithm(im_1_points: np.ndarray,
                              im_2_points: np.ndarray) -> np.ndarray
```

8-points algorithm, modification of https://github.com/Smelton01/8-point-algorithm

**Arguments**:

- `im_1_points(np.ndarray)` - Points from image 1
- `im_2_points(np.ndarray)` - Corresponding points from image 2
  

**Returns**:

- `F(np.ndarray)` - Fundamental matrix

<a id="lab_2.geometry.refine_cam_param"></a>

#### refine\_cam\_param

```python
def refine_cam_param(x, X, K, R, t, rerr=2**-52, iter=30)
```

Refines the camera parameters for 3D object-based calibration using the
Levenberg-Marquardt nonlinear least squares algorithm.

**Arguments**:

- `x(ndarray)` - nx2 array of image points (where n is the number of points).
- `X(ndarray)` - nx3 array of object points (where n is the number of points).
- `K(ndarray)` - Initial 3x3 camera intrinsic parameters matrix.
- `R(ndarray)` - Initial 3x3 rotation matrix.
- `t(ndarray)` - Initial 3x1 or 1x3 translation vector.
  rerr(float, optional, optional): Relative error between the last and preceding iteration. Default is 2**-52.
  iter(int, optional, optional): The number of maximum iterations. Default is 30.
  

**Returns**:

- `K(ndarray)` - Refined 3x3 camera intrinsic parameters matrix.
- `R(ndarray)` - Refined 3x3 rotation matrix.
- `t(ndarray)` - Refined 3x1 translation vector.

<a id="lab_2.geometry.calculate_3d_point"></a>

#### calculate\_3d\_point

```python
def calculate_3d_point(u0: float, v0: float, u1: float, v1: float,
                       L0: np.ndarray, L1: np.ndarray) -> np.ndarray
```

Calculates a 3D point from 2 2D coordinates pairs and L0 & L1 DLT calibration coefficients

Parameters
----------
u0 : float
    point 1 x-coordinate
v0 : float
    point 1 y-coordinate
u1 : float
    point 2 x-coordinate
v1 : float
    point 2 y-coordinate
L0 : np.ndarray
    DLT coefficients for view 1
L1 : np.ndarray
    DLT coefficients for view 2

<a id="lab_2.geometry.rectify"></a>

#### rectify

```python
def rectify(
        po1: np.ndarray, po2: np.ndarray
) -> tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]
```

Rectify two projection matrices.

**Arguments**:

- `po1` _np.ndarray_ - First projection matrix.
- `po2` _np.ndarray_ - Second projection matrix.
  

**Returns**:

  tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]:
  - Transformation matrix for the first projection matrix.
  - Transformation matrix for the second projection matrix.
  - New projection matrix for the first camera.
  - New projection matrix for the second camera.

<a id="lab_2.geometry.get_dicom_from_calib"></a>

#### get\_dicom\_from\_calib

```python
def get_dicom_from_calib(k, r, t, dp)
```

Retrieve the DICOM parameters describing the view from the calibration parameters.

**Arguments**:

- `K` _array_like_ - Matrix of intrinsic parameters (3x3).
- `R` _array_like_ - Rotation matrix (extrinsic) (3x3).
- `T` _array_like_ - Translation vector (extrinsic) (3x1 or 1x3).
- `DP` _float_ - Horizontal or vertical size of a pixel in mm.
  

**Returns**:

- `float` - Distance from source to detector (image plane) in mm.
- `float` - Distance from source to object (patient) in mm.
- `float` - Primary angle in degrees.
- `float` - Secondary angle in degrees.
  

**Notes**:

  - The parameter DP is assumed to be fixed and provided as input.
  - Coordinate systems are assumed to be the same as in BuildViewGeom().
  - The skew is assumed to be null (K[0, 1] == 0).

<a id="lab_2.structures"></a>

# lab\_2.structures

<a id="lab_2.structures.Pointcloud"></a>

## Pointcloud Objects

```python
class Pointcloud()
```

<a id="lab_2.structures.Pointcloud.__init__"></a>

#### \_\_init\_\_

```python
def __init__(vertices: np.ndarray) -> None
```

Initializes the Pointcloud with given vertices.

**Arguments**:

- `vertices` _np.ndarray_ - A numpy array of vertices.

<a id="lab_2.structures.Pointcloud.vertices"></a>

#### vertices

```python
@property
def vertices() -> np.ndarray
```

Returns the vertices of the point cloud.

**Returns**:

- `np.ndarray` - The vertices of the point cloud.

<a id="lab_2.structures.Pointcloud.skeleton"></a>

#### skeleton

```python
@property
def skeleton() -> np.ndarray
```

Returns the skeleton of the point cloud if it exists.

**Returns**:

- `np.ndarray` - The skeleton of the point cloud.
- `None` - If the skeleton does not exist.

<a id="lab_2.structures.Pointcloud.skeleton_labels"></a>

#### skeleton\_labels

```python
@property
def skeleton_labels() -> np.ndarray
```

Returns the skeleton labels of the point cloud if they exist.

**Returns**:

- `np.ndarray` - The skeleton labels of the point cloud.
- `None` - If the skeleton labels do not exist.

<a id="lab_2.structures.Pointcloud.labels"></a>

#### labels

```python
@property
def labels() -> np.ndarray
```

Returns the labels of the vertices if they exist.

**Returns**:

- `np.ndarray` - The labels of the vertices.
- `None` - If the labels do not exist.

<a id="lab_2.structures.Pointcloud.plot"></a>

#### plot

```python
def plot(**kwargs) -> None
```

Plots the mesh, with color labels if available. Takes any argument you'd pass to go.Figure.

**Arguments**:

- `**kwargs` - Arbitrary keyword arguments passed to go.Figure.update_layout.

<a id="lab_2.structures.Mesh"></a>

## Mesh Objects

```python
class Mesh(Pointcloud)
```

<a id="lab_2.structures.Mesh.__init__"></a>

#### \_\_init\_\_

```python
def __init__(vertices: np.ndarray,
             faces: np.ndarray,
             skeleton: np.ndarray = None) -> None
```

Mesh object.

**Arguments**:

- `vertices` _np.ndarray_ - Array of shape (N, 3) representing the vertices.
- `faces` _np.ndarray_ - Array of shape (M, 3) representing the faces.
- `skeleton` _np.ndarray, optional_ - Array of shape (P, 3) representing the skeleton. Defaults to None.

<a id="lab_2.structures.Mesh.faces"></a>

#### faces

```python
@property
def faces() -> np.ndarray
```

Returns the faces of the mesh.

**Returns**:

- `np.ndarray` - The faces of the mesh.

<a id="lab_2.structures.Mesh.isosurface"></a>

#### isosurface

```python
@property
def isosurface() -> dict
```

Returns the isosurface of the mesh.

**Returns**:

- `dict` - A dictionary containing the vertices and triangles of the mesh.

<a id="lab_2.structures.Mesh.plot_compare"></a>

#### plot\_compare

```python
def plot_compare(x: Pointcloud) -> None
```

Plots a comparison between the skeleton of the mesh and the vertices of another point cloud.

**Arguments**:

- `x` _Pointcloud_ - The point cloud to compare against the mesh's skeleton.
  

**Raises**:

- `ValueError` - If the number of points in the skeleton and the reference point cloud do not match.

