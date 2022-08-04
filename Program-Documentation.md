Quick Sections:

This is where explanations of what methods and algorithms will be.
# Main classes and utility methods
## `gui.py`
#### `relative_to_asses(path: str) -> Path`
#### `updateVariables()`
#### `calculate()`
#### `clearEq()`
#### `insertVar()`
#### `insertButton(button)`
#### Misc Algorithms/Programming


## `Function.py`
#### Class Variables (Global)
#### `generateCoeffs()`
#### `determineRearrangement()`
#### `generateCircuit()`
#### `generateReactions()`
#### `generateTrace()`
#### `isSinusoidal()`
#### `isExponential()`
#### `isLogarithmic()`
#### `isPolynomial()`

## `Util.py`
### Polynomial Strings
#### `taylorToPolyStr(func, forceX)`
#### `doubleNANDFunctionToStr(func, forceX)`
#### `hornerFunctionToStr(func, forceX)`

### Coefficient Generators
#### `make_taylor_coeffs(func)`
#### `expand_binomial(point, n)`
#### `make_polynomial(func)`
#### `ignore_small_coeffs(coeffs, ignore_th=1e-4)`
#### `make_horner(func)`
#### `make_doubleNAND(func)`

### Create NetworkX "gates"
#### `AddBaseGate(graph, gateIndex, gateType, val1Type, value1, val2Type, val2)`
#### `AddGateFromGate(graph, prevGateType, prevGateIndex, newGateIndex, gateType, valType, value)`

### Generating Circuits
#### `doubleNAND_to_circuit(func)`
#### `horner_to_circuit(func)`

### Misc Circuits
#### `removeFrivolous(graph)`
#### `show_graph(func)`

### Generating Chemical Reaction Networks (CRNs)
#### `make_reactions(graph)`
#### `make_reaction(gate_type, input_substances, output_substances, gateName)`

# Useful Enums
## `FuncTypes.py`
## `GateTypes.py`
## `NotGateTypes.py`
## `RearrangeType.py`