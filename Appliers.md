Appliers are functions or objects passed as parameters to a Node to allow modifications, additions, or exploration on the data of the Node, and/or its children.

The idea is identical to that of the Visitor pattern.

## Types of Appliers

There are two types of Appliers: Appliers that add/modify existing attributes in the Node, and Appliers that extract attributes from the Node. These Appliers are respectively functions and objects.

### Functions

When the Applier adds or modifies information about a Node, an Applier can be created as a function:

```python
def base_apply(node, rec=True, *args, **kwargs) -> None:
    def apply_to(node):
        pass

    def recur(node):
        apply_to(node)
        if node.children:
            for children in node.children:
                recur(children)

    if rec:
        recur(node)
    else:
        apply_to(node)

    return
```

A Applier methods will take as mandatory arguments `node`, the base Node on which the function will be applied (usually the root of a Tree), and a boolean `rec`, which indicates whether the function should be applied recursively to the children of the Node.

In general, two helpers methods will be defined: a first helper `apply_to`, which takes a Node `node` as a mandatory argument, and which allows the modification to be performed on a single Node; a second helper `recur`, which takes as well a Node `node`as a mandatory argument, which will use `apply_to`, and then traverse the children of the Node. Whether it should be depth or breath first is up to you.

Finally, the `rec` parameter will allow you to choose whether to apply the function only to the Node passed as an argument, or to the Node passed as an argument and its children. In some cases, it makes no sense to have no recursion; it is sufficient to enforce recursion, for example:

```python
if not rec:
    raise AssertionError("Cannot make that operation not recursively.")
```

The Applier shouldn't return anything, so that chaining can be done (e.g., `tree.apply(foo).apply(bar)`).

### Objects

Sometimes it is necessary to extract data completely to perform external transformations, without necessarily wanting to apply these transformations on the Node. In these cases, it is possible to define Appliers as a separate object, so that they can be used independently.

```python
class BaseApply:
    def __init__(self):
        self.data = None

    def __call__(self, node, rec=True, *args, **kwargs) -> None:
        def apply_to(node):
            pass

        def recur(node):
            apply_to(node)
            if node.children:
                for children in node.children:
                    recur(children)

        if rec:
            recur(node)
        else:
            apply_to(node)

        return

    @property
    def data(self):
        return self.data

    @data.setter
    def data(self, value):
        raise AttributeError("Cannot set `data`.")
```

For the most part, it is sufficient to define a call dunder, with the same behaviour as described for [#functions](functions). It is also good practice to protect the data retrieved from the Node (in the example given, `self.data`) with overloaded getters/setters.

## Usage example

```python
from argonodes.nodes import Tree
from argonodes.appliers import DistinctValues

json_data = ...
tree = Tree(json_data)

distinct_values = DistinctValues()
```

then:

```python
tree.apply(distinct_values)
```

or (if the Applier is an object like in this case):

```python
distinct_values(tree)
```
