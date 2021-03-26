Get the descendants of some vertex *v*, where a descendant is some vertex *d* such that a directed path ``(v, ..., d)`` is in the graph.

## Function Signature - Do.descendants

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

descendants = do_api.descendants("x")
```

**Important**
- The descendants are always returned as a (possibly **empty**) collection of vertices.