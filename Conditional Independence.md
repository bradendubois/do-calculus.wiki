Determine if two sets of variables in the model are conditionally independent.

## Function Signature - Do.independent

### Header

```py
def (s: Collection[Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]], t: Collection[Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]], dcf: Union[Collection[Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]], NoneType] = None) -> bool
```

### Parameters

#### s
```py
typing.Collection[typing.Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]
```
#### t
```py
typing.Collection[typing.Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]]
```
#### dcf
```py
typing.Union[typing.Collection[typing.Union[do.structures.VariableStructures.Variable, do.structures.VariableStructures.Outcome, do.structures.VariableStructures.Intervention, str]], NoneType]
```
### Return Value

```py
<class 'bool'>
```

<hr />


## Independent

```python
from do.API import Do

# Assume this were a detailed model conforming to the above graph...
model = dict()

do_api = Do(model)

independent = do_api.independent({"x"}, {"y"})

independent_2 = do_api.independent({"x"}, {"y"}, {"z"})

independent_3 = do_api.independent({"y"}, {"z"}, dcf=None)

if independent:
    print("Independent!")
else:
    print("Not independent!")
```

A boolean for whether the two sets are conditionally independent, given some optional deconfounding set, is returned.

**Important**
- The third parameter, a set of deconfounding variables, can be given, to block backdoor paths from ``s`` to ``t``.
- If there are no deconfounding variables, an empty collection can be provided, *omitted entirely*, or explicitly set to ``None``.