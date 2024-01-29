System matrix assembly should be done with the minimum requirements of information possible. Specific properties of each object used during assembling should be the responsibility of the object itself, not the assembly algorithm.

# Assembly algorithm for bilinear forms

```julia
for element_idx in element_list
    # Compute all cross inner products between the active bases
    # (\varphi_{i}, \varphi_{j})_{\Omega_{element_idx}}

    # Use the element assembler to compute the local evaluation of the bilinear form
    active_bases, n_active_bases, n_spaces, S_local = bilinear_form(elment_idx, mixed_space, data_fields)

    # Populate the index vector and value vector of the sparse matrix representing the bilinear form
    for space_idx in range()



    for active_bases_idx_l in range(1, n_active_bases)
       for active_bases_idx_r in range(1, n_active_bases)
          S_i_idx[data_idx] = active_bases_idxs[active_bases_idx_l]
          S_j_idx[data_idx] = active_bases_idxs[active_bases_idx_r]
          S_values[data_idx] = S_local[active_bases_idx_l, active_bases_idx_r]
       end
    end
end

# Assemble the sparse matrix
S = sparse(S_i_idx, S_j_idx, S_values)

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