# Basis

```mermaid
classDiagram
    note for LocalMultivariateBasis "returns basis for forms of given rank"
    class LocalMultivariateBasis{
        +Vector p
        +Int rank
        +evaluate(Points eval_nodes)
    }

    note for LocalUnivariateBasis "scalar functions"
    class LocalUnivariateBasis{
        +Int p
        +evaluate(Points eval_nodes)
        +evaluate(QPoints eval_nodes) # saves the computed basis and quadrature points for reuse
    }

```

# Mesh, Geometry, Finite Elements

```mermaid
classDiagram
    note for PatchTopology "half-edge/half-face data structure\n storing the coarsest quad/hex\n patch connectivity"
    class PatchTopology{
        +MeshCore.IncRel IncidenceRelation_3_0
        +MeshCore.IncRelIncidenceRelation_3_1
        +MeshCore.IncRelIncidenceRelation_3_2
        +PatchTopology(Array(Int, 2) cells, Array(Float, 2) vertices)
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

    note for Geometry "globally C0\n single-level FEFields\n that define geometry"
    Geometry ..|> HierarchicalFE
    class Geometry{
        +C0 single-level FE space
        +Geometry control points
        +mappings, jacobians, second-fundamental form, ...
    }
        
```

# Forms: e.g., linear, bilinear
```mermaid
classDiagram
    note for MixedSpace "A MixedSpace is a collection of \n FESpaces in a specific order for \n solving Mixed FEM problems or \n systems of PDEs with multiple fields."
    class MixedSpace{
    }

    note for FESpace "A FESpace is an abstract class that\n defines a function space, aggregates local Basis with\n extraction coefficients, and is defined over a mesh."
    class FESpace {
       <<abstract>>
    }

    note for FormSpace "A FormSpace is a FESpace for representing \n the different types of form spaces."
    class FormSpace {
       <<abstract>>
    }
 
    note for ScalarFormSpace "A ScalarFormSpace is a FESpace for representing \n the scalar form spaces like n-form spaces."
    note for ScalarFormSpace "Hodge is a function that takes a k-form \n evaluated at some points and a metric \n evaluated at the same points"
    note for ScalarFormSpace "Wedge is a function that takes a k-form \n evaluated at some points and another j-form \n evaluated at the same points"
    class ScalarFormSpace {
       <<abstract>>
       +Hodge(k-form, metric)
       +Wedge(k-form, j-form)
    }
    
    class ZeroFormSpace{
    }

    class OneFormSpace{
    }

    class TwoFormSpace{
    }

    class ThreeFormSpace{
    }
 
    note for Field "A Field is a space dependent quantity,\nwhich can be evaluated at different points in space."
    class Field {
       <<abstract>>
    }

    class FEField{
    }
    
    class ExpressionField{
    }

    class Basis{
    }

    class Mesh{
    }

    
    
    MixedSpace *-- FESpace : composed of
    
    FESpace <|-- FormSpace : is

    FormSpace <|-- ScalarFormSpace : is

    ScalarFormSpace <|-- ZeroFormSpace : is
    ScalarFormSpace <|-- OneFormSpace
    ScalarFormSpace <|-- TwoFormSpace
    ScalarFormSpace <|-- ThreeFormSpace

    FESpace *-- Basis
    FESpace *-- Mesh

    Field <|-- FEField : is
    Field <|-- ExpressionField : is

    FEField *-- FESpace : composed of
    
```

# Pointwise wedge and hodge evaluators that can be combined to evaluate complex expressions (inner products, etc.)