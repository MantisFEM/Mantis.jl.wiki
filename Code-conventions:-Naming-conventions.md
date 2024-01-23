Julia does have a style guide (see [Style Guide · The Julia Language](https://docs.julialang.org/en/v1/manual/style-guide/), and [Documentation · The Julia Language](https://docs.julialang.org/en/v1/manual/documentation/) for documentation guidelines including docstrings), and while some aspects are nice, naming conventions for functions are rather ambiguous. Also note that the style guide tends to contain more dos and don'ts about general coding rather than name/style conventions.

## From the style guide
- Indent with 4 spaces.
- Append `!` to function names that modify their argument(s).
- Functions that modify their arguments(s) also return that variable for convenience.
- Prefer exported methods over direct field access.
- Use the naming conventions from base (these can be ambiguous!): [Style Guide · The Julia Language](https://docs.julialang.org/en/v1/manual/style-guide/#Use-naming-conventions-consistent-with-Julia-base/)
	- Modules and type names use capitalization and camel case (or UpperCamelCase): `module SparseArrays`, `struct UnitRange`.
	- Functions names are squashedlowercase, except when they aren't.
	- Conciseness is valued, but avoid abbreviation ... (in particular because the abbreviations are easy to forget and may be unclear, which may be avoided when creating our list of abbreviations).
- Function argument ordering ([Style Guide · The Julia Language](https://docs.julialang.org/en/v1/manual/style-guide/#Write-functions-with-argument-ordering-similar-to-Julia-Base)):
	1. Function argument
	2. I/O stream
	3. Input being mutated
	4. Type
	5. Input not being mutated
	6. Key
	7. Value
	8. Everything else (but not 9 and 10)
	9. Varargs
	10. Keyword arguments (it's mandatory to put them last)

### Examples
- `createextractionmatrix` vs `create_extraction_matrix` vs `creat_extr_matrix`
- `createmesh` vs `create_mesh`
- `createfiniteelementspace` vs `createfespace` vs `create_finite_element_space` vs `create_fe_space`

## From the documentation guide
- Documentation strings (docstring) are placed ***before*** the object (function, macro, type, or instance) that it is about.
- Documentation is interpreted as Markdown.
- 11 points:
	1. Start with function signature
	2. Include one-line description
	3. Do not repeat yourself
	4. Only provide argument list when necessary
	5. Provide hints to related functions
	6. Include examples in an `# Examples` section
	7. Use backticks for code and equations `L=3`
	8. Place starting and ending `"""` on separate lines
	9. Respect line length of surrounding code (which appears to only be defined here)
	10. Provide information allowing custom types to implement the function in an `# Implementation` section (for devs)
	11. Long docstrings can be split using an `# Extended help` section.

### Example
```Julia
""" 
    bar(x[, y]) 

Compute the Bar index between `x` and `y`. 

If `y` is unspecified, compute the Bar index between all pairs of columns of `x`.

# Arguments
- `n::Integer`: the number of elements to compute.
- `dim::Integer=1`: the dimensions along which to perform the computation.

# Examples 
```julia-repl
julia> bar([1, 2], [1, 2]) 1
\```
""" 
function bar(x, y) ...
```


## Our own choices
While we should be consistent with base Julia when possible, there are choices we can make ourselves. In particular:
- Abbreviations (which ones and when do we use them?)
- Readability vs speed?
- Enforce style during development? (Is this possible automatically in Julia?)
- Maximum line length? (92 characters are mentioned in the documentation guide, which is quite long)