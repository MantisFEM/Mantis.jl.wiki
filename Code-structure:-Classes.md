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

# Mesh, Geometry, Finite Elements

```mermaid
classDiagram
    note for PatchTopology "half-edge/half-face data structure\n storing the coarsest quad/hex\n patch connectivity"
    class PatchTopology{
        +Halfedge or Halfface data for patch connectivity
    }

    note for SingleLevelMesh "patch-wise tensor-product\n conforming quad/hex mesh\n built on given patch topology"
    SingleLevelMesh <|-- PatchTopology
    class SingleLevelMesh{
        
    }

    note for SingleLevelFESpace "single level finite element\n space for a SingleLevelMesh"
    SingleLevelFESpace <.. SingleLevelMesh
    class SingleLevelFESpace{
        
    }

    note for HierarchicalFE "hierarchically refined\n finite element space\n and mesh built from\n SingleLevelFESpaces\n and SingleLevelMeshes"
    SingleLevelFESpace <.. HierarchicalFE
    SingleLevelMesh <.. HierarchicalFE
    class HierarchicalFE{
        
    }

    note for Geometry "patchwise-discontinuous\n FEFunctions that define geometry"
    Geometry ..|> HierarchicalFE
    class Geometry{
        +Discontinuous hierarchical FE space
        +Geometry control points
    }
        
```

# Forms: e.g., linear, bilinear
```mermaid
classDiagram
    class MixedSpace{
    }

    class FESpace {
    }
    
    class ZeroFormSpace{
    }

    class OneFormSpace{
    }

    class TwoFormSpace{
    }

    class ThreeFormSpace{
    }

    class Field {
    }

    class FEField{
    }
    
    class ExpressionField{
    }

    class Basis{
    }

    
    
    MixedSpace *-- FESpace : composed of

    FESpace <|-- ZeroFormSpace : is
    FESpace <|-- OneFormSpace
    FESpace <|-- TwoFormSpace
    FESpace <|-- ThreeFormSpace

    FESpace *-- Basis

    Field <|-- FEField : is
    Field <|-- ExpressionField : is

    FEField *-- FESpace : composed of
    
```