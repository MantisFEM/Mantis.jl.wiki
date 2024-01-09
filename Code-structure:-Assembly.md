System matrix assembly should be done with the minimum requirements of information possible. Specific properties of each object used during assembling should be the responsibility of the object itself, not the assembly algorithm.

# Assembly algorithm

```julia
for element_idx in element_list
    global_basis_idxs = C[element_idx, :]  # get

end
```