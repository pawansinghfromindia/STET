## Logic Gates

<details>
  <summary> <b> Logic Gates </b> </summary>

### Logic Gates

> Logic gates are **the basic building blocks of digital electronic circuits**. 

- [x] They perform logical operations on one or more binary inputs and produce a single binary output.

- [x] Logic gates operate on binary inputs(0 and 1) and produce a binary output. <br/>
      0 = Low / false / Off <br/>
      1 = High / true / On

- [x] Each gate performs a specific boolean function.
- [x] Built using electronic components like **diodes and transistors**.
- [x] Three basic gates: `AND`, `OR`, `NOT`
- [x] Derived Gates: `NAND`, `NOR`, `XOR`, `XNOR`
- [x] `NAND` and `NOR` are known as **universal gates**.

- [x] `XOR` is made from `AND`, `OR`, `NOT`: **A⊕B = (`NOT` A `AND` B) `OR` (A `AND` `NOT` B)**

- [x] `XOR` gate **detects inequality** and is used in adder, comparators and parity circuits.
- [x] The output of a gate depends on its input conditions.
- [x] Logoc gates are essential for constructing digital system and integrated circuits.


<a href="https://electronicsarea.com/logic-and-gate/" target="_blank"> Learn Here, Logic Gate & Digital Logic more topics </a>

---
### Types of Logic Gates

1. Basic Gates: `AND`, `OR`, `OR`
2. Universal Gates: `NAND`, `NOR`
3. Exclusive Gates: `XOR`, `XNOR`


<a href="https://scisim.org/sims/cs/logic_gates#and" target="_blank"> Visualize Logic Gate </a>

---
### Truth Table Boolean Expression of two inputs

|   |   | AND	| OR	| NAND	 | NOR	  | XOR	 | XNOR   |
|---|---|-----|-----|--------|--------|------|--------|
| A | B | A.B | A+B | (A.B)' | (A+B)' | A⊕B | (A⊕B)' | 
| 0 |	0	| 0	  | 0	  | 1	     | 1	    | 0	   | 1      |
| 0	| 1	| 0	  | 1	  | 1	     | 0	    | 1	   | 0      |
| 1	| 0	| 0	  | 1	  | 1	     | 0	    | 1	   | 0      |
| 1	| 1	| 1	  | 1	  | 0	     | 0	    | 0	   | 1      |


<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/13e78f97-9908-42af-aacc-8e91caef8d22" />


---  
</details>
<!---------------------------->


<details>
  <summary> <b> Types of Logic gates </b> </summary>

#### Basic Gates: `AND` Gate, `OR` Gate, `NOT` Gate

<details>
  <summary>  <b> AND Gate </b> </summary>

<br/>

> The `AND` gate **produces output 1 only when all inputs are 1.**

- [x] It will produce a high output when all the inputs are high otherwise output is low.

Boolean expression:  **`Y = A.B`** where `.` represents `AND` operation.

Truth table:
| A	| B	| Y = A.B |
|---|---|---------|
| 0	| 0	| 0       |
| 0	| 1	| 0       |
| 1	| 0	| 0       |
| 1	| 1	| 1       |

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/a2287990-419f-4807-8a65-4776d528cee5" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/e06f8745-a0e1-4b40-b4d4-2c030202a126" />
<br/>
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/491ef201-8b57-475b-aa57-4f6041d4af3d" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/3298505e-73fd-4602-9d78-a5eeb1c71e69" />


Example: A machine starts only when both switches are ON.

---  
</details>
<!---------------------------->

<details>
  <summary>  <b> OR Gate </b> </summary>

<br/>

> The `OR` gate **produces output 1 when at least one input is 1**.

Boolean expression: **`Y = A+B`**, where `+` represents `OR` operation.

Truth table:
| A	| B	| Y = A+B |
|---|---|---------|
| 0	| 0	| 0       |
| 0	| 1	| 1       |
| 1	| 0	| 1       |
| 1	| 1	| 1       |

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/e6e71f55-e95f-44d6-a93d-098faa1d6009" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/6d8286d2-00bf-46db-8c1c-c588f8c2b0e4" />


Example: An alarm activates if either of two sensors detects a problem.

---  
</details>
<!---------------------------->

<details>
  <summary> <b> NOT Gate </b> </summary>

<br/>

> It produces the complement of the input.

- [x] `NOT` gate is a **single-input gate**.

- [x] The NOT gate is also called an **Inverter**.

Boolean expression: **`Y = A'`** where `'` is complement

Truth table:
| A	| Y = A' |
|---|--------|
| 0	| 1      |
| 1	| 0      |

| Buffer                  | Inverter(NOT)            |
|-------------------------|--------------------------|
| Keep the input as it is | Invert the input         | 
| Input = 0 -> Output = 0 | Input = 0 -> Output = 1  |
| Input = 1 -> Output = 1 | Input = 1 -> Output = 0  | 
| <img width="250" height="100" alt="image" src="https://github.com/user-attachments/assets/4ea0cf67-32b3-4335-a798-653432fa5446" /> |<img width="250" height="100" alt="image" src="https://github.com/user-attachments/assets/6c953413-65fc-4ca8-b97e-a5e74d974bab" />|

<br/>
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/da756fe3-dee4-49bc-8825-702601bcd8af" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/9f2a117a-861e-4967-8785-57819be64089" />


Example:
```
Input = 0 -> Output = 1 
Input = 1 -> Output = 0 
```

  
---  
</details>
<!---------------------------->

#### Derive gates: `NAND`, `NOR`, `XOR`, `XNOR`

Universal Gates: `NAND`, `NOR`
 
<details>
  <summary> <b> NAND </b> </summary>

<br/>

> It produces the opposite output of an `AND` gate.

- [x] `NAND` means `NOT` + `AND`. So, `NAND` gate provide `AND` functions with inverted output.

- [x] `NAND` is also a **universal gate**. <br/>
It means we can construct `AND`, `OR` and `NOT` gates using only `NAND` gates.

Boolean expression: `Y = (A.B)'`

Truth table:
| A	| B	| A.B | Y = (A.B)' |
|---|---|-----|------------|
| 0	| 0	| 0   |  1         |
| 0	| 1	| 0   |  1         |
| 1	| 0	| 0   |  1         |
| 1	| 1	| 1   |  0         |

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/d7c166f4-e0e2-4303-b4a7-443b0d9fcd89" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/d91d96e3-e892-4bda-af9a-e3b45d238252" />
<br/>
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/134861b4-3772-4bf5-b14b-6eaf1e3af10d" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/be42bc51-3469-4bb3-a7b2-acb66c272fcb" />



---  
</details>
<!---------------------------->

<details>
  <summary> <b> NOR </b> </summary>

<br/>

> It **produces the opposite output of an `OR` gate** bcuz `NOR` gate is `OR` gate followed by `NOT` gate.

- [x] `NOR` means `NOT` + `OR`.

- [x] `NOR` is also a **universal gate**. <br/>
It means we can construct `AND`, `OR` and `NOT` gates using only `NOR` gates.

Boolean expression: **`Y = (A+B)'`**

Truth table
| A	| B	| A+B | Y = (A+B)' |
|---|---|-----|------------|
| 0	| 0	| 0   |  1         |
| 0	| 1	| 1   |  0         |
| 1	| 0	| 1   |  0         |
| 1	| 1	| 1   |  0         |


<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/8b6532aa-fce3-4dbe-a697-2f9fcd07625d" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/b627d549-d849-4887-92a2-2cc8a7893209" />
<br/>
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/7c00c5e9-27e5-404f-badf-f7b855eb4bc5" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/bad6daac-14f2-49e9-9701-198668ef0dd8" />


---  
</details>
<!---------------------------->

Exclusive Gates: `XOR`, `XNOR`

<details>
  <summary> <b> XOR (Exclusive OR) </b> </summary>

<br/>

> `XOR` **produces output 1 when the inputs are different**, produces output 0 when the inputs are same.

- [x] `XOR` is used to simulate real binary binary addition without carry.
- [x] `XOR` is known as an **inequality detector** bcuz it detects unequal inputs.
- [x] `XOR` is commonly used in adders, comparators and parity generators.
- [x] `XOR` is a derived gate, not a basic gate.

Boolean expression: **Y = A⊕B**

