Details on getting the topology of the model.

See details in [[Definitions]] for information on the topology-ordering.

## Topology

Getting a topological ordering of the model.

## Function Signature - Do.topology

### Header

```py
def () -> Sequence[Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]
```

### Parameters

**None**

### Return Value

```py
typing.Sequence[typing.Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]
```

<hr />


### Example

```python
from do.API import Do

do_api = Do("models/model1.yml")

topology = do_api.topology()

for v in topology:
    print(v)
```

**Important**
- A sequence of *N* vertices is returned.

<hr />

## Topology Position

Get the position of some vertex in the model in its topological ordering.

## Function Signature - Do.topology_position

### Header

```py
def (v: Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]) -> int
```

### Parameters

#### v
```py
typing.Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]
```
### Return Value

```py
<class 'int'>
```

<hr />


```python
from do.API import Do

do_api = Do("models/model1.yml")

position = do_api.topology("x")
print(position)
```

**Important**
- The topological ordering begins at V1, so the value returned for a graph of N vertices is in the range \[1, N\].