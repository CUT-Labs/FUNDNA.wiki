Quick Sections:

This is where explanations of what methods and algorithms will be.
# Main classes and utility methods
## `gui.py`
#### `relative_to_assets(path: str) -> Path`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `updateVariables()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `calculate()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `clearEq()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `insertVar()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `insertButton(button)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### Misc Algorithms/Programming
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 



## `Function.py`
#### Class Variables (Global)
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `generateCoeffs()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `determineRearrangement()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `generateCircuit()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `generateReactions()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `generateTrace()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `isSinusoidal()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `isExponential()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `isLogarithmic()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `isPolynomial()`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 


## `Util.py`
### Polynomial Strings
#### `taylorToPolyStr(func, forceX)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `doubleNANDFunctionToStr(func, forceX)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `hornerFunctionToStr(func, forceX)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 


### Coefficient Generators
#### `make_taylor_coeffs(func)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `expand_binomial(point, n)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `make_polynomial(func)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `ignore_small_coeffs(coeffs, ignore_th=1e-4)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `make_horner(func)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `make_doubleNAND(func)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 


### Create NetworkX "gates"
#### `AddBaseGate(graph, gateIndex, gateType, val1Type, value1, val2Type, val2)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `AddGateFromGate(graph, prevGateType, prevGateIndex, newGateIndex, gateType, valType, value)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 


### Generating Circuits
#### `doubleNAND_to_circuit(func)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `horner_to_circuit(func)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 


### Misc Circuits
#### `removeFrivolous(graph)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `show_graph(func)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 


### Generating Chemical Reaction Networks (CRNs)
#### `make_reactions(graph)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 

#### `make_reaction(gate_type, input_substances, output_substances, gateName)`
**Description:** \
**Variables:** \
**General Algorithm (_if applicable_):** \
**Returns (_if anything_):** 


# Useful Enums
## `FuncTypes.py`
## `GateTypes.py`
## `NotGateTypes.py`
## `RearrangeType.py`