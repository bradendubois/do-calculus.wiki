Details on the custom exceptions that can be raised when using the [[API|Do API]].

Exceptions are stored in ``do/structures/Exceptions``.

## <class 'do.structures.Exceptions.IntersectingSets'>

> Raised when attempting any backdoor-path related searches, where the source, destination, and/or optional deconfounding
set of vertices intersect.



## <class 'do.structures.Exceptions.InvalidOutcome'>

> Raised when attempting to evaluate some query, where a given Outcome or Intervention has been assigned an outcome
that is not possible for that respective variable.



## <class 'do.structures.Exceptions.MissingTableRow'>

> Raised when a row is missing from a table, but was expected. Can occur during probability queries.



## <class 'do.structures.Exceptions.NoDeconfoundingSet'>

> Raised when attempting to perform a query on a set of data for which deconfounding is necessary, but no sufficient
set of variables by which to block backdoor paths is possible.



## <class 'do.structures.Exceptions.ProbabilityException'>

> A base Exception to catch all Probability-code-related Exceptions,
but still crash on any other Exceptions as they should be caught"



## <class 'do.structures.Exceptions.ProbabilityIndeterminableException'>

> A slightly more specialized Exception for indicating a failure to compute a probability, and inability to
continue/no further options. This should never occur with a consistent model.

