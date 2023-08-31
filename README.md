# Programming Assignment 2

Class: CS 4204 (Computer Graphics), Fall 2023

Professor: Brendan David-John

## Overview

In this programming assignment, you are going to complete the second step towards building our renderer: the mesh module. As discussed in class, our renderer is going to be composed of several independent modules. The mesh module is responsible for definining mesh data as a collection of triangles represented via vertices and faces and for implementing relevant transformations in the rendering pipeline. Specifically, it will provide a class called `Mesh` that can load an STL file and define a simple cube consisting of 6 faces containing 2 triangles each. Please read the entire document before starting the assignment.


## Instructions

For this assignment, you will create a python file called `mesh.py`, and within that file there will be a class called `Mesh`. `Mesh` needs to be implemented as detailed below. Now that we know how to display a buffer of pixel values on the screen, we need to start implement the processing pipeline for 3D objects to eventually shade and display them. In this assignment we make use of numeric checks on known transforms to validate your solutions, as visual validation is not possible until we have methods to shade objects in our raster renderer.

Hint: this might be a good time to introduce a helper class for necessary mathematical structures such as 3D vectors.

### Output

The following should be the output when `assignment2.py` is run:

```bash
python assignment2.py
```

![default output](default_output.PNG)

The following should be the output when pytest with the verbose flag is run:

```bash
pytest -v assignment2.py
```

![test output](tests_output.PNG)

### Dependency Management
Each assignment will include a requirements.txt file that includes the python package requirements for the assignment. If you are using PyCharm it should automatically detect and install the dependencies when you create the virtual environment. Otherwise, [these instructions](https://www.jetbrains.com/help/pycharm/managing-dependencies.html#configure-requirements) will help you manually manage the requirements in PyCharm. If you are using something other than PyCharm, you can use the command line to manually install the packages from the requirements.txt file:

```bash
pip install -r requirements.txt
```

Assignment 2 introduces a requirement for numpy-stl==3.0.1 

## The Mesh Class

### Exposed Members

#### `verts`
List of 3D vertices <x,y,z> for the mesh.

#### `faces`
List of triangle faces for the mesh, with each face defined as a list of 3 vertex indicies <v_1,v_2,v_3> in clock-wise ordering.

#### `normals`
List of 3D face normals for the mesh.

#### `bounds`
Tuple containing the min and max coordinate value in direction ((min_x, max_x), (min_y, max_y), (min_z, max_z)).

### Exposed Methods

#### `__init__(self)`
The constructor takes no required arguments.

#### `from_stl(stl_path)`
This static method takes an stl file as input, initializes an empty Mesh object and populates the `verts`, `faces`, `normals`, and `bounds` member variables. The method returns the populated Mesh object.

## Extra Credit
(TODO, what to do here? Next assignment is transforms)

## Rubric
There are 10 points (XX with extra credit) for this assignment:
- *1 pts*: pytest test_from_stl passed without raising an exception
- *1 pts*: pytest test_list_sizes passed
- *4 pts*: Printed verts, faces, normals, and bounds values match expected output (see above)	
- *4 pts*: Printed verts, faces, normals, and bounds test for an stl file not provided as part of this repo
