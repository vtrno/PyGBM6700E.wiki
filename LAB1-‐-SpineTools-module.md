<a id="spinetools"></a>

# spinetools

SpineTools was built for the course GBM6700E at Polytechnique Montréal. It's meant to take over Matlab, which was used before, and provide easy access to Python tools for reading and processing the data. 

Modules :  
    - io : Handle inputs and outputs  
    - data : Process data structures  
    - render : Pretty 3D plots  
    - solver : Wrapper for the DLT (mainly)  
    - structures : Data structures for easy viz and management

<a id="spinetools.solver"></a>

# spinetools.solver

<a id="spinetools.solver.dlt"></a>

#### dlt

```python
def dlt(a: np.ndarray)
```

Performs the DLT

Parameters
----------
a : np.ndarray
    Linear equation system matrix so that AX = 0

Returns
-------
np.ndarray
    X vector that solves AX = 0

<a id="spinetools.render"></a>

# spinetools.render

<a id="spinetools.render.Plot3D"></a>

## Plot3D Objects

```python
class Plot3D()
```

<a id="spinetools.render.Plot3D.scatter_vertebrae"></a>

#### scatter\_vertebrae

```python
def scatter_vertebrae(x: list,
                      y: list,
                      z: list,
                      vertebra_name: str,
                      color: str = COLORS[0],
                      size: int = 1)
```

Adds a scatter for a vertebra

Parameters
----------
x : list
    X coordinates for the vertebrae  
y : list
    Y coordinates for the vertebrae  
z : list
    Z coordinates for the vertebrae  
vertebra_name : str
    Vertebra name  
color : str, optional
    Color, by default COLORS[0]

<a id="spinetools.render.Plot3D.show"></a>

#### show

```python
def show()
```

Displays the figure

<a id="spinetools.render.Plot3D.save"></a>

#### save

```python
def save(filename: str = None)
```

Saves the figure

Parameters
----------
filename : str, optional
    Filename for the output, by default None

<a id="spinetools.render.plot_selected_beads"></a>

#### plot\_selected\_beads

```python
def plot_selected_beads(beads_data: dict, selected_beads: list) -> None
```

Plots a 3D view of selected beads (in green over the two calibration plates A & B). This viz does NOT include plates C and D.

Parameters
----------
beads_data : dict
    Original beads data.  
selected_beads : list
    List of selected beads names

<a id="spinetools.io"></a>

# spinetools.io

Process files, load .mat and save figures

<a id="spinetools.io.load_data"></a>

#### load\_data

```python
def load_data(mat_file: str) -> Dict
```

Reads a .mat file, and returns its content as nested dictionnaries

Parameters
----------
mat_file : str
    Path to mat file  

Returns
-------
Dict
    Content

<a id="spinetools.io.process_files"></a>

#### process\_files

```python
def process_files(directory: str) -> pd.DataFrame
```

Process mat files in a directory to create a dataframe aggregating data from different views

Parameters
----------
directory : str
    Directory containing .mat files  

Returns
-------
pd.DataFrame
    Dict with 2 keys : 2d and 3d, each associated to a dataframe with columns 'view', 'bead', 'x', 'y' ('z' for the 3D view)

<a id="spinetools.structures"></a>

# spinetools.structures

<a id="spinetools.structures.Spine"></a>

## Spine Objects

```python
class Spine()
```

Spine structure

<a id="spinetools.structures.Spine.views"></a>

#### views

```python
@property
def views() -> list
```

Accesses the views

Returns
-------
list
    List of views names

<a id="spinetools.structures.Spine.vertebrae"></a>

#### vertebrae

```python
@property
def vertebrae() -> list
```

Returns a list of all vertebrae

Returns
-------
list
    vertebrae that make the spine

<a id="spinetools.structures.Spine.get"></a>

#### get

```python
def get(vertebra: str) -> Dict
```

Returns the vertebra

Parameters
----------
vertebra : str
    Vertebra name

Returns
-------
Dict
    Points in both views making a specific vertebra

<a id="spinetools.structures.Vertebra"></a>

## Vertebra Objects

```python
class Vertebra()
```

Wrapper for making manipulation of views for the same Vertebra easy

<a id="spinetools.structures.Vertebra.data"></a>

#### data

```python
@property
def data() -> pd.DataFrame
```

Returns the dataframe containing the points information about the vertebra

Returns
-------
pd.DataFrame
    Dataframe with attributes 'landmark_name', x and y for each view

<a id="spinetools.structures.Vertebra.add_view"></a>

#### add\_view

```python
def add_view(view_name: str, names: list, points: np.ndarray = None) -> None
```

Adds points from a view to the vertebra data

Parameters
----------
view_name : str
    Name of the view to add  
names : list
    Names of the landmarks names  
points : np.ndarray, optional
    Coordinates of the points, by default None

<a id="spinetools.data"></a>

# spinetools.data

<a id="spinetools.data.select_view"></a>

#### select\_view

```python
def select_view(dataframe: pd.DataFrame, view: str) -> pd.DataFrame
```

Selects a view in a dataframe

Parameters
----------
dataframe : pd.DataFrame
    Source dataframe  
view : str
    View name  

Returns
-------
pd.DataFrame
    Dataframe only containing the selected view

Raises
------
ValueError
    View must be valid

<a id="spinetools.data.join_dataframes"></a>

#### join\_dataframes

```python
def join_dataframes(dataframe_0: pd.DataFrame, dataframe_1: pd.DataFrame,
                    key: str) -> pd.DataFrame
```

Performs inner join operation on dataframes

Parameters
----------
dataframe_0 : pd.DataFrame
    First dataframe  
dataframe_1 : pd.DataFrame
    Second dataframe  
key : str
    Key on which to perform the join  

Returns
-------
pd.DataFrame
    Final dataframe