Equivalent expression: **Y = A'B + AB'**

Truth table:
| A	| B	| Y = A⊕B|
|---|---|---------|
| 0	| 0	| 0       |
| 0	| 1	| 1       |
| 1	| 0	| 1       |
| 1	| 1	| 0       |


<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/a876ba8e-1987-45ab-b579-79982bc3525d" />
<br/>
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/904446c1-55e5-4db6-b9fb-4718ccc207a9" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/a41e5b33-9510-4e2d-84fa-dece59b5a130" />


Applications of `XOR`:
- Half adder sum circuit
- Parity generation
- Binary comparison
- Data Encryption
- Error Detection and Correction
- Arithmetic Operations
- Digital Circuit Design

---  
</details>
<!---------------------------->

<details>
  <summary> <b> XNOR </b> </summary>

<br/>

> `XNOR` produces **output 1 when the inputs are the same**, and it produces **output 0 when the inputs are different**.

- [x] `XNOR` gate is formed by combining **`XOR` and `NOT`** gates.
- [x] It is the **complement of `XOR`**.
- [x] `XNOR` is known as **equality detector** gate due to its behaviour.
- [x] `XNOR` is widely used in comparators, error detection circuits and digital equality checks.
- [x] It is used in parity checkers, data comparators and digital communication system.
- [x] `XNOR` is a derive gate, not a basic gate.



Boolean expression: **Y = (A⊕B)'**

Equivalent expression: **Y = AB + A'B'**

Truth table:
| A	| B	| A⊕B | Y = (A⊕B)' |
|---|---|------|-------------|
| 0	| 0	| 0    |     1       |
| 0	| 1	| 1    |     0       |
| 1	| 0	| 1    |     0       |
| 1	| 1	| 0    |     1       |

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/de46c64e-30c7-4ecc-baf9-aabd71c82b6a" />
<br/>
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/4bc8dfef-ae8a-450a-b953-f1f6c4c52b94" />
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/cbf60ad1-0d54-431f-b3ee-9d2be5450fdd" />


Applications of `XNOR`:
- Equality comparator
- Digital comparison circuits


---  
</details>
<!---------------------------->

---  
</details>
<!---------------------------->




<details>
  <summary> <b> Properties of Logic Gates </b> </summary>

<br/>

> 1. **Basic Gates**: `AND`, `OR`, `NOT` <br/>

> 2. **Universal Gates**: `NAND`, `NOR` <br/>

> 3. **Exclusive Gates**: `XOR`, `XNOR`  <br/>

| Gate	 | Important property                  | Application                      |
|--------|-------------------------------------|----------------------------------|
| `AND`	 | Output 1 only for all 1 inputs      | Enable circuits, control logic   |
| `OR`	 | Output 0 only for all 0 inputs      | Alarm and condition circuits     |
| `NOT`	 | Inverts input                       | Inverter circuits                |
| `NAND` | Output 0 only when all inputs are 1 | Universal circuit implementation |
| `NOR`	 | Output 1 only when all inputs are 0 | Universal circuit implementation |
| `XOR`	 | Output 1 for odd number of 1s       | Adders, parity checking          |
| `XNOR` | Output 1 for even number of 1s      | Equality comparison              |

For multiple inputs,
- [x] `XOR` gives 1 when the number of 1s is odd;
- [x] `XNOR` gives 1 when it is even.

---  
</details>
<!---------------------------->

<details>
  <summary> <b> Universal Gates: NAND and NOR </b> </summary>


<details>
  <summary> NAND Gate </summary>

All basic logic gates - `NOT`, `AND`, `OR`, `NOR`, `XOR`, and `XNOR` can be built using only `NAND` gates, 
that's what make `NAND` gate a universal gate. ⁠

<a href="https://de-iitr.vlabs.ac.in/exp/realization-of-logic-functions/theory.html" target="_blank"> See here implementation</a>

| Gate	 | NAND Gates Needed | Construction                                                          |
|--------|-------------------|-----------------------------------------------------------------------|
| `NOT`	 | 1	               | Tie both inputs together: A′ = A↑A  where `↑ = NAND` means A NAND A   |
| `AND`	 | 2	               | NAND then invert: (A↑B)′    where `↑ = NAND`                          |
| `OR`	 | 3	               | Invert both inputs, then NAND: (A′↑B′) where `↑ = NAND`               |
| `NOR`	 | 4	               | Build OR with three NANDs, then add one as inverter                   |
| `XNOR` | 5	               | Build XOR with four NANDs, then add one as inverter                   |
| `XOR`	 | 4	               | Cross-fed 4-gate network sharing T<sub>1</sub> = A↑B where `↑ = NAND` |


The key identity is `A↑A` = `A′`, which enables every other construction via De Morgan's theorem. 

Note the duality with `NOR`: what is cheap in `NAND (AND = 2)` is expensive in `NOR (AND = 3)`, and vice versa.

Note: <br/>
> In the table above, `↑` is the standard logic symbol for the `NAND` operation: **A↑B ≡ A⋅B** <br/>
> It's the dual of `↓` (Peirce's arrow), which denotes `NOR`: **A↓B ≡ A+B** <br/>

> Both `↑` and `↓` were introduced by Charles Sanders Peirce and Alfred Tarski to give a single symbol for each universal gate, just as + and × do for OR and AND.

---
</details>


<details>
  <summary> NOR Gate </summary>

All basic logic gates can be built from NOR gates alone, making NOR a universal gate. 

<a href="https://de-iitr.vlabs.ac.in/exp/realization-of-logic-functions/theory.html" target="_blank"> See here implementation</a>

| Gate	 | `NOR` Gates Needed	| Construction                                                            |
|--------|--------------------|-------------------------------------------------------------------------|
| `NOT`	 | 1	                | Tie both inputs together: A′ =(A+A)′                                    |
| `OR`	 | 2	                | First NOR produces (A+B)′, second inverts it                            |
| `AND`	 | 3	                | Two NORs invert inputs, third NORs the results: (A NOR A) NOR (B NOR B) |
| `NAND` | 4	                | Build AND with three NORs, then add one as inverter                     |
| `XNOR` | 4	                | [A NOR (A NOR B)] NOR [B NOR (A NOR B)]                                 |
| `XOR`	 | 5	                | Invert XNOR output with one extra NOR gate                              |

The key identity is `A NOR A` = `A′`, which enables every other construction via De Morgan's theorem.

---
</details>

<img width="450" height="325" alt="image" src="https://github.com/user-attachments/assets/410adea4-2151-487d-b95e-6795634b8306" />


---  
</details>
<!---------------------------->

<details>
  <summary> <b> Quick recap and Quiz: Logic Gates </b> </summary>

<br/>

1. **Basic logic gates**: `AND`, `OR`, `NOT`.
2. `NOT` gate is also called an **inverter**.
3. `AND` is **used in half-adder carry generation**.
4. **Universal gates**: `NAND` and `NOR`.
5. `NAND` = Complement of `AND`.
6. `NAND` output is 0 only when all inputs are 1.
7. `NOR` = Complement of `OR`.
8. `NOR` output is 1 only when all inputs are 0.
9. `XOR` = 1 when inputs differ.
10. `XOR` gives 1 for an odd number of 1 inputs.
11. `XOR` is **used in half-adder sum generation**.
12. `XNOR` = 1 when inputs are equal.
13. `XNOR` is **used in equality comparison**.
14. `XNOR` gives 1 for an even number of 1 inputs.


Q1. Which of the following is a **universal logic gate**?
- [ ] A. `AND`
- [ ] B. `OR`
- [x] C. **`NAND`**
- [ ] D. `XOR`

> ***`NAND` is universal because any Boolean function can be implemented using only `NAND` gates. `NOR` is also universal***.


Q2. Which gate produces output 1 only when both inputs are 1?
- [ ] A. OR
- [x] B. **`AND`**
- [ ] C. XOR
- [ ] D. NOR

> ***`AND` produces 1 only for A=1 and B=1***.

Q3. The output of an **`XOR` gate is 1** when:
- [ ] A. Both inputs are 0
- [ ] B. Both inputs are 1
- [x] C. **Inputs are different**
- [ ] D. Inputs are equal

