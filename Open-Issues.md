
### 1. EclipseLink SEQUENCE
EclipseLink creates a SEQUENCE table automatically for any database that supports. But that mechanism does not work with SP.   A user is responsible to create a SEQUENCE table and add a SEQ entry. 

A global SEQUENCE table for all sequences is the solution of EclipseLink, this is not an efficient solution for massive insertions, many locks and unlocks will be required. Even, EclipseLink provides a way to tune sequence connection pools. This is still not a good solution. We need a better solution.


