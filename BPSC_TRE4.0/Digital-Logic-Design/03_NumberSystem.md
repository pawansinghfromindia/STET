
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
  <summary> 8. <b> Complements in Binary </b> </summary>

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

| 1's complement	                       | 2's complement                    |
|----------------------------------------|-----------------------------------|
| Invert all bits	                       | Invert all bits and add 1         |
| Has positive and negative zero	       | Has only one zero                 |
| Less commonly used for signed integers | Commonly used for signed integers |

---
</details>  
<!--------------------------->

<details>
  <summary> 9. <b> Signed and Unsigned Numbers </b> </summary>

### Unsigned representation

All bits represent the magnitude of a number.

> For n bits: **Range = 0 to 2<sup>n</sup>-1**

Example: For 8 bits, the Range is: <br/>
= 0 to 2<sup>8</sup>-1  <br/>
= 0 to 256-1 = 0 to 255

### Signed representation

In the commonly used 2's complement representation, the most significant bit (MSB) indicates the sign through the 
encoding.

> For n bits: **Range = -2<sup>n-1</sup> to +2<sup>n-1</sup> - 1**

For 8 bits: -128 to 127


| Representation        | 8-bit range  |
|-----------------------|--------------|
| Unsigned	            | 0 to 255     |
| Signed 2's complement | -128 to +127 |

---
</details>  
<!--------------------------->

<details>
  <summary> <b> 10. BCD (Binary Coded Decimal) </b> </summary>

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
  <summary> 11. <b> Other Codes: Gray Code </b> </summary>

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
0 and 15:
0000
1111

1 and 8:
0001
1000

9 -
```

---
</details>
<!--------------------------->

<details>
  <summary> <b> Weighted Code </b> </summary>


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


---
### Binary Coded Decimal Code (8421)

BCD represents decimal digits using binary codes.

Each digit from 0 to 9 is represented by a 4-bit binary number.

A BCD code representing numbers > 9 is called **Packed BCD** <br/> (12)<sub>10</sub> = (0001 0010)<sub>BCD</sub>


---
</details>
<!--------------------------->

<details>
  <summary> <b> </b> </summary>


---
</details>
<!--------------------------->


<details>
  <summary> <b> </b> </summary>


---
</details>
<!--------------------------->

<details>
  <summary> <b> </b> </summary>


---
</details>
<!--------------------------->

<details>
  <summary> <b> </b> </summary>


---
</details>
<!--------------------------->

<details>
  <summary> <b> </b> </summary>


---
</details>
<!--------------------------->

<details>
  <summary> <b> </b> </summary>


---
</details>
<!--------------------------->
<!------ Binary Code ------------>



