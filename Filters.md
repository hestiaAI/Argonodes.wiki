Filters are elements to be applied on [[Models]] or on [[Nodes]] to do a preliminary sorting. Filters can be used to sort on paths directly, or in a more granular way on the elements of each Node separately.

## Usage example

```python
from argonodes.filters import Filter

keep_placeVisit_only = Filter(model, paths="$.timelineObjects[*].placeVisit")

keep_placeVisit_only(model)
# or
model.apply(keep_placeVisit_only)
```