Q4. Which **gate is also known as an inverter**?
- [ ] A. AND
- [x] B. `NOT`
- [ ] C. NAND
- [ ] D. NOR

> ***`NOT` gate reverses the input: 0 becomes 1 and 1 becomes 0***.

Q5. What is the output of a **`NAND` gate** when A=1 and B=1?
- [x] A. **0**
- [ ] B. 1
- [ ] C. Undefined
- [ ] D. High impedance

> **`AND` output is 1 for 11, so `NAND` output is its complement, 0.**

Q6. Which **gate produces output 1 when both inputs are equal**?
- [ ] A. XOR
- [ ] B. OR
- [x] C. **`XNOR`**
- [ ] D. NAND

> **`XNOR` produces 1 for 00 and 11, meaning equal inputs.**

Q7. What is the **Boolean expression of a `NOR` gate**?
- [ ] A. A.B
- [ ] B. A+B
- [ ] C. (A.B)'
- [x] D. **(A+B)'**

> **`NOR` is the complement of OR: (A+B)'**.

Q8. Which logic gate is commonly used **to generate the Sum output of a half adder**?
- [ ] A. AND
- [ ] B. OR
- [x] C. **`XOR`**
- [ ] D. NOR

> **Half-adder Sum = A XOR B;** <br/>
> **Half-adder Carry = A AND B;** 


Q9. What is **the output of an `OR` gate when A=0 and B=1**?
- [ ] A. 0
- [x] B. **1**
- [ ] C. Undefined
- [ ] D. Depends on clock

> ***`OR` gives 1 when at least one input is 1.***

Q10. **For a 3-input `XOR` gate, the output is 1 when**:
- [ ] A. The number of 1 inputs is even
- [x] B. The number of 1 inputs is odd
- [ ] C. All inputs are 0
- [ ] D. All inputs are 1 only

> ***`XOR` across multiple inputs gives 1 when there is an odd number of 1s.*** <br/>
>  For 111, the output is also 1.

---  
</details>
<!---------------------------->



## Boolean Algebra

<details>
  <summary> <b> Boolean Algebra </b> </summary>

### Boolean Algebra

> Boolean algebra is **a mathematical tool used to represent and analyze logical operations**.

- [x] It deals with binary values: 0 and 1.
- [x] Follows specific laws and theorems e.g., **De Morgan Laws, Distributive, Commutative, etc**
- [x] Helps in **minimizing logic expression and optimizing circuit design**.
- [x] Essential for designing digital systems, including computers and control systems.

How boolean algebra works? <br/>
<a href="https://electronicsarea.com/boolean-algebra-introduction-rules/" target="_blank"> Read here </a>

---  
</details>
<!----------Boolean Algebra------------------>


<details>
  <summary> <b> Laws of Boolean Algebra </b> </summary>


### Laws of Boolean Algebra

1. **Communitive Law**:
-  𝐴+𝐵 = 𝐵+A
-  𝐴.𝐵 = 𝐵.A

---

2. **Associative Law**:
-  𝐴 + (𝐵+𝐶) = (𝐴+𝐵) + 𝐶
-  𝐴.(𝐵.𝐶) = (𝐴.𝐵).𝐶

---

3. **Distributive Law**: 
-  𝐴.(𝐵+𝐶) = 𝐴.𝐵 + 𝐴.𝐶
-  **A + BC = (A+B)(A+C)**  🎗️

Proof:
```
A + BC
= (A+B)(A+C)
= A.A + B.A + A.C + B.C
=  A  + AB  + AC  + BC
= A (1 + B + C)   + BC     <------ Point 
=    A . 1        + BC
=               A + BC 


Since in OR which is A + B, if any value is 1 then it will become 1.
Hence (1 + B + C) will give anyway 1.
So, A.1.
```

---

4. **Absorptive Law**: meaning a variable "absorbs" any compound term containing it.
-  𝐴 + 𝐴.𝐵 = 𝐴
-  𝐴.(𝐴+𝐵) = 𝐴

By definition of `AND` operation A⋅(A+B) will be true if A is true and at least one of the A or B is true. <br/>
Since A being true makes A+B true regardless of the B the result A⋅(A+B) is simply A.

- B + A.B = B
- B.(1+A) = B

Proof:
```
A + A.B
= A ( 1 + B) <--- 1 + anything is 1 in the case of OR(+)
= A ( 1 )
= A
---------------------
A.(A+B)
= here is A is true, regardless of B, A will be A
= A.A
= A
```

---

5. **Idempotence Law**
-  A+A = A
-  A.A = A

---

