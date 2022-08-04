Quick Sections:

This is where explanations of what methods and algorithms will be.
# Main classes and utility methods
## `gui.py`
#### `relative_to_assets(path: str) -> Path`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Takes a string and appends the correct path to the assets folder (containing images) to the string input. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** str `ASSETS_PATH` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** N/A \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** Str, path relative to assets.

#### `updateVariables()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Receives input from the fields of the GUI and updates the global variables associated with them. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** str `functionStr` (global), str `variable` (global), int `point` (global), int `power` (global), str `lExpress` (global), lambdaFunction `lFunc` (global)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** Assigns each variable and prints the result in console log. lExpress is assigned as `"lambda " + variable + ": " + functionStr`, then `eval(lExpress)` is used to generate a lambda function for the input function. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A

#### `calculate()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Calculates polynomials and generates graph and CRN. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** _**TODO**_ \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;&nbsp; Updates global variables. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;&nbsp; Determines FuncTypes value. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.&nbsp;&nbsp; Sets global Function class variable. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.&nbsp;&nbsp; Generates Polynomial and Rearrangement Coefficients. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.&nbsp;&nbsp; Generates Circuit Diagram (NetworkX). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.&nbsp;&nbsp; Generates the Chemical Reaction Network (CRN). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.&nbsp;&nbsp; Determines the Maclaurin Series and Rearrangement Strings and displays them on GUI. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.&nbsp;&nbsp; Traces the function to find the expected value and displays it on the GUI. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7.&nbsp;&nbsp; Displays the Chemical Reaction Network (CRN) on the GUI. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.&nbsp;&nbsp; Displays the Circuit Diagram on the GUI. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A, everything is done through global variables.

#### `clearEq()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Clears the equation field in the GUI (button press). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** Tkinter Entry `entry_4` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** Delete from position 0 to end of input string. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A

#### `insertVar()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Insert a variable into the equation field in the GUI (button press). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** Tkinter Entry `entry_4` (global), str `variable` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** Insert at current cursor position. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A

#### `insertButton(button)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Inserts something into the equation field in the GUI (button press). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** Object `button` (pass by value), Tkinter Entry `entry_4` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** `button` variable is validated to a corresponding button on the GUI. When pressed, it will add what that button says into the equation field in the GUI. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A

#### Misc Algorithms/Programming
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Back-bone generation of the GUI. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** Tkinter Window `window` (global), Tkinter Canvas `canvas` (global), Tkinter Button `button_{1-33}` (global), PhotoImage `button_image_{1-33}` (global), Tkinter Entry `entry_{1-8}` (global), PhotoImage `entry_image_{1-8}` (global), PhotoImage `image_{1-3}` (global), PhotoImage `image_image_3` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;&nbsp; Initialize Tkinter window. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;&nbsp; Initialize Tkinter canvas and attach to window. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.&nbsp;&nbsp; Initialize and position buttons, entries, labels, and images. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.&nbsp;&nbsp; Make window resizeable. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.&nbsp;&nbsp; Begin GUI loop. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A

## `Function.py`
#### Class Variables (Global)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Global variables initialized in self.__init__(). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** NoneType->Graph `circuit`, NoneType->Dict `horner_coeffs`, NoneType->Dict `doubleNAND_coeffs`, NoneType->Dict `poli_coeffs`, NoneType->Dict `taylor_coeffs`, NoneType->str `taylorString`, NoneType->str `rearrangeString`, NoneType->str `CRN`, NoneType->str `traceString`, float `traceValue`, NoneType->RearrangeType `rearrangeType`, Lambda Function `function`, int `point`, int `order`, FuncType `functype`, str `title`, str `variable \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** Set defaults in initialization, then as coefficients, graphs, and CRNs are generated, they'll be set to their correct values. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A, global variables

#### `generateCoeffs()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Generates taylor series, polynomial, and rearrangement coefficients and prints its findings. This step determines type of rearrangement. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** Dict `taylor_coeffs` (global), Dict `poli_coeffs` (global), str `taylorString` (global), RearrangementType `rearrangementType` (global), str `rearrangementString` (global), Dict `horner_coeffs` (global), Dict `doubleNAND_coeffs` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;&nbsp; Determine Taylor Coefficients, print findings. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;&nbsp; Determine Polynomial Coefficients, print findings. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.&nbsp;&nbsp; Generate polynomial string (`taylorString`). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.&nbsp;&nbsp; Determine Rearrangement Type. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.&nbsp;&nbsp; Generate rearrangement coefficients (either Horner's or Double-NAND), print findings. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.&nbsp;&nbsp; Generate rearrangement string. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A, sets global variables.

#### `determineRearrangement()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Determines which rearrangement conditions the given function satisfies. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** Dict `fixedPoliCoeffs` (local), int (acting as bool) `alternatingSign` (local), int (acting as bool) `decreasingCoeffs` (local), int (acting as bool) `decreasingCoeffs` (local), int (acting as bool) `allPositive` (local), float `poli_total` (local), float `lastValue` (local) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;&nbsp; Determine total of all polynomial coefficients. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;&nbsp; Determine if the polynomial is all positive. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.&nbsp;&nbsp; Determine if the polynomial coefficients are decreasing. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.&nbsp;&nbsp; Determine if the polynomial is alternating signs (skips test if all positive). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.&nbsp;&nbsp; If 0 <= coefficient total <= 1 and all coefficients are positive, assign Double NAND Replacement. if the coefficients are decreasing and alternating signs, assign Horner's Expansion. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.&nbsp;&nbsp; Otherwise send Unknown error through `gui.py`. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** RearrangementType.DOUBLE_NAND, RearrangementType.HORNER, or RearrangementType.UNKNOWN

