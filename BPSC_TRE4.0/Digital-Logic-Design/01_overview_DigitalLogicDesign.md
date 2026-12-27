# Digital Logic and Design

- Number Systems
- Boolean Algebra and Logic Gates
- Simplification of Boolean Functions
- Combinational Circuits
- Sequential Circuits
- Memory Circuits

<details>
  <summary> Digital Logic : Syllabus of TRE/STET </summary>

<br/>

Data and number systems; 
Binary, Octal and Hexa decimal representation and their conversions; 
BCD,ASCII, EBDIC, Gray codes and their conversions; 
Signed binary number representation with 1's and 2's complement methods, Binary arithmetic. 
Venn diagram, Boolean algebra; 
Various Logic gates-their truth tables and circuits;
Representation in SOP and POS forms; 
Minimization of logic expressions by algebraic method, Kmap method

Combinational circuits-Adder and Subtractor circuits; 
Applications and circuits of Encoder, Decoder, Comparator, Multiplexer, De-Multiplexer and Parity Generator. 
Memory Systems:RAM ,ROM, EPROM, EEROM, Design of combinational circuits-using ROM, Programming logic devices and 
gate arrays. (PLAs and PLDs)

Sequential Circuits-Basic memory element-S-R, J-K,D and T Flip Flops, various types of Registers and counters 
and their design, Irregular counter, State table and state transition diagram, sequential circuits design methodology.

Different types of A/D and D/A conversion techniques. Logic families TTL,ECL,MOS and CMOS, 
their operation and specifications.

</details>
<!-------------->

## Digital Logic and System


<details>
  <summary> <b> Digital Logic  and System </b> </summary>

### Introduction to digital Logic

> Digital Logic is **the study of electronic circuits that operate using discrete values, usually binary values**:
   -  [x] `0` = Low = Off = `False`
   -  [x] `1` = High = On = `True`
  
A digital circuit uses **logic gates** to perform operations on binary inputs.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/fb483469-202c-43c4-a2d1-ed323d1f1558" />


---
**Analog vs Digital Systems**
| Analog system	                          | Digital system            |
|-----------------------------------------|---------------------------|
| Continuous signals	                    | Discrete signals          |
| Infinite possible values within a range	| Usually 0 and 1           |
| More sensitive to noise	                | Better noise tolerance    |
| Example: traditional analog thermometer	| Example: digital computer |

> Computers are digital electronic devices because they process information in binary(0s and 1s) form.


---
</details>
<!------------------------------>

<details>
  <summary> <b> Number Systems </b> </summary>

<br/>

A number system **represents numbers using a set of symbols and a base (radix)**.

There are four important number systems:
| Number System  | Base    | Digits                 |
|----------------|---------|------------------------|
| Binary 2       | Base 2  | Digits: 0, 1           | 
| Octal 8        | Base 8  | Digits: 0 to 7         |
| Decimal 10     | Base 10 | Digits: 0 to 9         |
| Hexadecimal 16 | Base 16 | Digits: 0 to 9, A to F |

> Hexadecimal A = 10, B = 11, C = 12, D = 13, E = 14, F = 15.

**Binary, Octal and Hexadecimal relationship**
| Digit	              | Bits                                          |
|---------------------|-----------------------------------------------|
| 1 binary digit	    | 1 bit (a binary digit is a bit by definition) |
| 1 octal digit	      | 3 bits                                        |
| 1 decimal digit	    | 4 bits (in BCD encoding)                      |
| 1 hexadecimal digit	| 4 bits                                        |

Why 4 bits for decimal? <br/>⁠
A decimal digit has 10 possible values (0–9). ⁠ <br/>⁠ 
Since 2^3 = 8 < 10, three bits aren't enough.  <br/>⁠
You need [log2 10] = 4 bits, which can represent 16 values.


