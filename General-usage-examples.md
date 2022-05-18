## Complete pipeline

This is an example on one usage, but of course, it will mainly depends on your needs.

### Load the data
```python
import json

with open("input.json", "r") as json_file:
    data = json.load(json_file)
```

### [[Parse|Parsers]] the data
```python
from argonodes.parsers import JSONParser

parser = JSONParser()
json_data = parser(data)
```

### Create a [[Tree|Nodes]] for exploration
```python
from argonodes.nodes import Tree

tree = Tree(json_data)
```

### [[Play|Appliers]] with the Tree
```python
from argonodes.applies import DistinctValues

distinct_values = DistinctValues()

distinct_values(tree)
# or
tree.apply(distinct_values)
```

### Create a [[Model|Models]] from the Tree
```python
from argonodes.models import Model

model = Model(name="My model", traversal=tree.traversal)
```

### [[Filter|Filters]] the Model
```python
from argonodes.filters import Filter

keep_placeVisit_only = Filter(model, paths="$.timelineObjects[*].placeVisit")

keep_placeVisit_only(model)
# or
model.apply(keep_placeVisit_only)
```

### [[Export|Exporters]] the Model
```python
from argonodes.exporters import JSONExporter

exporter = JSONExporter()

json_out = model.export(exporter)
# or
json_out = exporter(model)
```

## Ugly working one liner

```python
with open("input.json", "r") as json_file:
    json_out = Model(Tree(json.load(json_file))).export(exporter)
```
