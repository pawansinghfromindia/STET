
## Number System 


<details>
  <summary> 1. <b> Number System </b> </summary>

### Number System (  )<sub>x</sub>

> The Number System is **a method of representing numbers using a collection of digits or symbols**.

Example: 1, 2, 3, 20000, 00, 01, 10, 11, 26, 1F, etc

In computer science, number systems are important bcuz computers process and store data using binary numbers(0 and 1).

There are four major number systems:

|    | Number system   | Base (Radix) | Allowed digits |
|----|-----------------|--------------|:--------------:|
| 1. | **Binary**      | 2	          | 0,1            |
| 2. | **Octal**	     | 8	          | 0-7            |
| 3. | **Decimal**	   | 10	          | 0-9            |
| 4. | **Hexadecimal** | 16	          | 0-9, A-F       |

Imp: Base or radix (आधार, नींव) means the total number of distinct digits used in a number system.

| 5. | **Roman** | I, V, X, L, C, D, M |
|----|-----------|---------------------|

**Roman number system**: 
- [x] Symbols: I, V, X, L, C, D, M 
- [x] There is no symbol for zero. ⁠
- [x] Additive principle: Symbols are added left to right;
   - [ ] e.g., XXVII = 10 + 10 + 5 + 1 + 1 = 27. ⁠
- [x] Subtractive notation: A smaller symbol before a larger one subtracts its value, with only six valid pairs:
   - [ ] IV (4), IX (9), XL (40), XC (90), CD (400), CM (900).
- [x] Upper limit: The largest number in standard form is 3,999 (MMMCMXCIX);

<details>
  <summary> Examples of Roman number </summary>

|Roman |Decimal|  
|------|------|
| I    | 1    |
| II   | 2    |
| III  | 3    |
| IV   | 4    |
| V    | 5    |
| VI   | 6    |
| VII  | 7    |
| VIII | 8    |
| IX   | 9    |
| X    | 10   |
| XL   | 40   |
| L    | 50   |
| XC   | 90   |
| C    | 100  |
| CD   | 400  |
| D    | 500  |
| CM   | 900  |
| M    | 1000 |

</details>

---
</details>  
<!--------------------------->


<details>
  <summary> 2. <b> Decimal Number System </b> </summary>

### Decimal Number System ( )<sub>10</sub>

> The decimal number system is the number system we use in everyday life.

- [x] **Base = 10**
- [x] **Digits = 0 to 9** = 0,1,2,3,4,5,6,7,8,9
- [x] It uses positional notation.
- [x] Each decimal digit represents **4 binary bits**

Why decimal digits(0-9) take 4 bits? <br/>
Since 2³ = 8 (not enough for 10 digits) <br/>
but 2⁴ = 16 (covers all 10)


Example:  <br/>
&nbsp;  (352)<sub>10</sub> <br/>
= 3(10<sup>2</sup>) + 5(10<sup>1</sup>) + 2(10<sup>0</sup>) <br/>
= 300 + 50 + 2  <br/>
= 352

**Decimal place values**
| Position | 10<sup>4</sup> | 10<sup>3</sup> | 10<sup>2</sup> | 10<sup>1</sup> | 10<sup>0</sup> |
|----------|----------------|----------------|----------------|----------------|----------------|
| Value	   | 10000          | 1000	         | 100	          | 10	           |  1             |

