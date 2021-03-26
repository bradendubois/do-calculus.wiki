Get all roots in the graph, where a root is defined as a vertex with no parent.

## Function Signature - Do.roots

### Header

```py
def () -> Collection[Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]
```

### Parameters

**None**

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

roots = do_api.roots()
```

**Important**
- The roots are always returned as a collection of vertices.