| Number    | Binary  | Octal  | Decimal | Hexadecimal |
|-----------|:-------:|:------:|:-------:|:-----------:|
| Zero      | 0       |   0    |  0      |   0         |
| One       | 1       |   1    |  1      |   1         |
| Two       | 10      |   2    |  2      |   2         |
| Three     | 11      |   3    |  3      |   3         |
| Four      | 100     |   4    |  4      |   4         |
| Five      | 101     |   5    |  5      |   5         |
| Six       | 110     |   6    |  6      |   6         |
| Seven     | 111     |   7    |  7      |   7         |
| Eight     | 1000    |   10   |  8      |   8         |
| Nine      | 1001    |   11   |  9      |   9         |
| Ten       | 1010    |   12   |  10     |   A         |
| Eleven    | 1011    |   13   |  11     |   B         |
| Twelve    | 1100    |   14   |  12     |   C         |
| Thirteen  | 1101    |   15   |  13     |   D         |
| Fourteen  | 1110    |   16   |  14     |   E         |
| Fifteen   | 1111    |   17   |  15     |   F         |
| Sixteen   | 10000   |   20   |  16     |   10        |
| Seventeen | 10001   |   21   |  17     |   11        |
| Eighteen  | 10010   |   24   |  18     |   12        |
| Nineteen  | 10011   |   21   |  19     |   13        |
| Twenty    | 10100   |   22   |  20     |   14        |