[What is place value?](https://www.splashlearn.com/math-vocabulary/place-value/place-value)

<a href="https://www.splashlearn.com/math-vocabulary/place-value/place-value" target="_blank"> What is Place Value? </a>

---
</details>  
<!--------------------------->

<details>
  <summary> 3. <b> Binary Number System </b> </summary>

### Binary Number System ( )<sub>2</sub>

Binary is the fundamental number system used by computers.
- [x] Base = 2
- [x] Digits = 0 and 1
- [x] Each binary digit is called a bit.
- [x] 4 bits = 1 nibble.
- [x] 8 bits = 1 byte.

Example: Convert this binary number (1011)<sub>2</sub> into decimal.
```
1011
= 1(2^3) + 0(2^2) +  1(2^1) +  1(2^0)
=  1x8   +  0x4   +   1x2   +  1x2
=   8    +   0     +   2    +  1
=  11
```
The decimal of the binary number (1011)<sub>2</sub> is (11)<sub>10</sub>

**Binary place values**
| Position | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup> |
|----------|---------------|---------------|---------------|---------------|---------------|
| Value	   | 16	           | 8	           | 4	           | 2	           | 1             |

---
</details>  
<!--------------------------->

<details>
  <summary> 4. <b> Octal Number System </b> </summary>

###  Octal Number System ( )<sub>8</sub>
- [x] Base = 8
- [x] Digits = 0 to 7 = 0,1,2,3,4,5,6,7
- [x] Each octal digit represents **3 binary bits**.

Example: Convert this octal number (157)<sub>8</sub> into decimal
```
157
= 1(8^2)  + 5(8^1) +  7(8^0)
=  1x64   +  5x8   +  7x1
=   64    +   40   +   7
=   111
```
The decimal of the octal number (157)<sub>8</sub> is (111)<sub>10</sub>

**Octal place values**
| Position | 8<sup>4</sup> | 8<sup>3</sup> | 8<sup>2</sup> | 8<sup>1</sup> | 8<sup>0</sup> |
|----------|---------------|---------------|---------------|---------------|---------------|
| Value	   | 4096          | 512	         | 64	           | 8	           | 1             |

---
</details>  
<!--------------------------->

<details>
  <summary> 5. <b> Hexadecimal Number System </b> </summary>

### Hexadecimal Number System ( )<sub>16</sub>
- [x] Base = 16
- [x] Digits = 0-9 and A-F.
- [x] Each hexadecimal digit represents **4 binary bits**.
- [x] Frequently used in memory addresses, machine code and colour codes.

> Hexadecimal	= 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A=10, B=11, C=12, D=13, E=14, F=15 

Example: Convert the hexadecimal (2A)<sub>16</sub> to decimal.
```
(2A)16
= 2(16^1) + 10(16^0)
= 32 + 10
= 42
```
The decimal of the octal number (2A)<sub>16</sub> is (42)<sub>10</sub>

**Hexadecimal place values**
| Position | 16<sup>4</sup> | 16<sup>3</sup> | 16<sup>2</sup> | 16<sup>1</sup> | 16<sup>0</sup> |
|----------|----------------|----------------|----------------|----------------|----------------|
| Value	   | 65,536         | 4096           | 256	          | 16	           | 1              |

---
</details>  
<!--------------------------->

<details>
  <summary> 6. <b> Number System Conversion </b> </summary>

<br/>

1. Decimal to Binary/Octal/Hexadecimal/any other base like base-4, base-6.
2. Binary to Decimal/Octal/Hexadecimal/any other
3. Octal to Decimal/Binary/Hexadecimal/any other
4. Hexadecimal to Binary/Octal/Decimal/any other
5. Fraction (decimal point)


<details>
<summary>📄 View Conversion Document</summary>

![Page 1](assets/page-1.png)
![Page 2](assets/page-1.png)
![Page 3](assets/page-1.png)

</details>   

#### A. Binary to Decimal

Multiply each binary digit by its corresponding power of 2, starting from the right with 2<sup>0</sup>.

Example: Convert (1101)<sub>2</sub> to decimal.

|       |               |               |               |               |
|-------|---------------|---------------|---------------|---------------|
| Digit |      1        |    1          |     0         |     1         |
| Power | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup> |
| Value | 8	            | 4	            | 2	            | 1             |

| 8 + 4 + 0 + 1 =  13 |
|---------------------|

---
#### B. Decimal to Binary

Repeatedly divide the decimal number by 2 and write down the remainders.

Example: Convert (25)<sub>10</sub> to binary.
| Division | Quotient	| Remainder |
|----------|---------:|----------:|
| 25 ÷ 2	 | 12	      | 1         |
| 12 ÷ 2	 | 6	      | 0         |
| 6 ÷ 2	   | 3	      | 0         |
| 3 ÷ 2	   | 1	      | 1         |
| 1 ÷ 2	   | 0	      | 1         |

Read the remainders from bottom to top:
| (11001)<sub>2</sub> |
|---------------------|

---
#### C. Binary to Octal

Group binary digits into sets of 3 bits from the right.

Example: 
| (1101011)<sub>2</sub> |
|-----------------------|

Group: `001 101 011`

Convert each group:
| Binary | Octal |
|--------|-------|
| 001	   | 1     |
| 101	   | 5     |
| 011	   | 3     |

Answer:
| (153)<sub>8</sub> |
|-------------------|

---
#### D. Octal to Binary

Convert each octal digit into its 3-bit binary equivalent.

Example: (57)<sub>8</sub>
| 5 = 101  | 7 = 111  |
|----------|----------|

Answer:
| (101111)<sub>2</sub> |
|----------------------|

---
#### E. Binary to Hexadecimal

Group binary digits into sets of 4 bits from the right.

Example: (10110110)<sub>2</sub>

Grouping: `1011 0110`

| Binary | Hexadecimal |
|--------|-------------|
| 1011	 | B           |
| 0110	 | 6           |

Answer:
| (B6)<sub>16</sub> |
|-------------------|

---
#### F. Hexadecimal to Binary

Convert each hexadecimal digit into 4-bit binary.

Example: (3A)<sub>16</sub>
| 3 = 0011 | A = 1010 |
|----------|----------|

Answer:
| (00111010)<sub>2</sub> |
|------------------------|

---
#### Quick Conversion Summary

| Binary ↔ Octal       |
|------------------------|
| 3 bits = 1 octal digit |
| Group in sets of 3.    |

| Binary ↔ Hexadecimal       |
|------------------------------|
| 4 bits = 1 hexadecimal digit |
| Group in sets of 4.          |

---
</details>  
<!--------------------------->

<details>
  <summary> 7. <b> Binary Arithmetic </b> </summary>

<br/>

**Binary Addition**
| A	| B	| Sum | Carry |
|---|---|-----|-------|
| 0	| 0	| 0	  | 0     |
| 0	| 1	| 1	  | 0     |
| 1	| 0	| 1	  | 0     |
| 1	| 1	| 0	  | 1     |

Example:
```
   1010   <---- 10
 + 0011   <----  3
 -------
   1101   <---- 13
```

**Binary Subtraction**
| A	| B	| Difference | Borrow |
|---|---|------------|--------|
| 0	| 0	| 0	         | 0      |
| 0	| 1	| 1	         | 1      |
| 1	| 0	| 1	         | 0      |
| 1	| 1	| 0	         | 0      |

Example:
```
   1101    <---- 13
 - 0011    <----  3 
 -------
   1010    <---- 10
```

**Binary Multiplication**
| A	| B	| Product |
|---|---|---------|
| 0	| 0	| 0       |
| 0	| 1	| 0       |
| 1	| 0	| 0       |
| 1	| 1	| 1       |

Example: 101<sub>2</sub> x 10<sub>2</sub> = 1010<sub>2</sub> <br/>
That is 5 x 2 = 10.

<details>
<summary>📄 View Binary Arithmetic Document</summary>

![Page 1](assets/page-1.png)
![Page 2](assets/page-1.png)
![Page 3](assets/page-1.png)

</details>   

---
</details>  
<!--------------------------->

<details>
  <summary> 8. <b> Binary Number Representation </b> </summary>

<br/>

Binary Number Representation
```
1. Unsigned Number

2. Signed Magnitude
     - Signed Number
     - Complement form
           - 1's Complement
           - 2's Complement

```

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/676bfac7-3063-417c-a95f-5afe39a5328c" />


In 1's Complement, problem is +0 and -0 bit zero is not +ve/-ve, Zero should always +ve but we have still. <br/>
That's where 2's complement helps (1's + 1), Now we have only +ve Zero.


<details>
  <summary> B. <b> Signed and Unsigned Numbers </b> </summary>

### Unsigned representation

- [x] Represents only positive values.

- [x] All bits represent the magnitude of a number.

> For n bits: **Range = 0 to 2<sup>n</sup>-1**

Example: 

For 8 bits, the Range is: <br/>
= 0 to 2<sup>8</sup>-1  <br/>
= 0 to 256-1 = 0 to 255

18<sub>8</sub>10 = 10010<sub>2</sub>10

### Signed representation

- [x] Represents both positive and negative values.

- [x] In the commonly used 2's complement representation, the **most significant bit (MSB)** indicates the sign through the encoding.
    - [x] MSB = Sign bit = 0 -> Positive 
    - [x] MSB = Sign bit = 1 -> Negative 

> For n bits: **Range = -2<sup>n-1</sup> - 1 to +2<sup>n-1</sup> - 1**

Example: 
For 4 bits: -(2^3 - 1) to (2^n3 - 1) i.e., -7 to 7

4 bits mean we can represent 16 numbers. <br/> 
-7 to -0 and +0 to +7
```
-7, -6, -5, -4, -3, -2, -1, -0, +0, 1, 2, 3, 4, 5, 6, 7
```

For 8 bits: -127 to 127

8-bit sign magnitude:

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/ace8c058-029b-496f-93d3-317c2f0e43aa" />


Representation of 8-bits sign-magnitude number, the MSB is a sign bit and the remaining 7-bits represent the magnitude.

| Representation          | 8-bit range  |
|-------------------------|--------------|
| Unsigned	              | 0 to 255     |
| Signed                  | -127 to +127 |
| Signed (1's complement) | -127 to +127 |
| Signed (2's complement) | -128 to +127 |


#### Three Signed representation

1. Signed Magnitude representation
2. 1's Complement representation
3. 2's Complement representation

### Signed Number representation

- [x] In sign-magnitude representation, the **most signifcant bit(MSB) is used as the sign bit**.
- [x] MSB `'0'` means positive number and MSB `'1'` means negative number.
- [x] The remaining `n-1` bits represents the magnitude.
- [x] Using `n` bits, the range is **from -(2<sup>n-1</sup> -  1) to +(2<sup>n-1</sup> - 1)**
- [x] Two represenatation of Zero: +0 (000....0) and -0(100....0)

---
### 1's Complement

- [x] In 1's complement, negative numbers are represented by inverting all bits of the corresponding positive binary
      number. <br/>
      Means, Changing every bit like 0 to 1 and 1 to 0.
- [x] The range of 1's complement is as same as signed-magnitude: **from -(2<sup>n-1</sup> -  1) to +(2<sup>n-1</sup> - 1)**
- [x] 1's complement has also two representation for zero: +0 and -0

Example:
```
+24 = 00011000
-24 = 11100111  <---- 1's complement
```

<details>
  <summary> Subtraction using 1's complement </summary>

#### Subtraction using 1's complement

1. Convert both number to binary.
2. Take the 1's complement of the subtrahend(inverted all bits).
3. Add the minuend to the 1's complement of the subtrahend.
4. If there is a carry, add it to the least significant bit(end-around carry) and result will be +ve.
5. If no carry, take the 1's complement of the result and mark it negative.

We have 5(0101) and subtracting 2(0010) from it.
```
    Minuend       Subtrahend
    0 1 0 1    -   0 0 1 0

There is nothing called subtraction (-) 
What we do is adding 2(-ve signed) into 5 
Basically 5 + (-2)

    0 1 0 1  +  (-0 0 1 0)
    0 1 0 1  +    1 1 0 1   
        
        0 1 0 1
     +  1 1 0 1
     ------------
      1 0 0 1 0
      |
      carry = 1, if this is the case add the carry to LSB

      0 0 1 0
          + 1
    ----------
      0 0 1 1   <----- +3 which is correct 5 - 2
```
2(0010) - 5(0101)?
```
   0 0 1 0  - 0 1 0 1
   0 0 1 0  + (-0 1 0 1)
   0 0 1 0  +   1 0 1 0

   0 0 1 0
+  1 0 1 0
-----------
   1 1 0 0
 |
 No carry -> So do 1's complement of it, mark -ve as result

 1 1 0 0
 0 0 1 1  <--- 1's complement
               3 and It's -ve which is correct 2 - 5.            
```
Same thing happens in 2's complement subtraction just discard carry.


</details>


---
### 2's Complement

- [x] Positive numbers are the same as in sign-magnitude and 1's complement.
- [x] Negative numbers are represented differently.
- [ ] Ranges **from -(2<sup>n-1</sup>) to +(2<sup>n-1</sup> - 1)**.
- [x] To get -N (negative number)
1. Write the binary of +N (postive number)
2. Take its 1's complement
3. Add 1 to get the 2's complement

```
Given number: 1 0 1 1 0 1
            ---------------
              0 1 0 0 1 0  <---- 1's complement
                    +   1
            ----------------       
              0 1 0 0 1 1   <---- 2's complement

---------------------------------------------------
Given number:   1 0 0 0 1 0
              ---------------
                0 1 1 1 0 1  <--- 1's complement
                      +   1
              --------------
                0 1 1 1 1 0  <---- 2's complement
---------------------------------------------------
Given number:  1 1 0 0
             -----------
               0 0 1 1    <----- 1's complement
                   + 1
              ----------
               0 1 0 0    <------ 2's complement
```
- [x] Alternatively, until the first 1(right to left) encounter, keep all bits as it is same and after that invert
      the remaining bits on the left.

Example:
```
+25  = 00011001
-25  = 11100111
```
Trick: If LSB is 1 then keep that as it is and invert rest all bits, you will get the 2's complement directly.
```
    1 0 1 1 0 1
              |
    0 1 0 0 1 1 <---- 2's complement
--------------------------------------------
    1 0 0 0 1 0
            | |
    0 1 1 1 1 0  <---- 2's complement
--------------------------------------------
    1 1 0 0
      | | |
    0 1 0 0      <------ 2's complement
```

2's complement ranges **from -(2<sup>n-1</sup>) to +(2<sup>n-1</sup> - 1)** why? <br/>
Bcuz for 4-bits, -8 to -1 and 0 to +7
```
-8,-7,-6,-5,-4,-3,-2,-1, 0, 1, 2, 3, 4, 5, 6, 7
<---------------------><---------------------->
          8           +          8         = 16 as in 4-bits 
          
```


<details>
  <summary> Subtraction using 2's complement </summary>

<br/>

1. Convert both numbers to binary.
2. Take the 2's complement of the subtrahend.
3. Add it to the minuend.
4. If there is a carry, discard it - result is positive.
5. If there is no carry, take the 2's complement of the result - result is negative.


9(1001) - 5(0101)? = +4(0100)
```
   Minuend      Subtrahend
   1 0 0 1   -  0 1 0 1
   1 0 0 1   + (-0 1 0 1)
                 1 0 1 1  <--- 2's complement convert it into +ve

    1 0 0 1
 +  1 0 1 1
 ------------
  1 0 1 0 0
  |
  Carry = 1, discard carry, result is +ve
    0 1 0 0  <--- 4 and +ve which is correct 9 - 5
```
 5(0101) - 9(1001)? = - 4(0100)
```
    0 1 0 1   -  1 0 0 1
    0 1 0 1   +  (-1 0 0 1)
                  0 1 1 1  <-- 2's complement

   0 1 0 1 
+  0 1 1 1
-----------
   1 1 0 0
 |
 No carry, take 2's complement of it and mark result as -ve.

  1 1 0 0
  0 0 1 1
     +  1
----------
  0 1 0 0   <--- 4 and -ve
           which is -4 correct, 5 - 9
```

</details>


| Format	       | Range	Zeros                 |
|----------------|------------------------------|
| Sign-magnitude |	−7 to +7	two (0000, 1000)  | 
| 1's complement |	−7 to +7	two (0000, 1111)  |
| 2's complement |	−8 to +7	one (0000)        |

Two's complement wins in practice because it avoids the dual-zero problem and makes addition/subtraction hardware simpler.


</details>  
<!--------------------------->



<details>
  <summary> <b> Complements in Binary </b> </summary>

<br/>

Complements are used in digital computers **to represent negative numbers and perform subtraction**.

**1's Complement** <br/>
Change every 0 to 1 and every 1 to 0.

Example:
```
Original:       1010
1's complement: 0101
```

**2's Complement** <br/>
Add 1 to the 1's complement.

Example:
```
Original:       1010
1's complement: 0101
Add 1:          0001
--------------------
2's complement: 0110
```

Formula: **2's complement = 1's complement + 1**


| 1's complement                                  | 2's complement                        |
|-------------------------------------------------|---------------------------------------|
| Invert all bits                                 | Invert all bits and add 1             |
| 1's complement of 110010 is 001101              | 2's complement of 110010 is 001110    |
| Uses only NOT gates                             | Uses NOT gate + full adder            |
| Allows signed number but has ambiguous 0(+0/-0) | Best for signed numbers; unique 0(+0) |
| Two zeros: +0(00000) and -0(11111)              | only one zero: 00000                  |
| Ranges: -(2^n-1 - 1) to +(2^n-1 - 1)            | Ranges: -(2^n-1) to +(2^n-1 - 1)      |
| Requires end-round carry                        | No-end round carry                    |
| Arithmetic is more complex                      | Arithmetic is simpler                 |
| Sign extension is used                          | Signed extenstion is used             |

</details>  
<!--------------------------->


---
</details>
<!------Binary Number Representation------>

<details>
  <summary> <b> 9. BCD (Binary Coded Decimal) </b> </summary>

<br/>

BCD represents each decimal digit separately using 4 binary bits.

Example: Convert decimal 59 into BCD.
| Decimal digit	| BCD  |
|---------------|------|
| 5	            | 0101 |
| 9	            | 1001 |

Therefore: (59)<sub>10</sub> = (0101 1001)<sub>BCD</sub>

Imp: **BCD is different from ordinary binary representation**.
- Decimal (59)<sub>10</sub> in pure binary = `111011`  
- Decimal (59)<sub>10</sub> in BCD = `0101 1001` 
- (`111011`)<sub>10</sub> ≠ (`0101 1001`)<sub>BCD</sub>

---
</details>  
<!--------------------------->

<details>
  <summary> 10. <b> Other Codes: Gray Code </b> </summary>

| Code	    | Important feature                                        |
|-----------|----------------------------------------------------------|
| BCD	      | Each decimal digit represented by 4 bits                 |
| Excess-3  | Add 3 to each decimal digit, then encode in 4-bit binary |
| Gray Code	| Consecutive values differ by only one bit                |
| ASCII	    | Character encoding standard                              |
| Unicode	  | Universal character standard                             |

### Gray Code

Gray code is a binary numeral system in which two consecutive values differ by only one bit.

Example:
| Decimal | Binary | Gray code |
|---------|--------|-----------|
| 0	      | 000	   | 000       |
| 1	      | 001	   | 001       |
| 2	      | 010	   | 011       |
| 3	      | 011	   | 010       |
| 4	      | 100	   | 110       |

Binary to Gray
```
Step 1. Keep the first bit as it is.
Step 2. XOR of current bit and next bit. 
    011  <--- Binary
    010  <--- Gray
```
Gray to Binary
```
Step 1. Keep the first bit as it is.
Step 2. XOR of the resultant bit and next bit.
    110
    100
```

Application: Gray code is used in rotary encoders and situations where reducing errors during transitions is important.

---
</details>  
<!--------------------------->

<details>
  <summary> <b> Quick Recap and Quiz: Number System </b> </summary>

<br/>


1. Base of binary - 2
2. Base of octal - 8
3. Base of decimal - 10
4. Base of hexadecimal - 16
4. Binary digit(0,1)	- 1 Bit
5. 4 bits	= Nibble
6. 8 bits	= Byte
7. Octal digit equivalent	= 3 binary bits
8. Hexadecimal digit equivalent	= 4 binary bits
9. ASCII standard size =	7 bits
10. Extended ASCII size = 8 bits
11. BCD digit size =	4 bits
12. Gray code property = One-bit change between consecutive values
13. Common signed integer representation	= 2's complement
14. Hexadecimal `A`	Decimal 10
15. Hexadecimal `F`	Decimal 15

---

Q1. What is **the decimal equivalent of binary number (1011)₂**?
- [ ] A. 9
- [ ] B. 10
- [x] C. **11**
- [ ] D. 12

> **1011₂ = 1×8 + 0×4 + 1×2 + 1×1 = 11**.

Q2. What is **the binary equivalent of decimal number (25)₁₀**?
- [x] A. **11001**
- [ ] B. 10101
- [ ] C. 11100
- [ ] D. 10011

> ***25 ÷ 2 gives remainders 1,0,0,1,1. Reading bottom to top gives 11001₂**.

Q3. The **base of the hexadecimal number system is**:
- [ ] A. 2
- [ ] B. 8
- [ ] C. 10
- [x] D. **16**

> **Hexadecimal uses 16 symbols: 0-9 and A-F**.

Q4. **One hexadecimal digit is equivalent to how many binary bits**?
- [ ] A. 2
- [ ] B. 3
- [x] C. **4**
- [ ] D. 8

> **16 = 2⁴, so one hexadecimal digit represents four binary bits**.

Q5. What is **the octal equivalent of (111101)₂**?
- [ ] A. 65
- [x] B. **75**
- [ ] C. 71
- [ ] D. 73

> **Group into 3 bits: `111 101`. These equal 7 and 5, so answer is (75)₈**.

Q6. What is **the 2's complement of 0101**?
- [ ] A. 1010
- [x] B. **1011**
- [ ] C. 1100
- [ ] D. 0110

> **Invert 0101 to get 1010; add 1 to get 1011**.

Q7. What is **the decimal value of hexadecimal (2F)₁₆**?
- [ ] A. 45
- [ ] B. 46
- [x] C. **47**
- [ ] D. 48

> **2×16 + 15 = 32 + 15 = 47**.

Q8. **How many bits are required to represent one BCD digit**?
- [ ] A. 2
- [ ] B. 3
- [x] C. **4**
- [ ] D. 8

> **Each decimal digit from 0 to 9 is represented using 4 bits in standard 8421 BCD**.

Q9. Which code **ensures that consecutive numbers differ by only one bit**?
- [ ] A. ASCII
- [ ] B. BCD
- [x] C. **Gray Code**
- [ ] D. EBCDIC

> **Gray code changes only one bit between consecutive code values**.

Q10. What is **the range of an 8-bit signed integer in 2's complement**?
- [ ] A. 0 to 255
- [ ] B. -127 to +127
- [x] C. **-128 to +127**
- [ ] D. -255 to +255

> **For n=8, the range is -2⁷ to 2⁷-1, i.e. −128 to +127**.

---
</details>  
<!--------------------------->

<!------ NUMBER System ------------>

## Binary Code

<details>
  <summary> <b> Binary Codes </b> </summary>

<br/>

> **Encoding is the representation of numbers of letters using a specific group of symbols. This group of symbols is
called as Code**.

Digital data is represented, stored and transmitted as a group of bits.

> A group of bits used to represent data is known as a **Binary code**

Number 9:
| 1 | 0 | 0 | 1 |
|---|---|---|---|

Inside Number system also, we use different-2 code like weighted code, Non-weighted code.

**BCD Code** <br/>
Binary-Coded Decimal is a system where each decimal digit (0-9) is encoded as a **4-bit binary group**, <br/>
most commonly using the 8421 weighting scheme. 

Benefit: You just need to remember 0-9, rest everything you can write, there 10,11,12,13,... are discarded. 

In BCD, every number is represented in 4bits, but when it comes to ten, i.e., 10 which has 1, 0 that's why discared in BCD.

| 0,    | 1,    | 2,    | 3,    | 4,    | 5, 6, 7, | 8,    | 9,    | ~~10~~,     |~~11~~       |
|-------|-------|-------|-------|-------|----------|-------|-------|-------------|-------------|
| 0000, | 0001, | 0010, | 0011, | 0100, |.........,| 1000, | 1001, |  ~~1010~~   | ~~1011~~    |    
| 0000, | 0001, | 0010, | 0011, | 0100, |.........,| 1000, | 1001, | 0001,0000   | 0001,0001   |    
| 4bits | 4bits | 4bits | 4bits | 4bits |.........,| 4bits | 4bits | takes 8bits | takes 8bits |


Problem: if num is big converting in binary is tough, while BCD is easy but the problem is in BCD number of bits will
be more than binary code.

So, we also have to see easy as well as when transmit the data, bits will be less so that data transmission is also
efficient.


---
</details>
<!--------------------------->

<details>
  <summary> <b> Classification of Binary Code </b> </summary>

Binary Codes
```
1. Weighted: Need weight to represent
          BCD ( 0, 9)
          BCD 8421 ( 0, 15)
          2 4 2 1
          5 4 2 1

2. Non-weighted: No need of weight to represent
          XS-3 (Excess-3 Code) also known as Self-complementing code
          Gray-Code also known as self-reflecting code

3. Sequential: in a sequence 
          BCD 8421
          XS-3
         
4. Cyclic: 
          Gray-Code
          
5. Self Complementing: find the complement of its own
          2 4 2 1
          8 4  -2 -1
          XS-3

6. Error Detecting and Error Correction
         ParityBit, CheckSum, CRC
         Hamming Code

7. Alpha-numeric
         ASCII
         EBCDIC
```
| 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup> |
|---------------|---------------|---------------|---------------|
| 8             |     4         |     2         |    1          |

If in 8421 code, something is written as `1010` that means 10. (1x8 + 0x4 + 1x2 + 0x1)

Similiarly if in 2421 code, something is written as `1000` that means 2. (1x2 + 0x4 + 0x2 + 0x1) <br/>
At the same time, something is written as `0010` is also 2. (0x2 + 0x4 + 1x2 + 0x1)

In 5421, something is written as `1111` is 12. (1x5 + 1x4 + 1x2 + 1x1) 

XS-3 means +3 i.e., `11`. So XS-3 of `0011` is `0110`<br/>
Also known as self-complementing code.

Gray-code, First bit as it is and XOR or two consquetive bits like the gray code of `100` is `110` <br/>
Also known as self-reflecting code.

Self-complementing code:
```
6 and 9:
0110
1001

1 and 8:
0001
1000

0 and 15:
0000
1111
```

---
</details>
<!--------------------------->

<details>
  <summary> 1. <b> Weighted Code </b> </summary>


### Weighted Code

- [x] In weighted code, **each bit position is assigned a weight**.

- [x] The decimal value equals to **the sum of weight of all bits set to 1**.

- [x] if **W<sub>4</sub>X<sub>4</sub> + W<sub>3</sub>X<sub>3</sub> + W<sub>2</sub>X<sub>2</sub> + W<sub>1</sub>1<sub>4</sub> 
= N**, then  X<sub>4</sub>X<sub>3</sub>X<sub>2</sub>X<sub>1</sub> is the binary code for decimal N.

- [x] Examples includes: `8421`, `2421`, `7421`, `5421`, `4221`, `5221`, `3221`.
 
- [x] Applications of weighted code:
1. Arithmetic operations
2. Input/Output in digital systems
3. Decimal representation in calculator, voltmeter, etc
- Like where we need the values of 0-9 why to use bigger ranges system.

### Types of Weighted Code: 

<details>
  <summary> 1. <b> BCD </b> </summary>

#### BCD = Binary Coded Decimal

- [x] BCD represents **decimal digits using binary codes**.

- [x] **Each digit from 0 to 9 is represented by a 4-bit binary number.**

- [x] (10)<sub>10</sub> = (0001 0000)<sub>BCD</sub>

---
</details>

<details>
  <summary> 2. <b> BCD 8421 </b> </summary>

#### Binary Coded Decimal - BCD (8421)

- [x] BCD represents **decimal digits using binary codes**.

- [x] **Each digit from 0 to 9 is represented by a 4-bit binary number.**

- [x] A BCD code representing numbers > 9 is called **Packed BCD** <br/> (12)<sub>10</sub> = (0001 0010)<sub>BCD</sub>
   <br/> 10, 11, 12, 13, 14, 15 all comes under packed BCD, that's why when we do ADD/SUB of BCD num we do add +6 

- [x] Common **BCD codes**: `8421`, `2421`, `3321`, `4221`, `5221`, `5311`, `5421`

- [x] **`8421` is most widely used BCD Code**.

- [x] Conversion to BCD can be done using the **Shift ADD-3'** or simpley one digit in 4 bits methods.

- [x] **BCD is a sequential code** - each next code is one binary mumber higher.

| Decimal Digit | Binary Code |      |         |
|---------------|---------|----------|---------|
|               | 8 4 2 1 |  4 2 2 1 | 5 4 2 1 |
|_______________|_________|__________|_________|
| 0             | 0 0 0 0 |  0 0 0 0 | 0 0 0 0 |
| 1             | 0 0 0 1 |  0 0 0 1 | 0 0 0 1 |
| 2             | 0 0 1 0 |  0 0 1 0 | 0 0 1 0 |
| 3             | 0 0 1 1 |  0 0 1 1 | 0 0 1 1 |
| 4             | 0 1 0 0 |  1 0 0 0 | 0 1 0 0 |
| 5             | 0 1 0 1 |  1 0 0 1 | 1 0 0 0 |
| 6             | 0 1 1 0 |  1 1 0 0 | 1 0 0 1 |
| 7             | 0 1 1 1 |  1 1 0 1 | 1 0 1 0 |
| 8             | 1 0 0 0 |  1 1 1 0 | 1 0 1 1 |
| 9             | 1 0 0 1 |  1 1 1 1 | 1 1 0 0 |

**Conversion of Decimal to BCD**
- [x] Convert each decimal digits separately to a 4-bit binary number.
- [x] Example: <br/> 
(49)<sub>10</sub> = (0100 1001)<sub>BCD</sub> <br/>
(59)<sub>10</sub> = (0101 1001)<sub>BCD</sub> <br/> 
(248)<sub>10</sub> = (0010 0100 1000)<sub>BCD</sub> <br/> 

**Conversion of BCD to Decimal**
- [x] Group the BCD number into 4-bit segments
- [x] Convert each 4-bit group to its decimal equivalent.
- [x] Example: <br/> 
(1001 1101 0110 1001)<sub>BCD</sub> = (9 ~~13~~ 6 9)<sub>10</sub> <br/>
13(`1101`) is not in range of BCD so add +6 (`110`) then `1101 + 110` = `10011` <br/>
(1001 1001 0110 1001)<sub>BCD</sub> = (9969)<sub>10</sub> <br/>


<details>
  <summary> BCD Addition </summary>

<br/>

Perform Binary Addition and apply corrections based on the result: 

**Case 1: If `sum <= 9` and no carry, the result is valid**. <br/>
Example: 
```
0100 + 0101 = 1001
```

**Case 2: if `sum <= 9`  but there is carry, result is invalid. Add 6(110) to correct**. <br/>
Example: 
```
1001 + 1001 = 10010        

   1001
+  1001
---------
  10010  <------ INCORRECT 
---------

1001 + 1001 = 10010 + 110 = 11000 

   1001
+  1001
---------
  10010 
+   110 
---------
   11000  <------ INCORRECT 
```

**Case 3: If `sum > 9` and no carry, the result is invalid. Add 6(110) to correct.** <br/>
Example:
```
1001 + 0101 = 1110

  1001
+ 0101
---------
  1110   <----- INCORRECT

1001 + 0101 + 0110 = 10100

  1001
+ 0101
---------
  1110   
+ 0110   
---------
  10100 <----- CORRECT
  
```


<img width="1147" height="445" alt="image" src="https://github.com/user-attachments/assets/a4764e7f-ffb8-4dc3-896a-46da7038002f" />

Case 1: <br/>
4 + 5 = 9 i.e., (`1001`) BCD <br/>
0100 + 0101 = 1001 <br/>
if result <= 9 and No Carry <br/>
then Valid, It is BCD <br/>

Case 2: <br/>
6 + 5 = 11 i.e., (`0001 0001`)BCD <br/>
0110 + 0101 = 1011 <br/>
if result >= 9 and No carry <br/>
then Invalid, It is not BCD <br/>
To make it valid ADD + 6(`0110`). <br/>
`1011 + 0110` =  `10001`, we can write it as `1000 0001` Now it's valid BCD.

case 3: <br/>
9 + 8 = 17 i.e., (`0001 0111`)BCD <br/>
1001 + 1000 = 10001 <br/>
if result < 9 and carry occur <br/>
then Invalid, It is not BCD. <br/>
To make it valid, ADD +6(`110`). <br/>
`1001 + 1000` = `10001` + `110` = `10111` we can write it as `0001 0111` Now it's valid BCD.
```
  1001
+ 1000
-------
 10001
+  110
-------
 10111
 (0001 0111)BCD
 (17)decimal
```

</details>

**Advantanges of BCD Code**
1. Similar to decimal system.
2. Only  need to memorize binary equivalent of 0-9.

**Disadvantanges of BCD Code**
1. Addition/Subtraction rules are more complex.
2. BCD arithmetic is slower than binary.
3. BCD requires more bits than pure binary, making it less efficient.

A decimal number 2489, convert it in Binary, also in BCD.
| Decimal | BCD                   | Binary            |
|---------|-----------------------|-------------------|
| 2489    | `0010 0100 1000 1001` |  `1001 1011 1001` |

There will be cases when converting into Binary is tough but number of bits are less, that helps in data transmission.

</details>

---
</details>
<!--------------------------->

<details>
  <summary> 2. <b> Non-weighted Code </b> </summary>

### Non-weighted Code

- [x] In non-weighted codes, **digits don't have positional weights**.
- [ ] Each digit position is not assigned a fixed value.
- [ ] Common Examples: **`Excess-3` and `Gray-Code`**
- [ ] Uses of non-weighted codes:
1. Certain arithmetic operations
2. Shift position encoding
3. Error detection


### Types of Non-weighted Code: 

<details>
  <summary> 1. <b> Excess-3 Code (XS-3) </b> </summary>

#### Excess-3 Code

- [x] Excess-3 code is obtained by **adding 3 i.e., `0011` to the 8421 BCD code**.
- [x] It is a **4-bit code used to represent decimal digits**.
- [x] It is a **non-weighted, self-complementing and sequential code**.
- [x] Also known as **XS-3 or X-3 code**
- [x] decimal number 5 in BCD 8421 is `0101` and it's XS-3 code is `0101 + 110` i.e., `1000`

| Decimal Number | Binary Number | BCD 8421 Code | XS-3 Code |
|----------------|---------------|---------------|-----------|
|   0            |  `0`          | `0000`        | `0011`    | 
|   1            |  `01`         | `0001`        | `0100`    | 
|   2            |  `10`         | `0010`        | `0101`    | 
|   3            |  `10`         | `0011`        | `0110`    | 
|   4            |  `100`        | `0100`        | `0111`    | 
|   5            |  `101`        | `0101`        | `1000`    | 
|   6            |  `110`        | `0110`        | `1001`    | 
|   7            |  `111`        | `0111`        | `1010`    | 
|   8            |  `1000`       | `1000`        | `1011`    | 
|   9            |  `1001`       | `1001`        | `1100`    | 

Why Excess-3 is self-complementary:
``` 
0 = 0011 
9 = 1100 
Here, 9 is complementry to 0
Similarly: 
0 <--> 9
1 <--> 8
2 <--> 7
3 <--> 6
4 <--> 5
```

---
</details>
<!--------------------------->

<details>
  <summary> 2. <b> Gray Code </b> </summary>

#### Gray Code

- [x] Gray code is an **un-weighted binary code**.
- [x] **Successive values differ by only one bit**, making it a **unit distance code**.
- [x] Also known as **Reflected Binary Code**, **Cyclic code** or **minimum Error Code**. **Unit Distance Code**.
- [x] Binary is converted into **Gray Code to reduce switching operations and minimize errors**.


How Gray code is Unit distance code? <br/>
Bcuz 1 bit changes, You can see in K-Map.

<img width="400" height="172" alt="image" src="https://github.com/user-attachments/assets/98a983dd-2bd3-4c27-88bd-61ab9dc9f972" />

<br/>

| Decimal Number | Binary Number | Gray Vode     |
|----------------|---------------|---------------|
|   0            |  `0`          | `0000`        |
|   1            |  `01`         | `0001`        | 
|   2            |  `10`         | `0011`        | 
|   3            |  `10`         | `0010`        | 
|   4            |  `100`        | `0110`        |
|   5            |  `101`        | `0111`        |
|   6            |  `110`        | `0101`        |
|   7            |  `111`        | `0100`        | 
|   8            |  `1000`       | `1100`        | 
|   9            |  `1001`       | `1101`        | 
|   10           |  `1010`       | `1111`        | 
|   11           |  `1011`       | `1110`        | 
|   12           |  `1100`       | `1010`        | 
|   13           |  `1101`       | `1011`        | 
|   14           |  `1110`       | `1001`        | 
|   15           |  `1111`       | `1000`        | 

<details>
  <summary> <b> Binary to Gray Code Conversion </b> </summary>

- [x] Step-1: Write MSB as it is given.
- [x] Step-2: Add the MSB to the next bit, write the Sum and ignore the carry.
- [x] Step-3: Repeat step-2 till the last bit. 

OR
- [x] Keep the MSB which is first bit as it is and do XOR of two consecutive bits till last bit.

Example: Convert binary Code 10011 to its gray code:
```
Binary = 10011

      1 0 0 1 1
      |
      MSB (1 XOR 0) (0 XOR 0) (0 XOR 1) (1 XOR 1) 
      1       1         0        1         0
      
Gray Code = 11010
---------------------------------
Binary = 11001
         1 (1 XOR 1) (1 XOR 0) (0 XOR 0) (0 XOR 1)
         1   0           1        0        1
Gray code = 10101         
```

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/b0acddd3-a50a-4c46-9676-5478f6ecd3a8" />


</details>

<details>
  <summary> <b> Gray Code to Binary Code Conversion </b> </summary>

- [x] Step-1: Write MSB as it is given.
- [x] Step-2: Add the MSB to the next bit, write sum and neglect the carry.
- [x] Step-3: Repeat step-2 till last bit.

Example: Convert Gray Code 10011 to its Binary code:
```
Gray Code:  1  0    0       1      1 
            |
            1 (1+0)=1
            1  1  (1+0)=1
            1  1    1  (1+1)=10 neglect carry, 0
            1  1    1    0  (0+1)=1
            1  1    1    0   1
```

 OR
 - [x] Keep the MSB as it is, do XOR of resultant Bit and Next bit.

Example: Convert Gray Code 10011 to its Binary code:
```
Gray Code = 10011
          1  1  0  1  0
          |
          MSB (MSB XOR 1) then use this result and do XOR with next bit.

          1 (1 XOR 1) = 0
          1   0 (0 XOR 0) = 0
          1   0    0  (0 XOR 1) = 1
          1   0    0     1  (1 XOR 0) = 1
          1   0    0     1     1

Binary Code = 10011
```

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/70a63960-8e6f-47af-8612-950cfd6e3ffc" />


</details>


<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/469aab91-9933-4109-9654-db8b666af797" />


</details>
<!--------------------------->


---
</details>
<!--------------------------->

<!-------------Non-weighted Code----------------------->


<details>
  <summary> 3. <b> Sequential Code </b> </summary>

> A sequential code is a binary code where each succeeding code word is one binary number greater than its preceding code word, which greatly aids mathematical manipulation of data. 

`Sequential codes`: **8421 (BCD) and Excess-3** are sequential - their binary values increase by 1 for each successive decimal digit. ⁠

`Non-sequential codes`: **2421 and 5211** are not sequential, as consecutive code words do not differ by exactly one in binary value. ⁠

Key benefit: Because codes follow standard binary order, arithmetic operations like counting can be performed directly on the encoded values without special decoding logic.

Sequential codes.
1. BCD 8421
2. XS-3

Non-sequential codes:
1. 2421
2. 5211

---
</details>
<!-----------equential Code---------------->

<details>
  <summary> 4. <b> Cyclic Code </b> </summary>

<br/>

A cyclic code is a linear block code in which any cyclic shift of a codeword is also a valid codeword.

Definition: For an (n, k) linear code over GF(2), if `c = (c₁, c₂, …, cₙ) ∈ C`, then the right cyclic shift `(cₙ, c₁, c₂, …, cₙ₋₁)` must also be in C.

Key properties:

- Every codeword can be represented as a polynomial `c(x)` of degree < `n`.
- The code is completely specified by a single generator polynomial `g(x)` of degree `n-k`, which must divide `xⁿ - 1`. ⁠
- All codewords are multiples of `g(x) modulo xⁿ - 1`.
- Encoding: `c(x) = g(x) · m(x)`, where `m(x)` is the message polynomial. ⁠

Example: <br/>
The (7, 4) Hamming code with `g(x) = x³ + x + 1` is a cyclic code. ⁠ <br/>
Its 8 codewords are all cyclic shifts of a single nonzero codeword.

Applications: For **Error Detection** <br/>
Widely used for error detection and correction in digital communications and data storage (e.g., CRC in Ethernet, CD/DVD, satellite links).

| Code	  | (n, k)	      | g(x)	                              | Min. distance |
|---------|---------------|-------------------------------------|---------------|
| Hamming	| (7, 4)	      | `x³ + x + 1`	                      | 3             |
| Hamming	| (15, 11)	    | `x⁴ + x + 1`	                      | 3             |
| BCH     | (t=2)	(15, 7)	| `x⁸ + x⁷ + x⁶ + x⁴ + 1`	            | 5             |
| Golay	  | (23, 12)	    | `x¹¹ + x¹⁰ + x⁶ + x⁵ + x⁴ + x² + 1`	| 7             |

Unlike sequential codes (which follow natural binary order), **cyclic codes are designed for error control** - their algebraic structure makes hardware implementation via shift registers straightforward. ⁠

---
</details>
<!------------Cyclic Code--------------->

<details>
  <summary> 5. <b> Self Complementing Code </b> </summary>

<br/>

A self-complementing code is a binary code in which the 9's complement of a decimal digit is obtained simply by inverting all bits (1's -> 0's and 0's -> 1's) of its code word. ⁠

Condition: The sum of the bit weights must equal 9 (for 4-bit decimal codes).

Examples:
| Code	              | Weights	           | Self-complementing? |
|---------------------|--------------------|---------------------|
| Excess-3	          | non-weighted (D+3) | No                  |
| 8421 (standard BCD)	| 8+4+2+1 = 15	     | No                  |
| 2421 (Aiken)        | 2+4+2+1 = 9	       | Yes                 |
| 5211	              | 5+2+1+1 = 9	       | Yes                 |

| Decimal	| 2421 Code	| Decimal | 2421 Code | Bitwise complement? |
|---------|-----------|---------|-----------|---------------------|
| 2	      | 0010	    | 7	      | 1101	    | Yes                 |
| 4	      | 0100	    | 5	      | 1011	    | Yes                 |
| 6	      | 1100	    | 3	      | 0011	    | Yes                 |

Only four positive-weight self-complementing codes exist: (2,4,2,1), (3,3,2,1), (4,3,1,1), and (5,2,1,1)

---
</details>
<!-----------Self Complementing Code---------------->

<details>
  <summary> 6. <b> Error Correction and Detection Code </b> </summary>

<br/>

Common Error Detection techniques:
1. Parity Bit [Single bit]
2. Checksum   [Multiple bit]
3. Cyclic Redundancy Check(CRC) [Multiple bit not all]

<details>
  <summary> <b> Parity Bit - Error Detection Technique </b> </summary>

<br/>

- [x] Parity is an error detection method **used in digital communication to detect error during data transmission by
      adding an extra bit(parity bit) to the original data**.
  
- [x] **Transmission Error**: During transmission, noise may flip bits (0 <--->1), causing incorrect data reception.

- [x] **Need**: To ensure reliable communication, error detection and correction techniques are essential. 


When we send data through wires, may be wired cut in between, storm in the air cause data loss, by the way now we
are so advanced that we can by default correct the errors, but earlier it was not the case. <br/>
So parity bit was made.

Suppose we have a data of 5-bits, Also we have to send a bodyguard named parity which is of 1-bit, Now this parity
bit decides whether you want to make it even bit or odd.(meaning no. of 1s even/odd).

If we want no. of 1s even then we're using even parity, if no. of 1s as odd, odd parity.

Then we send the data, if at the receiver end same data, then It's okay like sent even parity-received even parity.

But if we sent parity as even but received odd that means something happen in between data transmission cause data loss what's wrong don't know but for sure something wrong.

<img width="1152" height="467" alt="image" src="https://github.com/user-attachments/assets/f89c981f-8a1f-4788-a54a-66026c16d76f" />

```
      Even Parity
| 10110 | 1 |   -----------------> | 111111 |
   Sender End   data transmission    Receiver End
   no. of 1s = 4                      no. of 1s = 6
         even                          even

Since both end no. of 1s even then also it's not the correct data.
As more than one bits are changed.
```
- [X] Parity is an error detection method for **Single bit error detection**.

---
#### Parity Types

- [x] 1. **Even Parity**: The parity bit is set such that the total number of 1s(including the parity bit) is even.

- [x] 2. **Odd Parity**: The parity bit ensures the total number of 1s(including the parity bit) is odd.

Example: 
Data = 1011 (1s=3)  <br/>
Even Parity -> Add 1 -> 10111 (1s=4) <br/>
Odd Parity -> Add 0 -> 10110 (1s=3)


<img width="700" height="200" alt="image" src="https://github.com/user-attachments/assets/aa61690f-90ad-42c2-9690-2b274648b2d4" />


4-bit received message
|      |      |      |     |  Even parity | Odd parity |
|-----:|-----:|-----:|----:|-------------:|-----------:|
| A    | B    | C    | P   |              |            |
| 0    | 0    | 0    | 0   |  0           |  1         |
| 0    | 0    | 0    | 1   |  1           |  0         |
| 0    | 0    | 1    | 0   |  1           |  0         |
| 0    | 0    | 1    | 1   |  0           |  1         |
| 0    | 1    | 0    | 0   |  1           |  0         |
| 0    | 1    | 0    | 0   |  0           |  1         |
| 0    | 1    | 1    | 0   |  0           |  1         |
| 0    | 1    | 1    | 0   |  1           |  0         |
| 1    | 0    | 0    | 0   |  1           |  0         |
| 1    | 0    | 0    | 0   |  0           |  1         |
| 1    | 0    | 1    | 0   |  0           |  1         |
| 1    | 0    | 1    | 0   |  1           |  0         |
| 1    | 1    | 0    | 0   |  0           |  1         |
| 1    | 1    | 0    | 0   |  1           |  0         |
| 1    | 1    | 1    | 0   |  1           |  0         |
| 1    | 1    | 1    | 0   |  0           |  1         |

---
#### Parity Circuits

- **Parity Generator**: Generates parity bit at the sender side.
- **Parity Checker**: Verifies the correctness of the received data at the receiver side.
- These are commonly used in digital systems to detect **single-bit errors**.


#### Advantages and Limitations of Parity check

Advantage:
- [x] Parity checks are simple and fast, making them useful for basic error detection.

Limitations:
- [x] Can detect only single-bit errors; can't identify or correct the error.
- [x] Fails to detect errors when an even number of bits are altered (e.g., 2-bit errors)
- [x] Doesn't locate the position of the error.

<img width="700" height="200" alt="image" src="https://github.com/user-attachments/assets/39d9e57f-000f-48f6-839e-fb98649ec26e" />

---
</details>
<!------------------------------>

<details>
  <summary> <b> Hamming Code - Error Detection and Correction </b> </summary>

<br/>

- [x] Hamming Code was developed by **R.W Hamming** to detect and correct single-bit errors in data transmission.
- [x] It adds **redundant(Parity) bits** to the original data bits to form an encoded message capable of identifying 
      and correcting errors.

<img width="350" height="200" alt="image" src="https://github.com/user-attachments/assets/7f7778ad-d81b-402c-a940-b92451591801" />


#### Step for Hamming Code Encoding

1. **Calculate Redundant Bits(r)**: <br/>
   Use the formula: **2<sup>r</sup>>=m+r+1** where <br/> 
   m = numbers of data bits <br/> 
   r = number of redundant bits.

```
Suppose we have a 7-bit code
So m = 7
If m = 7 then redundant bit r?

        2^r >= m+r+1
r=1      2  >= 7+1+1 i.e 9    Not True
r=2      4  >= 7+2+1 i.e 10   Not True
r=2      8  >= 7+3+1 i.e 11   Not True
r=2      16  >= 7+4+1 i.e 12  True
```

2. **Position Redundant Bits**: <br/>
   - [x] Redundant bits are placed at positions that are powers of 2: e.g., 1, 2, 4, 8,...
   - [x] All other positions hold data bits. 

m = 7 bits

Parity(Redundant) P1, P2, P3, P4 and P5
|    |    | P8 |    |    |    | P4 |    | P2 | P1 |    |
|----|----|----|----|----|----|----|----|----|----|----|
| 10 | 9  | 8  | 7  |  6 | 5  | 4  | 3  | 2  | 1  | 0  |

| D6 | P8 | D5 | D4 | D3 | P4 | D1 | P2 | P1 | D0 |
|----|----|----|----|----|----|----|----|----|----|
| 9  | 8  | 7  |  6 | 5  | 4  | 3  | 2  | 1  | 0  |

Now complete data has become of 7 bit of data + 4 bits of Parity = 11 bits in total. 

3. **Determine Parity Bits (Even or Odd Parity)**
   - [x] Each redundant bit covers certain bit positions and ensures even or odd parity as specified.
   - [x] Even parity: Total number of 1s (including parity bit) is even.
   - [x] Odd parity: Total number of 1s is odd.   

Example: Hamming(7,4) code - Even Parity, where 7 is total data and 4 is 4-bit data.

If only given 4-bit data, then we will also have calculate the parity(redundant) bit. <br/>
by using the formula **2<sup>r</sup> >= m+r+1**

| D4 | D3 | P3 | D2 | P2 | P1 | D0 |
|----|----|----|----|----|----|----|
| 6  | 5  |  4 | 3  | 2  | 1  | 0  |
|    |    |2^2 |    |2^1 |2^0 |    |   

We can start position from either 0 or 1.

| D4 | D3 | D2 | P3 | D1 | P2 | P1 |
|----|----|----|----|----|----|----|
| 7  | 6  |  5 | 4  | 3  | 2  | 1  |
|    |    |    |2^2 |2^1 |2^0 |    |   

<details>
  <summary> Example  </summary>

Given 4-bit data = 1101

| 1  | 1  | 0  | P3 | 1  | P2 | P1 |
|----|----|----|----|----|----|----|
| 7  | 6  | 5  | 4  | 3  | 2  | 1  |

Now let's find out the values of Parity bits bcuz we have to send this code to receiver end to detect error. <br/>
We can find out through XOR operation but we can also do with positioning.

Here considering even parity(no. of 1s) <br/>
P1 = LSB(Least Significant Bit) <br/>
P1 = 001, 011, 101, 111 (Where LSB = 1) <br/>
P1 = **1, 3, 5, 7** tool these places values and perform operations. <br/>
Since, here even parity, So num of 1s on these positions = 1, 0, 1 -> P1=0  <br/>
P1 = 1 0 1, Hence   <br/>
P1 = 0 

P2 = Second Positions as 1 <br/>
P2 = 010, 011, 110, 111 <br/>
P2 =  2,   3,   6,   7,  10,   11,..... <br/>
P2 =  2,   3,   6,   7 <br/>
P2 =  P1   1    1    1 => 1, 1, 1 (No. of 1s = 3) since we're doing even parity so P2 will be <br/>
P2 = 1

P3 = 3rd position as 1<br/>
P3 = 000, 0001, 010, 011, 100, 101, 110, 111,.....1000, 1001, 1010 1011, 1100 <br/>
P3 =                       4,   5,   6,   7,                              12, 13, 14, 15      <br/>
P3 = 4,  5, 6, 7  <br/>
P3 = P3, 0, 1, 1 => (No. of 1s = 2) even parity, so P3 will be 0 <br/>
P3 = 0

Data Sent
| 1  | 1  | 0  | P3 | 1  | P2 | P1 |
|----|----|----|----|----|----|----|
| 1  | 1  | 0  | 0  | 1  | 1  | 0  |

So we send the data as `1100110`. <br/>
and suppose data reached as receiver end is `1101110` which is one bit changed what was sent. <br/>

Data Received
| 1  | 1  | 0  | P3 | 1  | P2 | P1 |
|----|----|----|----|----|----|----|
| 1  | 1  | 0  | 1  | 1  | 1  | 0  |


Now let's check what we send and what we received are correct or not, if not which bit is wrong.

As we know: <br/>
| 1<sub>7</sub> | 1<sub>6</sub> | 0<sub>5</sub> | 1<sub>4</sub> | 1<sub>3</sub> | 1<sub>2</sub> | 0<sub>1</sub> |
|---|---|---|---|---|---|---|

P1 = 1, 3, 5, 7 = 0 1 0 1  = Correct as even parity(num of 1s=4) So, P1=0   <br/>
P2 = 2, 3, 6, 7 = 1 1 1 1  = Correct as even parity(num of 1s=4) So, P2=0  <br/>
P3 = 4, 5, 6, 7 = 1 0 1 1  = Incorrect as even parity(num of 1s=3 which shouldn't be) So, P3=1 <br/>

| P3 | P2 | P1 |
|----|----|----|
| 1  | 0  | 0  |

`100` means 4, which basically means at the 4th position error happened. <br/>
So, we can flip the 4th-bit to make it correct.

| 1  | 1  | 0  | ~~1~~  | 1  | 1  | 0  |
|----|----|----|--------|----|----|----|

| 1  | 1  | 0  | 0      | 1  | 1  | 0  |
|----|----|----|--------|----|----|----|

```
Suppose we have a data of 2-bit.
What will be the redunant(parity) bit in Hamming Code?
Since we know the formula that for calculating redundant-Bit
 2^r >= m+r+1 
 where:
 m = numbers of data bits <br/> 
 r = number of redundant bits.

 m = 2
  2^r >= m+r+1 
  r=1
  2^1 >= 2+1+1    
  2   >= 5       Incorrect

  r=2
  2^2 >= 2+2+1
  4   >= 5        Incorrect

  r=3
  2^3 >= 2+3+1
  8   >= 7        Correct
  
So, for sending 2-bit data, number of parity-bit will be 3  

The position of parity bit is already decided which is on 2^n
So, 2^4    2^3   2^2   2^1   2^0
     16     8     4     2     1

|    |    |    |  D0 | P3 |  D0 |  P2 | P1 |  
| 8  |  7 |  6 |  5  | 4  |  3  |  2  | 1  |

So, To send 2-bit of data we need total 5 bits in total with parity.

Now you have to send the data with parity to receiever end to ensure data received correctly without any error.

To check if data reached correctly or not, we check the parity(no. of 1s) through Even/Odd parity.
If We send Even parity and recieved even parity then fine.
If not, then check which bit has changed.
For this we have formula to find Parity bit - P1, P2, P3, P4 through XOR operations.
P1 = 1, 3, 5, 7 = take positions data and do XOR 
P1 = 1, 3, 5, 7 = D1 xor D3 xor D5 xor D7
P1 = 1, 3, 5, 7 = or simply count no. of 1s according even/odd parity on the following positions
```

---
</details>


<details>
  <summary> Hamming Code Problem </summary>

<br/>

Goal: Add 3 parity bits(P1, P2, P4) to form a 7-bit Hamming code. <br/>
Positions: P1, P2, D3, P4, D5, D6, D7. <br/>
Data Placement:
| D7 | D6 | D5 | P4 | D3 | P2 | P1 |
|----|----|----|----|----|----|----|
| 1  | 0  | 1  | __ | 1  | __ | __ |

**Step 1: Position bits (from right to left)**:
| Bit Position | 7  | 6  | 5  | 4  | 3  | 2  | 1  |
|--------------|----|----|----|----|----|----|----|
| Bit Value    | 1  | 0  | 1  | P4 | 1  | P2 | P1 |

**Step 2: Parity Bit Calculation(Even Parity)**:
- [x] P1 checks positions 1, 3, 5, 7 -> Bits P1, 1, 1, 1 -> Total 1's = 3 (odd) -> P1 = 1 
- [x] P2 checks positions 2, 3, 6, 7 -> Bits P2, 1, 0, 1 -> Total 1's = 2 (even) -> P2 = 0 
- [x] P4 checks positions 4, 5, 6, 7 -> Bits P4, 1, 0, 1 -> Total 1's = 2 (even) -> P4 = 0 

**Final Code**: `1010101`

So, position wise:
| D7 | D6 | D5 | P4 | D3 | P2 | P1 |
|----|----|----|----|----|----|----|

Answer: Hamming Code = `1010101`
| 1 | 0 | 1 | 0 | 1 | 0 | 1 |
|---|---|---|---|---|---|---|

---
</details>

<details>
  <summary> Hamming Code - Decoding (error Correction) </summary>

<br/>

#### Hamming Code - Decoding (Error Correction)

Step 1: Determine the number of parity/redundant bit(r) in received code using: **2<sup>r</sup> >= m + r + 1** where
(m=data bits, r=parity/redundant bit)


Step 2: Place received bits in positions.
- [x] Parity bit at positions 2<sup>n</sup> like 1,2,4,8,.....
- [x] Data bits in remaining positions 

Step 3: Perform parity checks using the same even/odd scheme:
- [x] Calculate syndrome(binary sum of incorrect parities)
- [x] If syndrome = 0,  No Error
- [x] If syndrome != 0, Error, It's value gives the position of the error.
- [x] Flip the bit at that position to correct the error. 

Example: Hamming Code-Decoding (even parity)

Received code: 1 0 0 0 1 0 1  <br/>
    Positions: 7 6 5 4 3 2 1

Step 1: Parity checks(Even Parity)
- [x] P1 (1,3,5,7) -> bits: P1, 1, 0, 1 -> 1's = 2 (even) -> Correct, P1=0
- [x] P2 (2,3,6,7) -> bits: P2, 1, 0, 1 -> 1's = 2 (even) -> Correct, P2=0
- [x] P4 (4,5,6,7) -> bits: P4, 0, 0, 1 -> 1's = 1 (Odd) -> Incorrect, P4=1

Syndrome:
| P4 | P2 | P1 |
|----|----|----|
| 1  | 0  | 0  |

`100` is nothing but 4, so at 4th position error detected.
- Error at position 4.
- Flip the bit-4 to correct the error.

| 1 | 0 | 0 | ~~0~~ | 1 | 0 | 1 |
|---|---|---|-------|---|---|---|

Corrected code:
| 1 | 0 | 0 | 1 | 1 | 0 | 1 |
|---|---|---|---|---|---|---|

---
</details>


### Advantages and disadvantages of Hamming Code

Advantages:
1. Cost-effective for single-bit errors.
2. Detects and corrects one-bit errors.
3. Simple to use in memory and communication systems.

Disadvantages:
1. Handles only single-bit errors.
2. Fails if multiple-bit errors occur.
      
---
</details>
<!--------------------------->

<details>
  <summary>  <b> Checksum </b> </summary>

---
</details>
<!------------------------------>

<details>
  <summary>  <b> Cyclic Redundancy Check (CRC) </b> </summary>


</details>
<!------------------------------>

---
</details>
<!-----------Error Connection and Detection Code---------------->


<!------ Binary Code ------------>



