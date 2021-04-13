**Inherits:** _[Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html) > [CollisionObject2D](https://docs.godotengine.org/en/stable/classes/class_collisionobject2d.html) > [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) > [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) > [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 Allows the user to move the parent object by dragging it with the mouse.
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [grab_centered](dragarea2d#grab_centered) | `True` |  
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [restrict_x](dragarea2d#restrict_x) | `False` |  
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [restrict_y](dragarea2d#restrict_y) | `False` |  
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [dragging](dragarea2d#dragging) | `False` |  
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [drag_offset](dragarea2d#drag_offset) | `Null` |  
  
## Methods 
  
| return type | method signature |  
| ----------- | ---------------- |  
| [null](https://docs.godotengine.org/en/stable/classes/class_null.html) | **[pick_up](dragarea2d#pick_up)**() |  
| [null](https://docs.godotengine.org/en/stable/classes/class_null.html) | **[put_down](dragarea2d#put_down)**() |  
  
## Signals  
  
- **picked_up**() 
  
 Called when parent starts following the mouse.
  
---------
- **put_down**() 
  
 Called when parent stops following the mouse.
  
---------
  
## Properties Descriptions  
  
### grab_centered 
- _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_ **grab_centered**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`True`</th> </tr>  
</tbody></table> If true, the dragged parent will move so that the mouse is at (0, 0).
 If false, the dragged parent will move so that the mouse retains the same relative position.
  
---------
### restrict_x 
- _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_ **restrict_x**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`False`</th> </tr>  
</tbody></table> Prevent dragging from moving parent along the x-axis
  
---------
### restrict_y 
- _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_ **restrict_y**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`False`</th> </tr>  
</tbody></table> Prevent dragging from moving parent along the y-axis
  
---------
### dragging 
- _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_ **dragging**  
  
 Whether the object is currently being dragged
  
---------
### drag_offset 
- _[Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)_ **drag_offset**  
  
 The initial mouse position relative to the dragged object
  
---------
## Method Descriptions  
  
### pick_up 
- _void_ **pick_up**() 
  
 Makes the parent start following the mouse.
  
---------
### put_down 
- _void_ **put_down**() 
  
 Makes the parent stop following the mouse.
  
---------