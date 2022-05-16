Nodes are the building block of the whole pipeline to augment data with semantics. With Nodes, data can be passed in JSON, which can be explored, described, and tagged, and the nodes can then be used to build data models.

> Note: Tree is a special node with the automatic name "$" and the automatic type "Root". Useful for quickly creating trees!

## Usage example

```python
from argonodes.nodes import Tree

json_data = ...
tree = Tree(json_data)
```
