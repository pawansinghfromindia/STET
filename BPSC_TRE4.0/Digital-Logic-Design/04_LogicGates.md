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

Boolean expression: Y = A⊕B

Equivalent expression: Y = A'B + AB'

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
  <summary> <b> Boolean Algebra Laws </b> </summary>

<br/>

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

**De Morgan's Theorems**
- [x] First theorem:  **`(A+B)' = A'.B'`**
- [x] Second theorem: **`(A.B)' = A'+B'`**

> Break the bar, change the operator, complement each variable.

Some useful laws:

**Communitive Law**:
- [x] 𝐴+𝐵 = 𝐵+A
- [x] 𝐴.𝐵 = 𝐵.A

**Associative Laws**:
- [x] 𝐴 + (𝐵+𝐶) = (𝐴+𝐵) + 𝐶
- [x] 𝐴.(𝐵.𝐶) = (𝐴.𝐵).𝐶

**Distributive Laws**: 
- [x] 𝐴.(𝐵+𝐶) = 𝐴.𝐵 + 𝐴.𝐶


**The basic `OR` relation are**:
- [x] 𝐴 + 0 = 𝐴
- [x] 𝐴 + 1 = 1
- [x] 𝐴 + 𝐴 = 𝐴
- [x] 𝐴 + 𝐴'= 1


**The basic `AND` relations are**:
- [x] 𝐴.0 = 0
- [x] 𝐴.1 = 𝐴
- [x] 𝐴.𝐴 = 𝐴
- [x] 𝐴.𝐴'= 0


**Absorptive Laws**:
- [x] 𝐴 + 𝐴.𝐵 = 𝐴
- [x] 𝐴.(𝐴+𝐵) = 𝐴


**The Boolean Inequalities are**:
- [x] 𝐴(𝐴'+𝐵) = 𝐴.𝐵
- [x] 𝐴 + 𝐴'.𝐵 = 𝐴+𝐵
- [x] 𝐴 + 𝐵.𝐶 = (𝐴+𝐵).(𝐴+𝐶)
- [x] (𝐴'+𝐵).(𝐴+𝐶) = 𝐴'.𝐶 + 𝐴.𝐵
- [x] (𝐴+𝐵).(𝐵+𝐶).(𝐶+𝐴) = 𝐴.𝐵 + 𝐵.𝐶 + 𝐶.𝐴
- [x] 𝐴'.𝐵.𝐶' + 𝐴'.𝐵.𝐶 + 𝐴.𝐵.𝐶' = 𝐵.(A'+C')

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





<details>
  <summary> <b> </b> </summary>

<br/>

---  
</details>
<!---------------------------->


<details>
  <summary> <b> </b> </summary>

<br/>

---  
</details>
<!---------------------------->

<details>
  <summary> <b> </b> </summary>

<br/>

---  
</details>
<!---------------------------->

<details>
  <summary> <b> </b> </summary>

<br/>

---  
</details>
<!---------------------------->