6. **Ivolutionary Law**
-  (A')' = A

---

**The basic `OR` relation are**:
- [x] 𝐴 + 0 = 𝐴
- [x] 𝐴 + 1 = 1
- [x] 𝐴 + 𝐴 = 𝐴
- [x] 𝐴 + 𝐴'= 1

---

**The basic `AND` relations are**:
- [x] 𝐴.0 = 0
- [x] 𝐴.1 = 𝐴
- [x] 𝐴.𝐴 = 𝐴
- [x] 𝐴.𝐴'= 0

---

**The Boolean Inequalities are**:
- [x] 𝐴(𝐴'+𝐵) = 𝐴.𝐵
- [x] **𝐴 + 𝐴'.𝐵 = 𝐴+𝐵**
- [x] 𝐴 + 𝐵.𝐶 = (𝐴+𝐵).(𝐴+𝐶)
- [x] (𝐴'+𝐵).(𝐴+𝐶) = 𝐴'.𝐶 + 𝐴.𝐵
- [x] (𝐴+𝐵).(𝐵+𝐶).(𝐶+𝐴) = 𝐴.𝐵 + 𝐵.𝐶 + 𝐶.𝐴
- [x] 𝐴'.𝐵.𝐶' + 𝐴'.𝐵.𝐶 + 𝐴.𝐵.𝐶' = 𝐵.(A'+C')

```
A + A'B
= (A+B)(A+C)     Accor to distributive A + BC = (A+B)(A+C)
= (A+A')(A+B)
=   1.(A+B)
= A+B
```

Summary:
| Law	              | Boolean expression |
|-------------------|--------------------|
| Identity	        | `A + 0 = A`        |
| Identity	        | `A.1 = A`          |
| Null	            | `A + 1 = 1`        |
| Null	            | `A.0 = 0`          |
| Complement	      | `A + A' = 1`       |
| Complement	      | `A.A' = 0`         |
| Idempotent	      | `A + A = A`        |
| Idempotent	      | `A.A = A`          |
| Double complement	| `(A')' = A`        |


Remember:
|  A + A'B = A+B          | Boolean Inequlity |
|-------------------------|-------------------|
| **(A+B)(A+C) = A + BC** | Distributive      |

---
</details>
<!---------------------------->

<details>
  <summary> <b> De Morgan's Theorems </b> </summary>

<br/>

**De Morgan's Theorems**
- [x] First theorem:  **`(A+B)' = A'.B'`**
- [x] Second theorem: **`(A.B)' = A'+ B'`**

> Break the bar, change the operator, complement each variable.

In general form: <br/>
(A1.A2.A3........An)' = A1' + A2' + A3' +.......+An' <br/>
(A1 + A2 + A3 +.....+ An)' = A1'.A2'.A3'......An' 

---  
</details>
<!---------------------------->


<details>
  <summary> <b> Consensus Theorem/ Redundancy Theorem </b> </summary>

<br/>

A variable is associated with some variable and its compliment is associated with some other variable and the third
term is formed by the leftover variables, then the term becomes redundant. <br/>

This theorem is used to eliiminate redundant term.

It is applicable only if a **Boolean function**:
1. Contains 3-variables.
2. Each variable used two times.
3. Only one variable is in complemented or uncomplemented form.

Then, the related terms to that complemented and uncomplemented variable is the answer.

```
Suppose we have 3 variables A, B and C.
One of variable of these 3 is in complement forma and that one variable is with other two variables.
e.g., AB + A'C

So, AB + A'C + BC
then BC is redundant term, we have to discard it.

So AB + A'C is the answer.
----------------------------
Similarly:
AB + B'C + AC => we can discard AC
AB + B'C
```

Consensus/Redundance theorem can be extended to any number of variable.

For example:
1. AB + A'B + BC = AB + A'B
2. (A+B) (B'+C)  (C+A) = (A+B) (B'+C) = AB' +BC

---
</details>


<details>
  <summary> <b> Duality Theorem </b> </summary>

<br/>

Dual of a Boolean expression is formed by:
- 1. Replacing AND(.) with OR(+) and vice-versa.
- 2. Replacing 0 with 1 and 1 with 0.
- 3. Keeping variables unchanged.

Represents the negative logic equivalent of the original expression.

Example:

**A'BC + AB'C + ABC' = (A'+B+C) (A+B'+C) (A+B+C')**

similar to De-morgan theorem just variable doesn't change.
```
    A'BC   +   AB'C   +   ABC'
= (A'.B.C) + (A.B'.C) + (A.B.C')
     | |   |   |  |   |   | |     (. -> + )
= (A'+B+C) . (A+B'+C) . (A+B+C')
```

Understand the difference between complement form and dual form:

Suppose we have a function  f =  A'BC + AB'C + ABC' <br/>
Complement form of is will be = (A+B'+C').(A'+B+C').(A'+B'+C) <br/>
Dual form for the function be = (A'+B+C).(A+B'+C).(A+B+C')

What is the dual of:
|    | Dual | is Self-Dual? |
|----|------|---------------|
| 0  | 1    | No            |
| 1  | 0    | No            |
| A  | A    | Yes           |
| A' | A    | Yes           |
| B  | B    | Yes           |
| B' | B'   | Yes           |
| AB | A+B  | No            |

---  
</details>
<!---------------------------->

<details>
  <summary> <b> Self Dual Theorem </b> </summary>

<br/>

> A function is self-dual if it is equal to its dual.

- [x] It is a neutral function: has equal number of **minterms and maxterms**.
- [x] No two mutually exclusive terms are present.
- [x] Complement of a self-dual function is also Self-dual.
- [x] Every self-dual is neutral, but not all neutral functions are self-dual.

Example: **f(A,B,C) = AB + BC + AC** 

It's dual = **(A+B)(B+C)(A+C) = f(A,B,C)**

Is it self dual? <br/>
 (A+B)(B+C)(A+C) <br/>
 When we muliply it result will be AB + BC + AC <br/>
 That's why Yes.


#### Important Points: BPSC/STET/LTS

1. Every self-dual function is dual but every neutral function is not self-dual.
2. Self-duality is closed under complement i.e., the complement of a self-dual function is also self-dual.
3. Total number of combinations with n variables: 2<sup>n</sup>
4. Total number of boolean function with n variables: 2<sup>2<sup>n</sup></sup>
5. Total number of self-dual with n variables: 2<sup>2<sup>n-1</sup></sup>



---

**Neutral Function**
> In neutral function, no. of 0s and 1s will be the same.

Is `OR` a neutral function? <br/>
No, bcuz in the output we have 0s = 1 and 1s = 3
| A | B | A+B |
|---|---|-----|
| 0 | 0 | 0   |
| 0 | 1 | 1   |
| 1 | 0 | 1   |
| 1 | 1 | 1   |

Is `XOR` a neutral function? <br/>
Yes, bcuz in the output we have 0s = 2 and 1s = 2
| A | B | XOR = A⊕B = A'B + AB'|
| 0 | 0 | 0          |
|---|---|------------|
| 0 | 1 | 1          |
| 1 | 0 | 1          |
| 1 | 1 | 0          |

Is `XNOR` a neutral function? <br/>
Yes, bcuz in the output we have 0s = 2 and 1s = 2
| A | B | XNOR = (A⊕B) = (A'B + AB')' = AB + A'B'|
|---|---|------------|
| 0 | 0 | 1          |
| 0 | 1 | 0          |
| 1 | 0 | 0          |
| 1 | 1 | 1          |

---  
</details>
<!---------------------------->


<details>
  <summary> <b> Complementry Theorem </b> </summary>

<br/>

For obtaining complement expression we have to
- [x] Change each OR(+) sign with AND(.) sign and vice-versa.
- [ ] Complement any '0' or '1' appearing in exprklession.
- [ ] Complement the individual literals/variables.

This process is essentially **based on De-Morgan's Theorems**.

Complementing a **sum of product(SOP)** yields a **product of sum(POS)** and vice-versa.

This complementry theorem is helpful in logic cricuit design for deriving the inverted logic.


Example:

The complement of the function **AB'C + A'BC' + AB'C' = (A'+B+C').(A+B'+C).(A'+B+C)** 

Don't confuse dual with complement like the dual of the same function **AB'C + A'BC' + AB'C' = (A+B'+C).(A'+B+C').(A+B'+C')**. You can see the difference in dual we only change the symbols not variables.

Complementry theorem is short is like below table:
|    |    |
|----|----|
| .  | +  |
| +  | .  |
| 0  | 1  |
| 1  | 0  |
| A  | A' |
| A' | A  |
| OR  | AND |
| SOP | POS | 

---  
</details>
<!---------------------------->



## Boolean Function and it's representation


<details>
  <summary> <b> Boolean function </b> </summary>

### Boolean function

> A Boolean Function is **a mathematical expression that represents the relationship between binary input variables and a binary output**.

- [x] Boolean functions use only two values (0 and 1) for each possible combination of input values. <br/>
0 = FALSE / LOW <br/>
1 = TRUE / HIGH
  
- [x] They are used to design and simplify digital circuits using logic gates.

- [x] Example:   **`F(A,B) = A.B + A'.B`**  <br/>
      where: A and B are input variables. <br/>
      F is the output. <br/>
      dot(.) represents `AND`. <br/>
      plus(+) represents `OR`. <br/>
      bar/complement(') represents `NOT`.

Simplifying: F = AB+A'B
```
F = AB+A'B
F = B(A+A')  <-- Taking B common
F = B        <-- Since A+A'= 1 
```
This means the entire circuit can be simplified to a direct connection from input B to output F.

As we know, Logic gates take input and give output similarly now we're going more complex by using multiple gates
we're going to create circuit which will be do the same, take inputs and give output, and that circuit here is represented with boolean function.

<img width="350" height="200" alt="image" src="https://github.com/user-attachments/assets/a3dddb67-4ca0-4d5d-a671-05d65060e256" />


Hypothetical Example: 3 inputs possible combinations and output: 
| A | B | C | Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |  
| 1 | 1 | 0 | 1 |  
| 1 | 1 | 1 | 1 |  

---
</details>


<details>
  <summary> <b> Basic Boolean Operations </b> </summary>

### Basic Boolean Operations

There are three fundamental Boolean operations.
| Operation	| Symbol | Boolean expression |
|-----------|--------|--------------------|
| `AND`	    | `.`	   | A.B                |
| `OR`	    | `+`	   | A+B                |
| `NOT`	    | `'`  	 | A'                 |

Truth table
|   |   | AND | OR  | NOT |
|---|---|-----|-----|-----|
| A	| B	| A.B | A+B | A'  |
| 0	| 0	| 0	  | 0	  | 1   |
| 0	| 1	| 0	  | 1	  | 1   |
| 1	| 0	| 0	  | 1	  | 0   |
| 1	| 1	| 1	  | 1	  | 0   |

Note: `NOT` depends only on A, so its result is repeated for each row.

---
</details>

<details>
  <summary> <b> Boolean Function and Truth Table </b> </summary>

### Boolean Function and Truth Table

A Boolean function can be represented using a truth table.

Example: `F(A,B) = A+B`
| A	| B	| F |
|---|---|---|
| 0	| 0	| 0 |
| 0	| 1	| 1 |
| 1	| 0	| 1 |
| 1	| 1	| 1 |

For n input variables, the truth table contains: 2<sup>n</sup>
| Number of inputs (n) | Number of rows 2<sup>n</sup> |
|------------------|----------------|
| 1	               | 2              |
| 2	               | 4              |
| 3	               | 8              |
| 4	               | 16             |
| 5	               | 32             |

> Three input variables always produce 8 possible input combinations.

---
</details>


<details>
  <summary> <b> Boolean Algebra Laws </b> </summary>

### Boolean Algebra Laws

These laws are used to simplify Boolean expressions.

| Identity Law |
|--------------|
| A + 0 = A    |
| A.1   = A    |

| Null or Domination Law |
|------------------------|
| A + 1 = A              |
| A.0   = 0              |

| Idempotent Law |
|----------------|
| A + A = A      |
| A.A   = A      |

| Complement Law |
|----------------|
| A + A' = 1     |
| A.A'   = 0     |

| Involution Law |
|----------------|
| (A')' = A      |

| Commutative Law |
|-----------------|
| A + B = B + A   |
|  A.B  = B.A     |

| Associative Law    |
|--------------------|
| (A+B)+C  = A+(B+C) |
| (A.B).C  = A.(B.C) |

| Distributive Law    |
|---------------------|
| A(B+C) = AB + AC    |
| A + BC = (A+B)(A+C) |

| Absorption Law |
|----------------|
| A + AB = A     |
| A(A+B) = A     |

---  
</details>
<!---------------------------->

<details>
  <summary> <b> De-Morgan's Theorem </b> </summary>

### De-Morgan's Theorem

**First theorem: `(A+B)' = A'.B'`** <br/>
The complement of OR is equal to the AND of individual complements.

**Second theorem: `(A.B)' = A'+B'`** <br/>
The complement of AND is equal to the OR of individual complements.

> **Break the bar, change the operator, complement every variable.**

Example: 

Simplify (A+B+C)' by applying De-Morgan theorem (A+B+C)' = A'.B'.C'


---  
</details>
<!---------------------------->

<details>
  <summary> <b> Minterms and Maxterms </b> </summary>

### Minterm

> A minterm is a **product (AND) term in which every variable appears exactly once**, either complemented or uncomplemented.

For two variables A and B:
| A	| B	| Minterm	     |   | Decimal index |
|---|---|--------------|---|---------------|
| 0	| 0	| A'.B' = A'B' | 0 |  m₀           |
| 0	| 1	| A'.B	= A'B  | 0 |  m₁           |
| 1	| 0	| A.B'	= AB'  | 0 |  m₂           |
| 1	| 1	| A.B	  = AB   | 1 |  m₃           |

Imp: A minterm produces output 1 for exactly one input combination.



---
### Maxterm

> A maxterm is a sum (OR) term in which every variable appears exactly once, either complemented or uncomplemented.

| A	| B	| Maxterm	|   | Decimal index |
|---|---|---------|---|---------------|
| 0	| 0	| A+B	    | 0 | M₀            |
| 0	| 1	| A+B'	  | 1 | M₁            |
| 1	| 0	| A'+B	  | 1 | M₂            |
| 1	| 1	| A'+B'	  | 1 | M₃            |

Imp: A maxterm produces output 0 for exactly one input combination.

---
### Minterm vs Maxterm

| Minterm	                               | Maxterm                                |
|----------------------------------------|----------------------------------------|
| `AND` operation	                       | `OR` operation                         |
| Product term	                         | Sum term                               |
| Output 1 for one combination           | Output 0 for one combination           |
| Lowercase m	                           | Uppercase M                            |
| Used in canonical SOP (sum of product) | Used in canonical POS (product of sum) |

Remember:
| Minterm = Product = AND = 1. |
|------------------------------|
| **Maxterm = Sum = OR = 0.**  |

---  
</details>
<!---------------------------->


<details>
  <summary> <b> SOP and POS Forms </b> </summary>


###  SOP - Sum of Products

> SOP means OR of multiple AND terms.

Example: 

| `F = A'B + AB'` |
|-----------------|

where:
- A'B is a product term.
- AB' is another product term.
- Both terms are added using `OR`.

This is also the `XOR` function.

Canonical SOP contains all variables in every product term.

It is represented using minterms:
| `F(A,B) = Σm(1,2)` |
|--------------------|

This means the function is 1 at minterm positions 1 and 2.

---
### POS - Product of Sums

> POS means AND of multiple OR terms.

Example:
| `F = (A+B)(A'+B')` |
|--------------------|

where:
- A+B is a sum term.
- A'+B' is another sum term.
- Both terms are multiplied using AND.
Canonical POS contains all variables in every sum term.

It is represented using maxterms:
| `F(A,B) = ∏M(0,3)` |
|--------------------|

This means the function is 0 at maxterm positions 0 and 3.


---
### SOP vs POS

| SOP	                            | POS                             |
|---------------------------------|---------------------------------|
| Sum of Products	                | Product of Sums                 |
| AND terms combined by OR	      | OR terms combined by AND        |
| Uses minterms in canonical form	| Uses maxterms in canonical form |
| Based on output 1 rows	        | Based on output 0 rows          |
| `Σm`                            | 	`∏M`                          |


---  
</details>
<!---------------------------->

<details>
  <summary> <b>  Canonical and Standard Forms </b> </summary>

### Canonical and Standard Forms

> A canonical form is a Boolean expression in which **every term contains every input variable exactly once**.

Two canonical forms:
1. Canonical SOP - Sum of Minterms.
2. Canonical POS - Product of Maxterms.

Example:
| F(A,B) = A + B |
|--------------|

This is a standard expression, but not canonical SOP because the individual terms do not contain both variables.

Canonical SOP:
| F = A'B + AB' + AB |
|--------------------|

Canonical POS:
| F = (A+B)(A+B') |
|-----------------|

#### Types of Boolean Function Representation

1. Canonical Form
- [x] Contains all variables in either complemented or uncomplemented form for each term.
- [x] Example: `F(A,B,C) = A'BC + ABC + A'BC'`

2. Minimal Form
- [x] The expression is simplified to use the least number of variables or literals.
- [x] Example: `F(A,B,C) = A + ABC + A'BC = A + BC`

#### Minterms and Maxterms

1. Minterm
- [x] A product(AND) term involving all variables, either in complemented or uncomplemented form, for which the function outputs is 1.
- [x] Each minterm corresponds to a unique combination of inputs

2. Maxterms
- [x] A sum(OR) term involving all variables, either in complemented or uncomplemented form, for which the function output is 0.
- [ ] Each maxterm correspond to a unique combination of inputs.

#### SOP and POS

1. SOP(Sum of product)
- [x] SOP expression consists of ORing multiple product terms(ANDed variables), where each product term is a minterm or implicant.
- [x] Example: `Y = A'BC + AB' + AC`
- [x] Also called as **Disjunctive Normal Form(DNF)**.
- [x] Used to represent functions where the output is 1.
- [x] SOP circuits are easy to implement with AND, OR, and NOT gates.

| A | B | C | Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |  
| 1 | 1 | 0 | 1 |  
| 1 | 1 | 1 | 1 |  
- [x] Notation for SOP:
  - `F(A,B,C) = Σm(3,5,6,7)`
  - `Y = m3 + m5 + m6 + m7`
  - `Y = A'BC + AB'C + ABC' + ABC`

2. POS(Product of sum)
- [x]  POS expression involves ANDing multiple sum terms(ORed variables), where each sum term is a maxterm.
- [x]  Example: Y = (A+B'+C)(BC'+D)
- [x]  Also called as **Conjunctive Normal Form(CNF)**
- [x]  Used to represent logical functions where the output is 0.
- [x]  Notation of POS

| A | B | C | Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |  
| 1 | 1 | 0 | 1 |  
| 1 | 1 | 1 | 1 |  
- [x]  For a truth table with 3 variables(A,B,C):
   - `F(A,B,C) = ∏M(0,1,2,4)`
   - The corresponding maxterms: `Y = (A+B+C)(A+B+C')(A+B'+C)(A'+B+C)`

---  
</details>
<!---------------------------->

<details>
  <summary> Calculating: Minterm, Maxterm, SOP, POS, Canonical form and simplified form </summary>

<br/>

When result comes 1, then that output corresponding inputs are called as minterms. <br/>
Here, for output 1, corresponding outputs are 1, 1. <br/> 
While writing minterms, 0 -> complement form and 1 as non-complement form. <br/>
So, 1 -> A, 1-> B Hence minterm = AB <br/>
In minterms we perfrom AND operations that why A.B=AB

Similary for this truth table, find the minterms:
| A | B | C | Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |  
| 1 | 1 | 0 | 1 |  
| 1 | 1 | 1 | 1 |  

- [x] Minterm ==> output=1(0->A'/B' and 1->A/B) AND operation: A'BC, AB'C, ABC', ABC
- [x] Maxterm ==> output=0(0->A/B and 1->A'/B') OR Operation: A+B+C, A+B+C', A+B'+C, A'+B+C

Write boolean function of it.
- When we write boolean function in terms of minterms that is known as SOP(Sum of Product).
- When we write boolean function in terms of maxterms that is known as POS(Product of sum).

Boolean Function: <br/>
SOP -> A'BC + AB'C + ABC' + ABC <br/>
POS -> (A+B+C).(A+B+C').(A+B'+C).(A'+B+C)

SOP = A'BC + AB'C + ABC' + ABC <br/>
    =  011 + 101  + 110  + 111 <br/>
    =   3  +  5   +  6   +  7  <br/>
    =  m3  + m5   + m6   + m7  <br/>
We can write it without looking at table, by looking at table also you will get the same. <br/>
So, we can write it as: <br/>    
SOP ->  m3 + m5 + m6 + m7 = `Σm(3,5,6,7)` <br/>
         

POS = (A+B+C).(A+B+C').(A+B'+C).(A'+B+C)   <br/>
    =   000  .  001   .  010   .  100      <br/>
    =   0    .   1    .   2    .  4        <br/>
    =  M0    .  M1    .  M2    . M4         <br/>
So, POS -> M0.M1.M2.M4 = `∏M(0,1,2,4)`

When SOP and POS are in its full form, then we call it as **Canonical Form**.<br/>
bcuz all the minterms and max terms are available there.

But we design any circuit, and if we use all the minterms in designing the circuits, circuit will be lengthy.
So, It's better to simplify it, if possible minize it, reduce the ABCs. <br/>
Like we have seen (A+B)(A+C) = A + BC 

let's simplify
```
  A'BC + AB'C + ABC' + ABC
= BC(A'+A) + AB'C + ABC'
= BC.1     + AB'C + ABC'
= BC + AB'C + ABC'
= BC + AB'C + ABC'
= (B + AB')C + ABC'
= (A+B)C + ABC'
= AC + BC + ABC'
= AC + B(C+AC')
= AC + B(A+C)
= AC + AB + BC
```

#### Convert SOP to POS

F(A,B,C) = AB'C + ABC' + A'B'C

AB'C = 101 -> 5 <br/>
ABC' = 110 -> 6 <br/>
A'B'C = 001 -> 1 <br/>

There are two ways:
1. Write down numbers, like make truth table and then write that' will be lengthy process <br/>
   AB'C = 101 -> 5 <br/>
   ABC' = 110 -> 6 <br/>
   A'B'C = 001 -> 1 <br/>

| A | B | C | Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |

2. `SOP = Σm(1,5,6)` then POS = `∏M(0,2,3,4,7)`
```
Σm(1,5,6)  
= 001, 101, 110  
= A'B'C + AB'C + ABC' 

∏M(0,2,3,4,7) 
= (000).(010).(011).(100).(111) 
= (A+B+C).(A+B'+C).(A+B'C').(A'+B+C).(A'+B'+C') 
```

#### Convert POS to SOP

POS = (A+B'+C').(A'+B+C').(A+B+C')

SOP = ?

```
POS = (A+B'+C').(A'+B+C').(A+B+C')
    =   011    .  101     . 001
    =   3      .   5      .  1
    = ∏M(1,3,5)

SOP = Σm(0,2,4,6,7)
    = 000 + 010 + 100 + 110 + 111
    = A'B'C' + A'BC' + AB'C' + ABC' + ABC
```

Tricky Convertion:

SOP = AB + BC + AC , Here SOP is not in fullform.
POS = ?

Here we don't have minterms/maxterms, now we have simplified terms:
```
SOP = AB + BC + AC
    = AB + C(1+A)
    = AB + AC
    = A(B+C)
```

We have different ways to convert this.

Method 1. Directly make truth table of simplified SOP

SOP = AB + BC + AC
| A | B | C | Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

```
if A=0, B=0, C=0 -> result=0 Then SOP is 0, that means that is POS = 0 
if A=0, B=0, C=1 -> result=0 Then SOP is 0, that means that is POS = 1 
if A=0, B=1, C=0 -> result=0 Then SOP is 0, that means that is POS = 2 
if A=0, B=1, C=1 -> result=1 Then SOP is 1, that means not POS         
if A=1, B=0, C=0 -> result=0 Then SOP is 0, that means that is POS = 4 
if A=1, B=0, C=1 -> result=1 Then SOP is 1, that means not POS         
if A=1, B=1, C=0 -> result=1 Then SOP is 1, that means not POS         
if A=1, B=1, C=1 -> result=1 Then SOP is 1, that means not POS         

POS = ∏M(0,1,2,4)         
POS = 000 001 010 100     
    = (A+B+C).(A+B+C').(A+B'+C).(A'+B+C)
```

Method 2. Convert that simplified SOP into canonical form.

SOP = AB + BC + AC

Try to make that SOP in the way where each variable has A,B,C
```
SOP = AB + BC + AC                              
    = AB.1 + 1.BC +A.1.C                        
    = AB(C+C') + (A+A')BC + A(B+B')C            
    = ABC + ABC' + ABC + A'BC + ABC + AB'C      
    = (ABC + ABC + ABC) + ABC' + A'BC + AB'C    
    = ABC + ABC' + A'BC + AB'C
    
SOP = ABC + ABC' + A'BC + AB'C                  
    = 111 + 110  + 011  + 101                   
    = 7     6      3      5                     
Since SOP  = Σm(3,5,6,7)                        
Hence, POS = ∏M(0,1,2,4)                           
           =   000 . 001 . 010. 100                
           =  (A+B+C).(A+B+C').(A+B'+C).(A'+B+C)    
```     

POS = (A+B)(B+C)(A+C), Convert to SOP.
```
POS = (A+B)(B+C)(A+C)
Since this POS is in simplified form bcuz each varibles doesn't have all three ABC.
So, We have to make it canonical form.
We can do that by two methods:
1. Through truth table
2. By canonical form

Let's do with making it in canonical form.

POS = (A+B)(B+C)(A+C)
    = (A+B+0)(0+B+C)(A+0+C)
                  [A.A' = 0]
    = (A+B + C.C') (A.A'+B+C) (A+ B.B'+C)
                  [Since A+BC = (A+B)(A+C) ]
    = [(A+B+C).(A+B+C')] [(B+C+A)(B+C+A')] [(A+C+B)(A+C+B')]
    = (A+B+C).(A+B+C')(A+B+C)(A'+B+C)(A+B+C)(A+B'+C)
                  [remove redundant A.A = A]
    = (A+B+C)(A'+B+C)(A+B'+C)(A+B+C')        <----- This is in canonical form

POS = (A+B+C)(A'+B+C)(A+B'+C)(A+B+C') 
                     POS [0->A, 1->A']
    =  000  .  100 . 010 . 001
    =  0    .   4  . 2   . 1
So,   POS = ∏M(0,1,2,4)  
Hence SOP = Σm(3,5,6,7)
          = 011 + 101 + 110 + 111
                    SOP [0=>A', 1->A]
          = A'BC + AB'C + ABC' + ABC
```

    
---
</details>
<!---------------------->

<details>
  <summary> <b> Conversion Between SOP and POS </b> </summary>

<br/>

Consider this truth table:
| A	| B	| F |
|---|---|---|
| 0	| 0	| 0 |
| 0	| 1	| 1 |
| 1	| 0	| 1 |
| 1	| 1	| 0 |

**Step 1: Identify rows with output 1**

Rows 1 and 2: <br/>
`F = Σm(1,2)` <br/>
F = A'B+AB'

**Step 2: Identify rows with output 0**

Rows 0 and 3: <br/>
`F = ∏M(0,3)`  <br/>
F = (A+B)(A'+B')

Both expressions represent the same Boolean function.

---  
</details>
<!---------------------------->

<details>
  <summary> Total number of (combinations/Boolean functions/Self-duals) </summary>

<br/>


**1. Total number of combinations with n variables**

| variable    | Boolean combinations                                          |     |               |
|-------------|---------------------------------------------------------------|-----|---------------|
| 1 variable  | F(A) = A, A'                                                  | 2   | 2<sup>1</sup> |
| 2 Varibales | F(A,B) = AB, A'B, AB', A'B'                                   | 4   | 2<sup>2</sup> |
| 3 variables | F(A,B,C) = ABC, A'BC, AB'C, ABC', AB'C', A'BC', A'B'C, A'B'C' | 8   | 2<sup>4</sup> |
|  __________ |     ______________________________________________________    | ___ | __            |
| n variables | F(A,B.C,.....,n) =                                            | ?   | 2<sup>n</sup> |

<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/3367e74b-38a6-4d11-8d0b-bd89fedfa8f9" />

**2. Total number of boolean functions with n variables**

| variable    | Boolean Functions                                             |     |               |
|-------------|---------------------------------------------------------------|-----|---------------|
| 1 variable  | F(A) = 0, 1, A, A'                                            | 4   | 2<sup>2<sup>1<sup></sup> |
| 2 Varibales | F(A,B) = 0, 1, A, A', B, B', A'B', A'B, AB', AB, A'+B', A'+B, A+B', A+B, A'B+AB', AB+A'B' | 16   | 2<sup>2<sup>2</sup> </sup> |
| 3 variables | F(A,B,C) = 0,1,AB, ABC, A'BC,..............................   | 256  | 2<sup>2<sup>3</sup> </sup>|
| 4 variables | F(A,B,C,D) = 0,1,AB, ABC, ABCD,...........................    | 65,536 | 2<sup>2<sup>4</sup> </sup>| | ___________ | _____________________________________________________         | ___  | ___ |
| n variables | F(A,B,C,D,....,n)                                             | ?    | 2<sup>2<sup>n</sup> </sup> |


```
1 variable -> F(A) => A, A', A.A'= 0, A+A' = 1
2 Variables -> A(A,B) 
 A.A', B.B', A+A', B+B'
 0      0    1      1
 0 and 1 covers all these 4
```

**3. Total number of self-dual with n variables**

We calculate dual of boolean functions. <br/>
Out of all boolean functions which are self dual.

| variable    | Boolean functions | Self-dual                          |     |            |
|-------------|-------------------|------------------------------------|-----|------------|
| 1 variable  | F(A) = 0,1,A,A'   |  A,A'                              | 2   | 2<sup>2<sup>1-1</sup> </sup>|
| 2 variables | F(A,B) = 0,1,A,A',B,B',AB, A'B,..........              | 4   | 2<sup>2<sup>2-1</sup> </sup>|
| 3 variables | F(A,B,C) = 0,1,A,A',B,B',C,C',..........               | 16  | 2<sup>2<sup>3-1</sup> </sup>|
| 4 variables | F(A,B,C,D) =..........                                 | 256 | 2<sup>2<sup>4-1</sup> </sup>|
| ___________ | ______________________                                 | __  | __ |
| n variables | F(A,B,C,D,....,n) = ..........                         |  ?  | 2<sup>2<sup>n-1</sup> </sup>|


```
1 variable -> Boolean function f(A)  = 0,  1,   A,    A'
              [Dual change AND <-> OR, 1<->0, don't change variable]
              
              Dual of that bool func = 1   0    A     A' 
              Is that self-dual?     = No  No   Yes, Yes

--------------------------------------------------------------
2 variables -> Bool func F(A,B) = 0, 1, A, A', B, B', AB, A'B,  AB',  A'B',.......
                                  |  |  |  |   |  |   |    |     |    |
          Dual of that bool func  1  0  A  A'  B  B'  A+B  A'+B A+B'  A'+B',........
                                  |  |  |  |   |  |    |    |    |
      Is these func self-dual?   No  No Yes Y  Y  Yes  No   No   No
      just 4 out of all 16 functions

2^(2^4-1)
2^(2^3)
2^8
=156
      
```


Important points for BPSC TRE:
> **Total number of combinations** with n variables: **2<sup>n</sup>** <br/>
> **Total number of boolean function** with n variables: **2<sup>2<sup>n</sup></sup>** <br/>
> **Total number of self-dual** with n variables: **2<sup>2<sup>n-1</sup> </sup>**

---
</details>

<details>
  <summary> Simplification of  Boolean expressions </summary>

<br/>

1. By using Boolean Laws and algebra, we simplify.
2. By using K-Map
3. By using Quine Mc-Cluskey or Tabulation Method

Example:
```
Given: (A + BC'+ ABC)'
     = [A + BC'+ ABC]'
     = [A(1+BC)+BC']'
                    [Since 1 + Anything = 1]
     = [A(1)+BC']'
     = [A+BC']'
     = A'.(B'+C)    <-- Ans
     = A'B' + A'C   <-- Ans
```
Example:
```
Given: A'B + ABC + A'C
     = B(A'+AC) + A'C
               [ A + BC = (A+B)(A+C) ]
     = B(A'+A)(A'+C) + A'C
     = B(1)(A'+C) + A'C
     = B(A'+C) + A'C
     = A'B + BC + A'C
     = A'(B+C) + BC   <--- Ans
-----------------------------------
     = A'B + ABC + A'C
     = A'(B+C) + ABC
       |   |      |
       B   C      A      [A + BC = (A+B)(A+C)]
     = (ABC + A')(ABC + B+C)
     = (A.BC + A') B(AC+1+C)
        | |    |      
        B C    A       [A + BC = (A+B)(A+C)]
     = (A'+B)(A'+BC) B(1)
     =        |  ||
              A  BC
     = (A'+B)(A'+B)(A'+C).B
     = (A'+B)(A'C)B
     = (A'+B)A'BC
     = A'A'BC + A'BC
     = A'BC + A'BC
     = BC(A'+A')
     = A'BC
```


</details>
<!---------------------------->




<details>
  <summary> <b> Karnaugh Map (K-Map) </b> </summary>

<br/>

A Karnaugh Map is a graphical technique used to simplify Boolean expressions.

It reduces the number of terms and variables in a Boolean expression.

| **2-variable K-map** | **3-variable K-map** | **4-variable K-map** |
|----------------------|----------------------|----------------------|
| <img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/3b130922-a40c-4e20-907e-1466d48e7297" /> |<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/d39b93e9-e0e3-45a6-bca3-fff89f6affb9" /> |<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/efbff5fa-3ef0-4c86-ac14-d3d5d4171d0d" /> |

---
**K-map grouping rules**
1. Group adjacent 1s for SOP simplification.
2. Group adjacent 0s for POS simplification.
3. Groups must contain powers of 2: 1, 2, 4, 8, 16.
4. Groups should be as large as possible.
5. Groups may overlap.
6. Edge cells are adjacent (wrap-around).
7. Diagonal cells are not adjacent.
8. Every required 1 (for SOP) or 0 (for POS) must be covered.

Example: 

`F(A,B) = Σm(1,3)` <br/>
Minterms: A'B + AB <br/>
Taking B common: B(A'+A) = B(1)
| F = B |
|-------|

---  
</details>
<!---------------------------->


<details>
  <summary> <b> Don't Care Conditions </b> </summary>

<br/>

Sometimes certain input combinations never occur or their output does not matter.

These are called don't care conditions, represented by: `d` or `X`

They can be treated as either 0 or 1 when they help simplify a K-map.

> ***Don't-care conditions are optional in grouping; use them only when they make simplification better***.

---  
</details>
<!---------------------------->

<details>
  <summary> <b> Boolean Function Applications </b> </summary>

<br/>

- Digital circuit design
- Logic gate implementation
- Arithmetic circuits
- Multiplexers and decoders
- Control systems
- Computer processors
- Circuit optimization
- Error detection and comparison circuits

---  
</details>
<!---------------------------->

<details>
  <summary> <b> Quick Recap and Quiz: Boolean Functions </b> </summary>

<br/>

| Topic	            | Remember                      |
|-------------------|-------------------------------|
| Boolean variables	| 0 and 1 (Boolean values 0, 1) |
| 3 input variables	| 8 truth-table rows. 2<sup>n</sup> where n=input variables |
| Minterm	          | Product term (AND)            |
| Maxterm	          | Sum term (OR)                 |
| Minterm output	  | 1 for one combination         |
| Maxterm output	  | 0 for one combination         |
| SOP	              | Sum of Products               |
| POS	              | Product of Sums               |
| Canonical SOP	    | Sum of minterms               |
| Canonical POS	    | Product of maxterms           |
| K-map	            | Boolean simplification        |
| K-map group sizes	| Powers of 2                   |
| Don't care        |	X or d                        |
| Universal gates	  | NAND and NOR                  |

Q1. **A Boolean function with 3 input variables has how many possible input combinations**?
- [ ] A. 4
- [ ] B. 6
- [x] C. **8**
- [ ] D. 16

> ***Number of input combinations = 2ⁿ***. For 3 variables, 2³ = 8.

Q2. **A minterm is a**:
- [ ] A. Sum term
- [x] B. **Product term**
- [ ] C. Complement term
- [ ] D. Division term

> ***A minterm is an AND/product term containing every variable exactly once***.

Q3. **A maxterm produces output 0 for**:
- [ ] A. Every input combination
- [x] B. **Exactly one input combination**
- [ ] C. No input combination
- [ ] D. Exactly two combinations

> ***A maxterm is an OR/sum term that becomes 0 for exactly one input combination***.

Q4. **Canonical SOP** is also known as:
- [ ] A. Product of Maxterms
- [x] B. **Sum of Minterms**
- [ ] C. Product of Minterms
- [ ] D. Sum of Maxterms

> ***Canonical SOP represents the function as a sum (OR) of minterms, corresponding to output-1 rows.***

Q5. **Canonical POS** is represented by:
- [ ] A. Σm
- [x] B. **ΠM**
- [ ] C. ΣM
- [ ] D. Πm

> ***Canonical POS is the product (AND) of maxterms, represented by ΠM***.

Q6. Which **grouping sizes are allowed in a Karnaugh Map**?
- [ ] A. 3, 5, 7
- [x] B. **1, 2, 4, 8, 16**
- [ ] C. 2, 3, 6, 9
- [ ] D. Only 2 and 4

> ***K-map groups must contain powers of 2: 1, 2, 4, 8, 16, and so on.***

Q7. In a **K-map, diagonal cells** are:
- [ ] A. Adjacent
- [ ] B. Always grouped
- [x] C. **Not adjacent**
- [ ] D. Always don't-care

> ***K-map adjacency is horizontal or vertical, including wrap-around edges. Diagonal cells are not adjacent***.

Q8. The **Boolean expression `A + AB` simplifies to**:
- [ ] A. AB
- [x] B. **`A`**
- [ ] C. B
- [ ] D. A+B

> ***Using absorption law: A + AB = A(1+B) = A***.

Q9. **Don't-care conditions in K-maps are represented by**:
- [ ] A. 1 only
- [ ] B. 0 only
- [x] C. **X**
- [ ] D. Z

> ***Don't-care terms are usually marked `X` or `d` and can be treated as 0 or 1 if useful***.

Q10. Which theorem states that `(A+B)' = A'.B'`?
- [ ] A. Associative law
- [ ] B. Distributive law
- [x] C. **De Morgan's theorem**
- [ ] D. Absorption law

> ***The first De Morgan's theorem says the complement of a sum equals the product of individual complements***.


---  
</details>
<!---------------------------->

## K-Map

<details>
  <summary> Karnaugh Map (K-Map) </summary>

<br/>

<a href="https://electronicsarea.com/karnaugh-map-kmap/" target="_blank"> Read K-Map in details </a>

**K-Map**
- [x] A graphical method to simplify Boolean expressions or design logic circuits from a truth table.
- [x] Represents information from truth tables, SOP or POS form in a structured visual format.
- [x] Commonly used for upto 6 variables(beyond that, it becomes complex)
- [x] An n-variable K-Map has 2<sup>n</sup> cells, each representing a minterm or maxterm.
- [x] Gray code is used to label rows and columns to ensure only one bit changes between adjacent cells.
- [x] Groups of 1s(SOP) or 0s(POS) are combined in power of 2 (1,2,4,8,16,.....) to minimize expressions.
- [x] Helps in identifying prime implicants and essential prime implicants easily.

**Two variables K-Map**
- [x] Four Cells
- [x] Four minterms (maxterms)
- [x] From SOP to POS, Sign and Complement of variable changes, remember that.

<img width="450" height="150" alt="image" src="https://github.com/user-attachments/assets/f2964ac9-7bfc-47d7-8389-028ac0838239" />


**Three variables K-Map**
- [x] Eight Cells
- [x] Eight minterms (maxterms)

<img width="450" height="150" alt="image" src="https://github.com/user-attachments/assets/eb6052cd-741a-4d8c-bed9-2c188eb75757" />

**Four variabls K-Map**
- [x] Sixteen cells
- [x] Sixteen minterms (maxterms)

<img width="450" height="150" alt="image" src="https://github.com/user-attachments/assets/7bdda96d-a44c-4369-bbd0-ab2e6c421401" />

> Don't get confuse, you can make the table vertically also but avoid that. <br/>
> Generally POS will be not asked, so focus more on SOP.


---
#### K-Map Simplification Rule

1. Plot 1s in K-map cells corresponding to minterms; place 0s elsewhere.
2. Identify and loop isolated 1s(not adjacent to any other 1).
3. Form pairs(2 cells of adjacent 1s where possible.
4. Form quad(4 cells) and octets(8 cells) using adjacent 1s - reuse 1s if needed.
5. Ensure all 1s covered using the fewest number of groups, always in power of 2.
6. Use wraping (K-Map edges are adjacent).
7. Generate product terms for each loop - omit the changing variables.
8. Final expression is the OR of all product terms.

---
#### Don't care condition

- [x] Some input combinations in digital circuits are never expected to occur.
- [x] For such combinations, output is not specified, and the designer is free to assign it as 0 or 1 to simplify the circuit.
- [x] These conditions are known as "**don't care**" condition, denoted by `d`/`x` in Karnaugh Maps.
- [x] In SOP form: Don't care values(d) can be grouped with 1s to form larger groups for simpler expressions.
- [x] In POS form: Don't care values can be grouped with 0s (maxterms) to minimize the expression. 
- [x] Examples:
   - SOP: `f(A,B,C,D) = Σm(1,3,7,11,15) + d(0,2,5)`
   - POS: `f(A,B,C,D) = ∏M(4,5,6,7,8,12).d(1,2,3,9,11,14)`

<details>
  <summary> Boolean function through K-Map </summary>

<br/>

Given `f(A,B) = Σm(0,2)`, make K-Map of it.


<img width="1475" height="457" alt="image" src="https://github.com/user-attachments/assets/542578a8-cac1-470c-b766-35566bd229af" />


Given `f(A,B) = Σm(0,2, 6, 4)`, make K-Map of it.

<img width="1415" height="631" alt="image" src="https://github.com/user-attachments/assets/75380595-de82-4115-9bae-add3bf4a05c5" />


Given `f(A,B) = Σm(1,3,7,11,15`, make K-Map of it.

<img width="1322" height="555" alt="image" src="https://github.com/user-attachments/assets/6748d827-772e-4853-8945-982400f5e6bd" />



`f(A,B,C,D) = Σm(1,3,7,11,15) + d(0,2,5)`

<img width="1042" height="582" alt="image" src="https://github.com/user-attachments/assets/1be665e1-cdb4-4b3d-91e0-487660f03eac" />

---
</details>

#### Implicants and Prime Implicants

**Implicant**
- [x] A product term (group of variables) for which the Boolean function is 1.

Minterms are the implicants in case of we're solving through SOP and Maxterms are the implicants in case of we're solving through POS.

Example: ABC' can be one implicant

**Prime Implicant**
- [x] A largest possible group of adjacent 1s in K-Map that can't be combined further.

**Essential Prime Implicant**
- [x] A prime implicant that covers at least one minterm not covered by any other prime implicant.


Prime implicants help reduce expressions in minimal SOP form.

Essential prime implicants are always included in final expression.

Remaining minterms are covered by selecting non-essential prime implicants as needed.

Que: For the given K-map, find implicants, Prime implicants and essential prime implicants.

<img width="740" height="292" alt="image" src="https://github.com/user-attachments/assets/3e6ec734-7af7-4a2e-b856-26c5516d6d97" />


<img width="1236" height="472" alt="image" src="https://github.com/user-attachments/assets/4601b3c0-1610-4b7c-bd60-9960dd288ddc" />


<img width="932" height="477" alt="image" src="https://github.com/user-attachments/assets/9d926c50-a389-4d30-af5d-65a8d64df60d" />



</details>
<!------------------->

