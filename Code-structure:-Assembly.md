System matrix assembly should be done with the minimum requirements of information possible. Specific properties of each object used during assembling should be the responsibility of the object itself, not the assembly algorithm.

# Assembly algorithm

```julia
for element_idx in element_list
    # Get quadrature nodes and weights of degree p_quad
    quad_nodes, quad_weights = get_quadrature(p_quad) 
    
    # Get the indices and number of the global basis present in the element element_idx
    active_basis_idxs = basis.get_active_basis(element_idx)  
    n_active_basis = basis.get_n_active_basis(element_idx)
    
    # Evaluate the active basis at the element element_idx
    basis_in_element = basis.evaluate(element_idx, quad_nodes)  
    
    # Compute all cross inner products between the active basis
    # (\varphi_{i}, \varphi_{j})_{\Omega_{element_idx}}
    for active_basis_idx_l in range(1, n_active_basis)
       for active_basis_idx_r in range(1, n_active_basis)
          S[active_basis_idxs[active_basis_idx_l], active_basis_idxs[active_basis_idx_r]] = (basis_in_element[active_basis_idx_l, :] * basis_in_element[active_basis_idx_r, :] * quad_weights).sum()
       end
    end
end
```