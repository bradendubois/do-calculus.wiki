Get the parents of some vertex *v*, where a parent is some vertex *p* such that the edge ``(p, v)`` is in the graph.

## Function Signature - Do.parents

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

parents = do_api.parents("x")
```

**Important**
- The parents are always returned as a (possibly **empty**) collection of vertices.