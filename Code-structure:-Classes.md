# Basis

```mermaid
classDiagram
    note for Basis "evaluate_hodge evaluates the Hodge-* of the basis."
    class Basis{
        +Int p
        +Int dimension
        +Int rank
        +evaluate(Int element_idx, Vector(Float64, dimension) x)
        +evaluate_hodge(Int element_idx, Vector(Float64, dimension) x)
        +active_bases(Int element_idx) Vector(Int, n)
        +n_active_bases(Int element_idx) Int
    }
    
```