### Problem information
| Variable   | Type      | Description |
|------------|-----------| -----------|
| boundary_conditions | Vector{Function} | Describes the boundary conditions of the PDE in the form of functions |
| boundary_type | Vector{String} | Denotes whether the boundary has Dirichlet conditions or not | 
| bilinear_form | Function | The bilinear form $a$ in the equation $a(u,v) = b(v)$ |
| linear_form | Function | The linear form $b$ in the equation $a(u,v) = b(v)$ |
| mesh_subdivision | Vector{Int} | Specifies the number of mesh subdivisions in each dimension | 
| p | Vector{Int} | Specifies the degree of the B-Spline basis in each dimension |
|k | Vector{Int} | Specifies the regularity of the B-Spline basis in each dimension |
|domain | Structure | Contains the geometric information of the PDE's domain |
| n_quadrature | Int | Number of quadrature points to be used in integral evaluation |
|n_plot | Int | Number of points to be used for plotting |

### Reference Data
| Variable   | Type      | Description |
|------------|-----------| -----------|
| quad_nodes | Array{Float64} | Evaluation of the quadrature points |
| quad_weights | Array{Float64} | Weights of the quadrature points |
| reference_functions | Array{Float64} | Evalution of the B-Splines in each dimension of the reference element |
| reference_functions_der | Array{Float64} | Derivatives of the B-Splines in each dimension of the reference element |
| basis_functions | Array{Float64} | Evalution of the tensor B-Splines in the reference element |
| basis_functions_der | Array{Float64} | Derivative of the tensor B-Splines in the reference element |
| degree | Int | Degree of the function space |
| create_referenceData | Function | Creates structure with the previous reference data |
| referenceData | Structure | Contains the previous reference data |

### Mesh

| Variable   | Type      | Description |
|------------|-----------| -----------|
| number_elements | Int | Number of discrete elements |
| elements | Array{Float64} | Evaluation of the points determining the element |
| create_Mesh| Function | Creates structure with the previous mesh data |
| Mesh | Structure |  Contains the previous mesh data |

### Geometry


| Variable   | Type      | Description |
|------------|-----------| -----------|
| points_map | Array{Float64} | Mapping of the reference element quadrature notes to each element |
| points_map_der | Array{Float64} | Derivative of the mapping of the reference element quadrature notes to each element |
| points_inv_map_der | Array{Float64} | Inverse of derivative of the mapping of the reference element quadrature notes to each element |
| create_Geometry | Function | Creates structure with the previous geometry data |
| Geometry | Structure | Contains the previous geometry data |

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