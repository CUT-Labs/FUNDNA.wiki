# Using the GUI:
1. **Launch the Function Designer GUI**
   - ![image](https://user-images.githubusercontent.com/12401685/193466891-5bf5314b-98d8-44ff-a559-87c03e434e10.png)
2. **Enter your function and its specifications**
   - Please make sure it fits the specifications on the [Software Usage and Notes Page](https://github.com/Jacksonnnnn/dna-computing/wiki/Software-Usage-and-Notes).
   - ![image](https://user-images.githubusercontent.com/12401685/193466904-2ed62247-7365-428d-84e1-697efda3f91c.png)
3. **Press "Calculate"**
   - ![image](https://user-images.githubusercontent.com/12401685/193466911-c1801b9a-5033-4675-8daf-5f32955eba26.png)

# Interpreting Results:
### Expected results:
![image](https://i.gyazo.com/b055ae011d83846370262de1a0dd18f9.png)

### Gained Results:
#### Maclaurin Series Estimation ("Truncated Maclaruin Series" in Expected Results section):
* ![image](https://i.gyazo.com/a0c666e23c31024e4b5097f626d550e0.png)

#### Rearranged Equation ("Reformatted Using Equation" in Expected Results section):
* ![image](https://user-images.githubusercontent.com/12401685/182916840-3761c7da-7709-4020-aea2-741234a5a83e.png)

#### Generated Circuit (under equations in the Expected Results section):
* This shows a generated NetworkX graph of a circuit diagram in which there are 2 inputs and 1 output for each gate (Orange) with constants and variables as inputs (Yellow). For example, gate G1 shows input X NAND 0.2 (which is 1/5 in the Expected Results section) and output to gate G2. Following that, gate G2 uses the output of G1 to AND it with 0.2498 (estimate of 1/4 in the Expected Results section). This process continues to get to the yellow output, f(x).

* **An important note** is that this diagram shows using an AND gate with 1, which is essentially wasteful in most cases. Therefore, this 10-gate circuit diagram is really 8 gates. This is to be fixed in a later version, but please be cautious for as long as this note stays.

![image](https://user-images.githubusercontent.com/12401685/193466926-4aaca125-1cd9-4ef8-844a-546540e7d714.png)