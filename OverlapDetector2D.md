**Inherits:** _[Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) > [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) > [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 Finds an object at a point.
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [PoolStringArray](https://docs.godotengine.org/en/stable/classes/class_poolstringarray.html) | [detection_groups](overlapdetector2d#detection_groups) | `[]` |  
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [continuous_detection](overlapdetector2d#continuous_detection) | `False` |  
| [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) | [current_overlap](overlapdetector2d#current_overlap) | `Null` |  
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [last_position](overlapdetector2d#last_position) | `Null` |  
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [exceptions](overlapdetector2d#exceptions) | `Null` |  
  
## Methods 
  
| return type | method signature |  
| ----------- | ---------------- |  
| [null](https://docs.godotengine.org/en/stable/classes/class_null.html) | **[add_exception](overlapdetector2d#add_exception)**([Object](https://docs.godotengine.org/en/stable/classes/class_object.html) exception) |  
| [null](https://docs.godotengine.org/en/stable/classes/class_null.html) | **[force_overlap_update](overlapdetector2d#force_overlap_update)**() |  
| [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) | **[get_overlap](overlapdetector2d#get_overlap)**() |  
  
## Signals  
  
- **overlap_changed**(from, to) 
  
 Called when current overlapping object is different from previous.
  
---------
  
## Properties Descriptions  
  
### detection_groups 
- _[PoolStringArray](https://docs.godotengine.org/en/stable/classes/class_poolstringarray.html)_ **detection_groups**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`[]`</th> </tr>  
</tbody></table> Which groups the detector can interact with
  
---------
### continuous_detection 
- _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_ **continuous_detection**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`False`</th> </tr>  
</tbody></table> If true, calculates overlap every frame. If false, calculates only when moving.
  
---------
### current_overlap 
- _[Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_ **current_overlap**  
  
 The most recent overlapping object
  
---------
### last_position 
- _[Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)_ **last_position**  
  
 Position of point last frame
  
---------
### exceptions 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **exceptions**  
  
 Objects that will be ignored
  
---------
## Method Descriptions  
  
### add_exception 
- _void_ **add_exception**([Object](https://docs.godotengine.org/en/stable/classes/class_object.html) exception) 
  
 Adds an exception that will no longer be detected.
  
---------
### force_overlap_update 
- _void_ **force_overlap_update**() 
  
 Recalculates overlap.
  
---------
### get_overlap 
- _[Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_ **get_overlap**() 
  
 Gets the most recent overlapping object.
  
---------