#### `generateCircuit()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Generates a circuit diagram for the given function. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** RearrangeType `rearrangeType` (global), Graph `circuit` (global)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;&nbsp; If Double-NAND rearrangement, calculate Util.doubleNAND_to_circuit(). If Horner's Expansion, calculate Util.horner_to_circuit(). (The GUI uses the `self.circuit = ...` to store and `function.circuit` to load the circuit diagram) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;&nbsp; If rearrangement type is known (i.e., not unknown), display the generated graph to the user (this is ***NOT*** done through the GUI). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** Produces the generated graph to the user. No value is returned, however.

#### `generateReactions()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Using the generated circuit diagram, generate a chemical reaction network (sequence). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** RearrangementType `rearrangementType` (global), str `CRN` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** If rearrangement type is known (i.e., not unknown), generate the CRN using Util.make_reactions(). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A, sets a global variable.

#### `generateTrace()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Find an estimated value for the function at the given point. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** RearrangementType `rearrangementType` (global), str `traceString` (global), int `x` (local), int `point` (global), float `traceValue` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;&nbsp; Determine traceString (rearrangementString, but forcing "x" to be the variable). \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;&nbsp; Set `x` to the value of the function's point specification and evaluate the string to generate the trace. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** N/A, sets a global variable.

#### `isSinusoidal()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Checks if the function's type is Sinusoidal. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** FuncTypes `functype` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** If the function type is SINE, COSINE, or SINUSOIDAL, return true. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** int either 1 (true) or 0 (false).

#### `isExponential()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Checks if the function's type is Exponential. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** FuncTypes `functype` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** If the function type is EXPONENTIAL, return true. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** int either 1 (true) or 0 (false).

#### `isLogarithmic()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Checks if the function's type is Logarithmic. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** FuncTypes `functype` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** If the function type is LOGARITHMIC, return true. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** int either 1 (true) or 0 (false).

#### `isPolynomial()`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Checks if the function's type is a polynomial. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** FuncTypes `functype` (global) \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** If the function type is POLYNOMIAL, return true. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** int either 1 (true) or 0 (false).


## `Util.py`
### Polynomial Strings
#### `taylorToPolyStr(func, forceX)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `doubleNANDFunctionToStr(func, forceX)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `hornerFunctionToStr(func, forceX)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 


### Coefficient Generators
#### `make_taylor_coeffs(func)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `expand_binomial(point, n)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `make_polynomial(func)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `ignore_small_coeffs(coeffs, ignore_th=1e-4)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `make_horner(func)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `make_doubleNAND(func)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 


### Create NetworkX "gates"
#### `AddBaseGate(graph, gateIndex, gateType, val1Type, value1, val2Type, val2)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `AddGateFromGate(graph, prevGateType, prevGateIndex, newGateIndex, gateType, valType, value)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 


### Generating Circuits
#### `doubleNAND_to_circuit(func)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `horner_to_circuit(func)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 


### Misc Circuits
#### `removeFrivolous(graph)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `show_graph(func)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 


### Generating Chemical Reaction Networks (CRNs)
#### `make_reactions(graph)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 

#### `make_reaction(gate_type, input_substances, output_substances, gateName)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** 


# Useful Enums
## `FuncTypes.py`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** This enum class houses types of polynomial rearrangement such as `FuncTypes.SINUSOIDAL` and `FuncTypes.EXPONENTIAL`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** `SINE`, `COSINE`, `SINUSOIDAL`, `EXPONENTIAL`, `LOGARITHMIC`, `POLYNOMIAL`
#### FuncTypes.isIn(self):
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** If the input is a member of the enum class, return 1 (true); otherwise return 0 (false).\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** int, 1 (true) or 0 (false).

## `GateTypes.py`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** This enum class houses types of polynomial rearrangement such as `GateTypes.NAND` and `GateTypes.AND`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** `NAND`, `AND`, `BNAND`, `BAND`, `MUX` (implementation of BNAND, BAND, and MUX are todo in the future)
#### GateTypes.isIn(self):
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** If the input is a member of the enum class, return 1 (true); otherwise return 0 (false).\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** int, 1 (true) or 0 (false).

## `NotGateTypes.py`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** This enum class houses types of polynomial rearrangement such as `NotGateTypes.INPUT` and `NotGateTypes.CONSTANT`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** `INPUT`, `OUTPUT`, `CONSTANT`, `INTERMEDIATE`
#### NotGateTypes.isIn(self):
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** If the input is a member of the enum class, return 1 (true); otherwise return 0 (false).\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** int, 1 (true) or 0 (false).

## `RearrangeType.py`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** This enum class houses types of polynomial rearrangement such as `RearrangeType.HORNER` and `RearrangeType.DOUBLE_NAND`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Variables:** `HORNER`, `DOUBLE_NAND`, `UNKNOWN`
#### RearrangeType.isIn(self):
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**General Algorithm (_if applicable_):** If the input is a member of the enum class, return 1 (true); otherwise return 0 (false).\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns (_if anything_):** int, 1 (true) or 0 (false).
