### Problem information
| Variable   | Type      |
|------------|-----------|
| boundary_conditions | (Vector{Function}) |
| boundary_type | (Vector{String}) |
| problemA | (Function) |
| problemB | (Function)   |
| mesh_subdivision | (Vector{Int}) |
| p | (Vector{Int}) |
|k | (Vector{Int}) |
|domain | (possibly a structure?) |
| n_quadrature | (Int) |
|n_plot | (Int) |

### Reference Data

| Variable   | Type      |
|------------|-----------|
| quad_nodes | (Array{Float64}) | 
| quad_weights | (Array{Float64}) |
| reference_functions | (Array{Float64}) |
| reference_functions_der | Array{Float64}) |
| basis_functions | Array{Float64}) |
| basis_functions_der | Array{Float64}) |
| degree | Int |
| create_referenceData | Function |
| referenceData | Structure |

### Mesh

| Variable   | Type      |
|------------|-----------|
| number_elements | Int |
| elements | Array{Float64} |
| create_Mesh| Function |
| Mesh | Structure | 

### Geometry


| Variable   | Type      |
|------------|-----------|
| points_map | Array{Float64} |
| points_map_der | Array{Float64} |
| points_inv_map_der | Array{Float64} |
| create_Geometry | Function |
| Geometry | Structure |

### Finite Element Space

| Variable   | Type      |
|------------|-----------|
| p | Vector{Int} |
| k | Vector{Int} |
| x_dimension | Int |
| y_dimension | Int |
| dimension | Int |
| extraction_coefficients | Array{Float64} |
| basis_support | Array{Float64} |
| boundary_functions | Vector{Function} |
| create_FESpace | Function |
| FESpace | Structure |

### Assembly
| Variable   | Type      |
|------------|-----------|
| p_quad | Vector{Int} |
| get_quadrature | Function |
| quad_nodes | Array{Float64} |
| quad_weights | Array{Float64} |
| active_bases | Function |
| active_bases_idxs | Vector{Int} |
| n_active_bases | Int |
| evaluate | Function |
| active_bases_eval | Array{Float64} |
| evaluate_hodge | Function |
| active_bases_hodge_eval | Array{Float64} |