Get the children of some vertex *v*, where a child is some vertex *c* such that the edge ``(v, c)`` is in the graph.

## Function Signature - Do.children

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

children = do_api.children("x")
```

**Important**
- The children are always returned as a (possibly **empty**) collection of vertices.