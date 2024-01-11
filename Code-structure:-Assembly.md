System matrix assembly should be done with the minimum requirements of information possible. Specific properties of each object used during assembling should be the responsibility of the object itself, not the assembly algorithm.

# Assembly algorithm for mass matrices

```julia
for element_idx in element_list
    # Get quadrature nodes and weights of degree p_quad
    quad_nodes, quad_weights = get_quadrature(p_quad) 
    
    # Get the indices and number of global bases present in the element element_idx
    active_bases_idxs = active_bases(basis, element_idx)  
    n_active_bases = n_active_bases(basis, element_idx)
    
    # Evaluate the active bases at the element element_idx
    active_bases_eval = evaluate(basis, element_idx, quad_nodes)
    active_bases_hodge_eval = evaluate_hodge(basis, element_idx, quad_nodes)
    
    # Compute all cross inner products between the active bases
    # (\varphi_{i}, \varphi_{j})_{\Omega_{element_idx}}
    for active_bases_idx_l in range(1, n_active_bases)
       for active_bases_idx_r in range(1, n_active_bases)
          S[active_bases_idxs[active_bases_idx_l], active_bases_idxs[active_bases_idx_r]] = (wedge(active_bases_eval[active_bases_idx_l, :],  active_bases_hodge_eval[active_bases_idx_r, :]) * quad_weights).sum()
       end
    end
end
```

# Open topics

* This algorithm does not explicitly include the mapping. How do we wish to treat that?
   * Do we implement that in the Assembly function?
   * Or do we construct wedge and star operators (as proposed in the algorithm) and use that? If we add these two operators then we can use the algorithm. Is this efficient?

* We need different, but similar, algorithms for different assemblies
   * Mass matrix assembly
   * Stiffness matrix assembly
   * Forcing term assembly
   * Nonlinear terms assembly (and other different terms)

* The basis needs to include its rank (k-form) so that we can compute wedges between different k-forms. 