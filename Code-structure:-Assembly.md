System matrix assembly should be done with the minimum requirements of information possible. Specific properties of each object used during assembling should be the responsibility of the object itself, not the assembly algorithm.

# Assembly algorithm

```julia
for element_idx in element_list
    quad_nodes, quad_weights = get_quadrature(p_quad)  # get quadrature nodes and weights of degree p_quad
    active_basis_idxs = basis.get_active_basis(element_idx)  # get the indices of the global basis present in the element element_idx
    n_active_basis = basis.get_n_active_basis(element_idx)  # get the number of active basis in element element_idx
    basis_in_element = basis.evaluate(element_idx, quad_nodes)  # evaluate the active basis at the element element_idx
    
    for active_basis_idx in range(1, n_active_basis)
       for active_basis_idx in range(1, n_active_basis)
          basis_in_element[active_basis_idx, :] + basis_in_element[active_basis_idx, :]
       end
    end
end
```