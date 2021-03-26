Get traditional, directed paths from the *DAG* encoded in the model.

This includes all standard, directed paths as well-defined in graph terminology, and explicitly does **not** include any backdoor paths.

## Function Signature - Do.standard_paths

### Header

```py
def (src: Collection[Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]], dst: Collection[Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]) -> Collection[Sequence[str]]
```

### Parameters

#### src
```py
typing.Collection[typing.Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]
```
#### dst
```py
typing.Collection[typing.Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]
```
### Return Value

```py
typing.Collection[typing.Sequence[str]]
```

<hr />


## Example

```python
from do.API import Do

do_api = Do("models/model1.yml")

paths = do_api.standard_paths({"x", "y"}, {"z"})
```

**Important**
- Since collections of vertices are provided, any path from some vertex in ``src`` to some vertex in ``dst`` is included in the returned collection.