[**ConverterTool**](https://www.rapidtables.com/convert/number/octal-to-decimal.html)

Convert decimal 32 to hexadecimal.
```
 ...  16^3       16^2       16^1    16^0
      4096        256         16       1
                              1        0  <---- 16
                              1        1  <---- 17
                              1        2  <---- 18
                              1        3
                              1        A  <---- 26
                              1        B  <---- 27
                              1        F  <---- 31
                              2        0  <---- 32
So, 32 hexadecimal is 20.                              
```

Converting decimal 8 into octal:
```
-----      8^4   +  8^3   +  8^2  +  8^1  +  8^0 
          4096      512       64       8      1
           0         0        0        1      0   <------ 8    

                                       1      1   <------ 9
                                       1      2   <------ 10
                                       1      3   <------ 11
                                       1      4   <------ 12
                                       1      5   <------ 13
                                       1      6   <------ 14                                      
```

**Binary to Decimal** <br/>
Example: Convert (1011)2 into decimal.
```
= (1011)2
=  1(2^3) + 0(2^2) + 1(2^1) + 1(2^0)
=  1 x 8  + 0 x 4  + 1 x 2  + 1 x 1
=    8    +   0    +   2    +   1
=  11
```

**Decimal to Binary** <br/>
Example: Convert (13)10 into binary.

Divide repeatedly by 2 and read the remainders from bottom to top.
| Division | Remainder |
|----------|-----------|
| 13 ÷ 2	 | 1         |
| 6 ÷ 2	   | 0         | 
| 3 ÷ 2	   | 1         |
| 1 ÷ 2    | 1         |

| 1 1 0 1 |
|---------|

```
(13)10

...., 2^6    2^5     2^4    2^3     2^2     2^1     2^0
       64     32      16      8       4       2       1

       0     0        0       1       1      0        1

Hence, Binary of 13 is 0001101
```


---
</details>
<!------------------------------>

<details>
  <summary> <b> Binary Arithmetic </b> </summary>

<br/>

**Binary addition**
| A	| B	| Sum	| Carry |
|---|---|:---:|------:|
| 0	| 0	| 0	  | 0     |
| 0	| 1	| 1	  | 0     |
| 1	| 0	| 1	  | 0     |
| 1	| 1	| 0	  | 1     |

Remember: `1 + 1 = 10` in binary where (10)2 is nothing but 2.

**Binary subtraction**
| A	| B	| Difference | Borrow |
|---|---|:----------:|-------:|
| 0	| 0	| 0	         | 0      |
| 0	| 1	| 1	         | 1      |
| 1	| 0	| 1	         | 0      |
| 1	| 1	| 0	         | 0      |


**Complements**
- [x] **1's complement**: Change every 0 to 1 and every 1 to 0.
- [x] **2's complement**: Take 1's complement and add 1.

Example: 
```
    1010 
    0101  <---- 1's complement
      +1
    0110  <---- 2's complement
```
So, the 2's complement of `1010` is `0110`.

> Computers commonly use **2's complement to represent signed integers**.

--- 
</details>
<!----------------------------->

<details>
  <summary> <b> Logic Gates </b> </summary>

<br/>

> Logic gates are **the fundamental building blocks of digital circuits**.

**Basic logic gates**:
| Gate	| Boolean expression | Function                              |
|-------|--------------------|---------------------------------------|
| `AND`	|  `Y=A.B`	         | Output 1 only when all inputs are 1   |
| `OR`	|  `Y=A+B`	         | Output 1 when at least one input is 1 |
| `NOT`	|  `Y=A'`	           | Inverts the input                     |

---
**Universal gates**
> **`NAND` and `NOR` are called universal gates**

It is because any Boolean function can be implemented using only `NAND` gates or only `NOR` gates.

| Gate	 | Expression |                        |
|--------|------------|------------------------|
| `NAND` | `(A.B)'`   | `NAND` = `NOT` + `AND` |
| `NOR`	 | `(A+B)'`   | `NOR`  = `NOT` + `OR`  |

---
**Exclusive gates**
| Gate | Expression	    | Output 1 when        |
|------|----------------|----------------------|
| XOR	 |  `A ⊕ B` 	    | Inputs are different |
| XNOR |  `(A ⊕  B)'`	| Inputs are the same  |

---
**All gates summary with truth table**:

| i/p 1	| i/p 2 | AND	| OR	 | NAND	  | NOR	   | XOR	| XNOR    |
|-------|-------|:---:|:----:|:------:|:------:|:----:|:-------:|
| A     | B     | A.B | A+B  | (A.B)' | (A+B)' | A⊕B | (A⊕B)' |
| 0	    | 0	    | 0	  | 0	   | 1	    | 1	     | 0	  | 1       |
| 0	    | 1	    | 0	  | 1	   | 1	    | 0	     | 1	  | 0       |
| 1	    | 0	    | 0	  | 1	   | 1	    | 0	     | 1 	  | 0       |
| 1	    | 1	    | 1	  | 1	   | 0	    | 0	     | 0    |	1       |


Remember:
- [x] `AND`: All 1 required.
- [x] `OR`: Any 1 is enough.
- [x] `NOT`: Inverse the input, basically opposite.
- [x] `NAND`: Opposite of `AND`.
- [x] `NOR`: Opposite of `OR`.
- [x] `XOR`: Different inputs then 1.
- [x] `XNOR`: Same inputs then 1

--- 
</details>
<!----------------------------->

<details>
  <summary> <b> Boolean Algebra </b> </summary>

<br/>

> Boolean algebra is a mathematical system used to simplify logical expressions and digital circuits.

Important laws

| Law	              | Formula                 |
|-------------------|-------------------------|
| Identity laws     | `A + 0 = A`, `A.1 = A`  |
| Null laws         | `A + 1 = 1`, `A.0 = 0`  |
| Idempotent laws   | `A + A = A`, `A.A = A`  |
| Complement laws   | `A + A' = 1`, `A.A'=0`  |
| Involution laws   | `(A')' = A`             |
| Commutative laws  | `A + B = B + A`         |
| Associative laws  | `(A+B) + C = A + (B+C)` |
| Distributive laws | `A(B+C) = AB + AC`      |

#### De Morgan's Theorems

**1. First theorem**: `(A+B)' = A'.B'` <br/>
The complement of `OR`(+) is equal to `AND`(.) of the complements.


**2. Second theorem**: `(A.B)' = A' + B'` <br/>
The complement of `AND`(.) is equal to `OR`(+) of the complements.

> Break the bar `'`, change the operator.

--- 
</details>
<!----------------------------->

<details>
  <summary> <b> Combinational Circuits </b> </summary>

<br/>

A combinational circuit produces outputs based only on its present inputs.

Examples:
- [ ] Half Adder
- [ ] Full Adder
- [ ] Half Subtractor
- [ ] Full Subtractor
- [ ] Multiplexer
- [ ] Demultiplexer
- [ ] Encoder
- [ ] Decoder

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/4b017fb6-4f36-4225-b574-d6899aec1a6f" />


---
#### Half Adder

A half adder **adds two binary bits**: A, B.

Inputs: A, B
| A	| B	| Sum `S=A⊕B` | Carry `C=A.B` |
|---|---|:------------:|:-------------:|
| 0	| 0	| 0	           | 0             |
| 0	| 1	| 1	           | 0             |
| 1	| 0	| 1	           | 0             |
| 1	| 1	| 0	           | 1             |

---
#### Full Adder

A full adder **adds three bits**: A, B and Carry-in.

S = A ⊕ B ⊕ C-in <br/>
C-out = AB + BC-in + AC-in

> Imp: Two half adders and one `OR` gate can implement a full adder.

---
#### Multiplexer (MUX)

A multiplexer selects one input from multiple inputs and forwards it to a single output.
- [x] Also called a **data selector**.
- [x] `2^n` inputs require `n` select lines.
- [x] Example: 4:1 MUX requires 2 select lines.


---
#### Demultiplexer (DEMUX)

A demultiplexer sends one input to one of several outputs.
- [x] Also called a **data distributor**.
- 1:4 DEMUX requires 2 select lines.


---
#### Encoder and Decoder

| Encoder	                                   | Decoder                                          |
|--------------------------------------------|--------------------------------------------------|
| Converts `2^n` inputs into `n` output bits | Converts `n` input bits into up to `2^n` outputs |
| Example: 8-to-3	                           | Example: 3-to-8                                  |

--- 
</details>
<!----------------------------->

<details>
  <summary> <b> Sequential Circuits </b> </summary>

<br/>

Sequential circuits produce outputs based on present inputs and previous states.

They contain memory elements.

<img width="962" height="511" alt="image" src="https://github.com/user-attachments/assets/927b5555-383e-41f6-9fc2-786e1b0ab150" />


---
#### Flip-Flops

A flip-flop **stores one bit of information**.

| Flip-flop	| Main function         |
|-----------|-----------------------|
| SR	      | Set and Reset         |
| JK	      | Improved SR flip-flop |
| D	        | Data or Delay         |
| T	        | Toggle                |

Important facts:
- **SR flip-flop** has a forbidden condition in its basic active-high form.
- **JK flip-flop** eliminates the forbidden condition.
- **D flip-flop** stores the input value at the active clock edge.
- **T flip-flop** toggles its state when T = 1.


---
#### Registers

A register is **a group of flip-flops used to store binary data**.

Types:
- **SISO** - Serial In Serial Out
- **SIPO** - Serial In Parallel Out
- **PISO** - Parallel In Serial Out
- **PIPO** - Parallel In Parallel Out


---
#### Counters

A counter is **a sequential circuit used to count pulses**.

Types:
- Asynchronous (Ripple) counter
- Synchronous counter
- Up counter
- Down counter
- Up/Down counter
- Ring counter
- Johnson counter


--- 
</details>
<!----------------------------->


<details>
  <summary> <b> Other Important DLD Topics </b> </summary>

<br/>

| Topic	            | Key concept                               |
|-------------------|-------------------------------------------|
| K-map	            | Simplifies Boolean expressions            |
| **SOP**	          | Sum of Products                           |
| **POS**	          | Product of Sums                           |
| **Minterm**	      | Product term containing all variables     |
| **Maxterm**	      | Sum term containing all variables         |
| Propagation delay | Time taken for output to respond to input |
| Fan-in	          | Number of inputs a gate can accept        |
| Fan-out	          | Number of gate inputs driven by an output |
| **Clock**	        | Timing signal in sequential circuits      |
| **ADC**	          | Converts analog to digital                |
| **DAC**	          | Converts digital to analog                |

--- 
</details>
<!----------------------------->

<details>
  <summary> <b> Quick Recap and Quiz </b> </summary>

<br/>

1. Binary = Base 2; Octal = Base 8; Decimal = Base 10; Hexadecimal = Base 16.
2. **1's complement** = invert bits.
3. **2's complement** = 1's complement + 1.
4. `NAND` and `NOR` = Universal gates.
5. `XOR` = 1 when inputs differ.
6. `XNOR` = 1 when inputs are same.
7. De Morgan's theorem = Change `AND` to `OR` and `OR` to `AND` while complementing each variable.
8. **Half adder** = 2 inputs and 2 outputs.
9. **Full adder** = 3 inputs and 2 outputs.
10. **MUX**(Multiplexer) = Many inputs, one output.
11. **DEMUX**(Demultiplexer) = One input, many outputs.
12. **Flip-flop** = Stores one bit.
13. **D flip-flop** = Data storage.
14. **T flip-flop** = Toggle.
15. **K-map** = Boolean expression simplification.


Q1. Which of the following is **a universal logic gate**?
- [ ] A. `AND`
- [ ] B. `XOR`
- [x] C. `NAND`
- [ ] D. `NOT`

> `NOR` and `NAND` are universal gate because any Boolean function can be implemented using only `NAND` gates or only
> `NOR` gates.

Q2. What is the **2's complement of binary number 1010**?
- [ ] A. 0101
- [x] B. **0110**
- [ ] C. 1011
- [ ] D. 1101

> ***Invert 1010 to get 0101, then add 1 to obtain 0110.***

Q3. **Which gate produces output 1 when its two inputs are different**?
- [ ] A. `XNOR`
- [ ] B. `AND`
- [ ] C. `NOR`
- [x] D. **`XOR`**

> ***`XOR` produces 1 when inputs differ: 0,1 or 1,0.***

Q4. How many select lines are required for a 16:1 multiplexer?
- [ ] A. 2
- [ ] B. 3
- [x] C. **4**
- [ ] D. 8

> ***A `MUX` with 2ⁿ inputs requires n select lines. 16 = 2⁴, so 4 lines***.

Q5. Which flip-flop is also known as a **toggle flip-flop**?
- [ ] A. `SR`
- [ ] B. `D`
- [ ] C. `JK`
- [x] D. **`T`**

> ***The T flip-flop toggles its output state when T = 1***.

Q6. The output of a **half adder** consists of:
- [ ] A. Sum only
- [ ] B. Carry only
- [x] C. Sum and Carry
- [ ] D. Difference and Borrow

> ***A half adder has two outputs: `Sum = A XOR B` and `Carry = A AND B`***.

Q7. According to De Morgan's theorem, `(A + B)'` is equal to:
- [ ] A. `A' + B'`
- [x] B. **`A' . B'`**
- [ ] C. `A . B`
- [ ] D. `A + B`

> ***The complement of a sum equals the product of individual complements****.

Q8. Which circuit **converts binary information into one of several output lines**?
- [ ] A. Encoder
- [x] B. **Decoder**
- [ ] C. Multiplexer
- [ ] D. Half adder

> ***A decoder converts n input bits into up to `2ⁿ` output lines***.

Q9. A **flip-flop stores how many bits**?
- [x] A. **1 bit**
- [ ] B. 2 bits
- [ ] C. 4 bits
- [ ] D. 8 bits

> ***One flip-flop is a one-bit memory element***.

Q10. Which of the following is a **sequential circuit**?
- [ ] A. Half adder
- [ ] B. Full adder
- [ ] C. Multiplexer
- [x] D. **Counter**

> ***A counter stores its state and changes it with clock events, so it is sequential***.

--- 
</details>
<!----------------------------->
