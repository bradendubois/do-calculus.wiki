Get all sinks in the graph, where a sink is defined as vertex with no child.

## Function Signature - Do.sinks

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

sinks = do_api.sinks()
```

**Important**
- The sinks are always returned as a collection of vertices.