Get the ancestors of some vertex *v*, where an ancestor is some vertex *a* such that a directed path ``(a, ..., v)`` is in the graph.

## Function Signature - Do.ancestors

### Header

```py
def (v: Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]) -> Collection[Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]
```

### Parameters

#### v
```py
typing.Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]
```
### Return Value

```py
typing.Collection[typing.Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]
```

<hr />


### Example

```python
from do.API import Do

model = "models/model1.yml"
do_api = Do(model)

ancestors = do_api.ancestors("x")
```

**Important**
- The ancestors are always returned as a (possibly **empty**) collection of vertices.