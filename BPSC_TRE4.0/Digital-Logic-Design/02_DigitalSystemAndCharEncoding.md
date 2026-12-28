## Digital System

<details>
  <summary> 1. <b> Digital System </b> </summary>

### Digital System

> A Digital System is ***an electronic system (interconnection of digital modules) that processes, stores, and
  communicates information (manipulates) using discrete values usually represented internally by binary digits 0 and
  1***.


**Examples**: Digital System is used in various industrial and consumer products like:
- [x] Micro-processors
- [x] Calculators,
- [x] Computers/Laptops,
- [x] Digital watches,
- [x] Digital cameras,
- [x] Automated machinery, TV games and
- [x] Signal processing devices.

---
</details>
<!---------Digital System------------>

<details>
  <summary> 2. <b> Digital Signal </b> </summary>


#### What is a Digital Signal?

> A digital signal represents information using discrete levels, generally two voltage levels:
- [x] Binary 0 : LOW voltage : Off
- [x] Binary 1 : HIGH voltage : On


<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/44aedd1c-28b2-4f46-9ab4-55bdec2a77e9" />


**Analog Signal vs Digital Signal**
| Analog signal	                                              | Digital signal                         |
|-------------------------------------------------------------|----------------------------------------|
| Continuous signal	                                          | Discrete signal                        |
| Infinite possible values within a range	                    | Usually 0 and 1                        |
| More sensitive to noise	                                    | Better noise tolerance                 |
| Difficult to store and process digitally without conversion | Easy to process using digital circuits |
| Example: traditional microphone output	                    | Example: binary data                   |

> Imp: Digital signals are not necessarily perfect square waves in practice, but they are interpreted as
discrete logic levels.

</details>
<!--------Digital Signal------------->

<details>
  <summary> 3. <b> Characteristics of digital system </b> </summary>

### Characteristics of digital system

- [x] Process discrete data like numbers, letters and symbols.
- [x] Use binary signals (0s and 1s) to represent information.
- [x] Each bit (binary digit) holds a value of 0 and 1.

**Advantages**:
1. **Accuracy**: Can process data accurately when designed correctly.
2. **Reliability**: Highly reliable, ofen using error correction codes. Digital circuits can be designed to operate consistently.
3. **Noise immunity**: Small unwanted signal variations can often be tolerated.
4. **Programmability**: Many digital systems can be programmed to perform different tasks without harware changes.
5. **Cost-effective**: IC(Integrated Circuit) Technology reduces hardware cost by increasing component density.
6. **Storage**: Digital data can be stored and retrieved easily.
7. **High-Speed**: Digital circuits can perform operations very quickly due to advancements in digital signal processing.
8. **Ease of Design**: Degital design using boolean algebra is simpler than analog design.
9. **Repeatability**: The same input under the same conditions produces the same output.
10. **Reproducibility**: Outputs are less affected by temperature, noise oe humidity, ensuring consistent results.

**Disadvantages**:
1. **High power consumption**: More enery use than analog circuits, leading to more heat.
2. **Data Fragility**: Errors on bit can lead to major data mis-interpretation.
3. **Quantization Error**: occurs during analog-to-digital conversion.
4. **Binary Limitation**: Digital Systems operate only on binary(0s,1s) which limits representation compared to
   continuous analog values.

---
</details>
<!----Characteristics of digital system--->

<details>
  <summary> 4. <b> Basic Components of a Digital System </b> </summary>

### Basic Components of a Digital System

A digital system commonly consists of:
| Component	          | Function	                   | Example                               |
|---------------------|------------------------------|---------------------------------------|
| **Input unit**	    | Accepts data	               | Keyboard, mouse, touchpad, microphone |
| **Processing unit** | Processes information	       | CPU, Microprocessors                  |
| **Control unit**	  | Coordinates operations	     | CPU control unit                      |
| **Memory unit**	    | Stores data and instructions | RAM, ROM, Register, cache, HDD/SDD    |
| **Output unit**	    | Displays results	           | Monitor, printer, Speaker             |

<img width="350" height="200" alt="image" src="https://github.com/user-attachments/assets/133c09b2-42db-4ff5-b269-7b2a34ce76f5" />

---
</details>
<!---Basic Components of a Digital System---->

<details>
  <summary> 5. <b> Types of Digital Systems </b> </summary>

### Types of Digital Systems

**1. Combinational Digital System**
> The output depends only on the ***present input***.

It ***does not have memory***.

Examples:
- [x] Half adder
- [x] Full adder
- [x] Multiplexer
- [x] Demultiplexer
- [x] Encoder
- [x] Decoder

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/0416f93e-29df-4008-b008-94f68120ee8e" />

---
**2. Sequential Digital System**
> The output depends on:
- [x] ***Present input***
- [x] **Previous state (stored information)**

It ***contains memory elements***.

Examples:
- [x] Flip-flops
- [x] Counters
- [x] Registers
- [x] Shift registers

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/d6f8aebe-a781-410a-b0b6-f228e5967554" />

---

**Difference between Combinational and Sequential Systems**
| Combinational	                  | Sequential                                         |
|---------------------------------|----------------------------------------------------|
| No memory	                      | Has memory                                         |
| Output depends on present input	| Output depends on present input and previous state | 
| Generally no clock required	    | Often uses a clock                                 |
| No feedback required	          | Feedback may be present                            |
| Example: Adder-(Half/Full), Multiplexer/De-Multiplexer, Encoder/Decoder | Example: Counter, Flip-flops, Registers, Shift registers |

Remember:
> ***Combinational = Current input***. <br/>
> ***Sequential = Current input + Previous state***.

---
</details>
<!---------Types of Digital Systems----------->

<details>
  <summary> 6. <b> Logic Levels </b> </summary>


### Logic Levels

Digital circuits use two logic levels.
| Logic level	| Binary value | Meaning   |
|-------------|:------------:|-----------|
| LOW	        | 0	           | False/OFF |
| HIGH	      | 1	           | True/ON   |

The actual voltage representing LOW and HIGH depends on the circuit technology.

For example, TTL and CMOS circuits may have different voltage specifications.

---
</details>
<!----Logic Levels---->

<details>
  <summary> 7. <b> Positive and Negative Logic </b> </summary>

### Positive and Negative Logic

Positive and negative logic **describe how voltage levels are assigned binary meanings**.
 
**Positive Logic**
- [x] Higher voltage represents binary 1.
- [x] Lower voltage represents binary 0.

**Negative Logic**
- [x] Higher voltage represents binary 0.
- [x] Lower voltage represents binary 1.

---
</details>
<!--------------------->

<details>
  <summary> 8. <b> Clock in Digital Systems </b> </summary>

### Clock in Digital Systems

A clock is a periodic signal used to synchronize operations in digital circuits.



Important terms:
| Term	           | Meaning                                |
|------------------|----------------------------------------|
| Clock pulse	     | One pulse of the clock signal          |
| Clock period (T) | Time for one complete cycle            |
| Frequency (f)	   | Number of cycles per second            |
| Rising edge	     | Transition from LOW to HIGH            |
| Falling edge	   | Transition from HIGH to LOW            |
| Duty cycle	     | Percentage of time signal remains HIGH |

Formula: **`F = 1/T`**

Example: If the clock period is 2 milliseconds: <br/>
f = 1/0.002 = 500Hz.

---
</details>
<!---Clock in Digital Systems--->

<details>
  <summary> 9. <b> Applications of Digital Systems </b> </summary>

### Applications of Digital Systems

- [x] Computer processors
- [x] Digital communication
- [x] Banking and ATM systems
- [x] Industrial automation
- [x] Robotics
- [x] Medical equipment
- [x] Embedded systems
- [x] Traffic control systems
- [x] Digital signal processing

---
</details>
<!-------Applications of Digital Systems------->

<details>
  <summary> 10. <b> Quick recap and Quiz: Digital System </b> </summary>

<br/>

1. Basic unit of digital information- `Bit`
2. Binary number system base	- `2`
3. Number of binary digits - `0s, `1s` i.e.,	`2`
4. Digital circuits are built using - **Logic gates** (Basic:`AND`, `OR`, `NOT`, Universal:`NAND`, `NOR`, Exclusive:`XOR`, `XNOR`
5. Circuit without memory - **Combinational**
6. Circuit with memory	- **Sequential**
7. Device used to store one bit - **Flip-flop**
8. Synchronizing signal - **Clock**
9. Frequency unit - **Hertz (Hz)**, **`F = 1/T`**
10. One complete clock cycle - **Period**
11. Positive logic HIGH	- Binary 1
12. Positive logic LOW	- Binary 0
13. Negative logic HIGH	- Binary 0
14. Negative logic LOW	- Binary 1


Q1. A **digital system generally represents information** using:
- [x] A. 0 and 1
- [ ] B. 0 to 9 only
- [ ] C. Continuous values
- [ ] D. Positive values only

> ***Digital systems generally use binary digits 0 and 1 to represent information***.

Q2. The **output of a combinational circuit depends on**:
- [ ] A. Previous state only
- [x] B. **Present input only**
- [ ] C. Clock pulse only
- [ ] D. Stored data only

> ***A combinational circuit has no memory; its output depends only on current inputs***.

Q3. Which of the following is **a sequential circuit**?
- [ ] A. Half Adder
- [ ] B. Multiplexer
- [x] C. **Counter**
- [ ] D. Decoder

> ***A counter stores its previous state and changes it according to input or clock pulses***.

Q4. Which component **stores one bit of information**?
- [ ] A. Decoder
- [x] B. **Flip-flop**
- [ ] C. Multiplexer
- [ ] D. Encoder

> ***A flip-flop is a basic memory element that stores one bit***.

Q5. The **unit of frequency** is:
- [ ] A. Byte
- [ ] B. Volt
- [x] C. **Hertz**
- [ ] D. Ohm

> ***Frequency is measured in Hertz (Hz), meaning cycles per second***.

Q6. In **positive logic, HIGH voltage represents**:
- [ ] A. Binary 0
- [x] B. **Binary 1**
- [ ] C. Both 0 and 1
- [ ] D. Neither

> ***Positive logic assigns HIGH to 1 and LOW to 0***.

Q7. Which **signal is generally used to synchronize sequential circuits**?
- [ ] A. Analog signal
- [x] B. **Clock signal**
- [ ] C. Noise signal
- [ ] D. Audio signal

> ***A clock signal coordinates state changes in synchronous sequential circuits***.

Q8. Which of the following **does NOT require memory**?
- [ ] A. Register
- [ ] B. Counter
- [x] C. **Combinational circuit**
- [ ] D. Flip-flop

> ***Combinational circuits do not store previous states***.

Q9. If the **time period of a clock is 10 microseconds, its frequency** is:
- [ ] A. 10 kHz
- [x] B. **100 kHz**
- [ ] C. 1 MHz
- [ ] D. 10 MHz

> `f = 1/T` = `1/(10 × 10⁻⁶)` = `100,000 Hz` = 100 kHz.

Q10. **The percentage of one clock period for which the signal remains HIGH** is called:
- [ ] A. Frequency
- [ ] B. Propagation delay
- [x] C. **Duty cycle**
- [ ] D. Clock period

> ***Duty cycle = (HIGH time / Total period) × 100%***.

---  
</details>
<!-----------Quiz: Digital System----------------->


## Character Encoding 


<details>
  <summary> 1. <b> Character Encoding </b> </summary>


### Character Encoding

> Character encoding is **the process of representing characters (letters, numbers, symbols and special characters) 
in the form of binary numbers** so that computers(digital systems) can store, process and transmit text.

Computers understand binary digits (0 and 1), so every character must be represented using a numerical code.

|                      |    Characters        |  ASCII                     | 
|----------------------|----------------------|----------------------------|
| Uppercase characters | A, B, C, D,.......,Z | 65, 66, 67, 68,.......,90  |
| Lowercase characters | a, b, c, d,........z | 97, 98, 99, 100,.......122 |
| Digits               | 0, 1, 2, 3,........9 | 48, 49, 50, 51,........57  |

The computer stores these numerical values in binary form.

<details>
  <summary> Breakdown of the 128 codes </summary>

<br/>

---

| Range	  | Count	| Category                                 |               |
|---------|------:|------------------------------------------|---------------|
| 0-31	  | 32	  | Control characters (NUL, BEL, ESC, etc.) | Not printable |
| 32	    | 1	    | Space                                    | Not printable |
| 33-47	  | 15	  | Punctuation/symbols                      | Printable     |
| 48-57	  | 10	  | Digits 0-9                               | Printable     |
| 58-64	  | 7	    | Punctuation (`: ; < = > ? @`)            | Printable     |
| 65-90	  | 26	  | Uppercase A-Z                            | Printable     |
| 91-96	  | 6	    | Punctuation (`[ \ ] ^ _ '`)              | Printable     |
| 97-122  | 26	  | Lowercase a-z                            | Printable     |
| 123-126	| 4	    | Punctuation (`{ \| } ~`)                 | Printable     |
| 127	    | 1	    | DEL (Delete)                             | Not printable |
|         | 128   |                                          |               |


| Character | Name |   Decimal  | Hex |
|-----|-------------------|-----|-----|
| ` ` | Space	            | 32  | 20  |
|-----|-------------------|-----|-----|
| `!`	| Exclamation mark  | 33  | 21  |
| `"`	| Double quote	    | 34  | 22  |
| `#`	| Number sign	      | 35  | 23  |
| `$`	| Dollar sign	      | 36  | 24  |
| `%`	| Percent sign	    | 37  | 25  |
| `&`	| Ampersand	        | 38  | 26  |
| `'`	| Single quote	    | 39  | 27  |
| `(`	| Left parenthesis  | 40  | 28  |
| `)`	| Right parenthesis | 41  | 29  |
| `*`	| Asterisk	        | 42  | 2A  |
| `+`	| Plus	            | 43  | 2B  |
| `,`	| Comma	            | 44  | 2C  |
| `-`	| Hyphen / Dash	    | 45  | 2D  |
| `.`	| Period	          | 46  | 2E  |
| `/`	| Slash	            | 47  | 2F  |
|-----|-------------------|-----|-----|
| `:`	| Colon	            | 58  | 3A  |
| `;`	| Semicolon	        | 59  | 3B  |
| `<`	| Less than	        | 60  | 3C  |
| `=`	| Equals	          | 61  | 3D  |
| `>`	| Greater than	    | 62  | 3E  |
| `?`	| Question mark     | 63  | 3F  |
| `@` | At sign	          | 64  | 40  |
|-----|-------------------|-----|-----|
| `[`	| Left bracket	    | 91  | 5B  |
| `\`	| Backslash	        | 92  | 5C  |
| `]`	| Right bracket     | 93  | 5D  |
| `^`	| Caret	            | 94  | 5E  |
| `_`	| Underscore	      | 95  | 5F  |
| `'` | Backtick	        | 96  | 60  |
|-----|-------------------|-----|-----|
| `{`	| Left brace	      | 123	| 7B  |
| `\|`| Vertical bar	    | 124	| 7C  |
| `}`	| Right brace	      | 125	| 7D  |
| `~` | Tilde	            | 126	| 7E  |

---
</details>

<details>
  <summary> Code to check ASCII of characters </summary>

In C
```c
#include <stdio.h>
int main() {
    char ch = '@';
    printf("The ASCII value of %c is %d\n", ch, ch); // Output: 64
    return 0;
}
```

In python
```py
def ascii_table():
    names = {
        0: "NUL", 1: "SOH", 2: "STX", 3: "ETX", 4: "EOT", 5: "ENQ",
        6: "ACK", 7: "BEL", 8: "BS",  9: "HT",  10: "LF", 11: "VT",
        12: "FF", 13: "CR", 14: "SO", 15: "SI", 16: "DLE", 17: "DC1",
        18: "DC2", 19: "DC3", 20: "DC4", 21: "NAK", 22: "SYN", 23: "ETB",
        24: "CAN", 25: "EM", 26: "SUB", 27: "ESC", 28: "FS", 29: "GS",
        30: "RS", 31: "US", 32: "SPACE", 127: "DEL"
    }

    print(f"{'Dec':>4} {'Hex':>4} {'Oct':>4} {'Bin':>10}  {'Char':^6} {'Description'}")
    print("-" * 55)

    for i in range(128):
        ch = chr(i)
        display = repr(ch) if i < 32 or i == 127 else ch
        desc = names.get(i, "Printable" if i >= 32 else "Control")
        print(f"{i:4d} 0x{i:02X}  {i:04o}  {i:010b}  {display:^6} {desc}")

ascii_table()   
```

</details>

---
</details>
<!----------What is Character Endcoding?------------------>

<details>
  <summary> 2. <b> Why is Character Encoding Needed? </b> </summary>

### Why is Character Encoding Needed?

-  Consider the word: `HELLO` 
    - A computer **can't directly understand English letters**. 
    - **Character encoding assigns a numeric value to each character**.

| Character | ASCII decimal | Binary   |
|-----------|---------------|----------|
| H	        | 72	          | 01001000 |
| E	        | 69	          | 01000101 |
| L	        | 76	          | 01001100 |
| L	        | 76	          | 01001100 |
| O	        | 79	          | 01001111 |

Thus, the word `HELLO` is represented using binary codes. <br/>
HELLO in binary is `01001000 01000101 01001100 01001100 01001111` (8-bit ASCII encoding).

Standardizated Encoding for Computers
---
</details>
<!-----Why Character Encoding---->



<details>
  <summary> 3. <b> ASCII </b> </summary>


### ASCII (American Standard Code for Information Interchange)

ASCII is a character encoding standard used to represent English letters, digits and symbols.

- [x] Standard ASCII uses **`7 bits`** encoding (128 characters).
- [x] Total characters = **`2^7` = `128`**.
- [x] Values **range from `0 to 127`**.
- [x] **Extended ASCII** commonly refers to `8-bit` code sets with `256` possible values, but there are multiple
  incompatible extended versions.


ASCII Character Ranges
| Characters	          | Decimal range |
|-----------------------|---------------|
| Control characters    | 0-31          |
| Space	                | 32            |
| Digits 0-9	          | 48-57         |
| Uppercase A-Z	        | 65-90         |
| Lowercase a-z	        | 97-122        |
| DEL control character | 127           |

> **Difference between uppercase A and lowercase a = 32**. <br/>
> A + 32 = 97 which is nothing but a

---
</details>
<!----------ASCII-------------->


<details>
  <summary> <b> 4. EBCDIC </b> </summary>
  
### EBCDIC (Extended Binary Coded Decimal Interchange Code)

EBCDIC is an `8-bit` character encoding system developed by IBM in 1963.

- [x] **Developed by IBM**.
- [x] Uses **`8 bits`**. 
- [x] Can represent `2^8` = `256` code values.
- [x] Mainly associated with IBM mainframe and midrange systems.
- [x] Different from ASCII means incompatible with ASCII.
- [x] Now mostly obsolete

Remember: EBCDIC is associated with IBM, while ASCII is a widely used standard for character representation.

---
</details>
<!---------- EBCDIC -------------->

<details>
  <summary> 5. <b> Unicode </b> </summary>


### Unicode

> Unicode is a universal character standard designed to represent characters from almost all writing systems.

- [x] Unicode, 1991
- [x] A universal encoding standard to represent characters from all writing systems.
- [x] Initial version: 16-bit (65,536 character).
- [x] Current: Supports over 143,000 characters from 154 scripts (different countries languages) 

Unicode supports multilingual characters:
-  **English** | **Hindi** | Chinese | Arabic | Japanese
-  **Mathematical symbols**
-  **Emojis**
-  Many other scripts and symbols

Examples:
| Character	| Unicode code point |
|-----------|--------------------|
| A	        | `U+0041`           |
| B	        | `U+0042`           |
| ₹	        | `U+20B9`           |
| अ	        | `U+0905`           |
| क	      | `U+0915`           |
| 😀	      | `U+1F600`          |

Important distinction: <br/>
Unicode defines code points for characters; `UTF-8`, `UTF-16` and `UTF-32` are ways to encode those code points 
into bytes.

**Unicode Encoding Forms**: 

Unicode defines code points like `U+0041` for 'A' and provides various ways to encode them in binary:
| Encoding | Description                  | Characteristics                                                           |
|----------|------------------------------|---------------------------------------------------------------------------|
| `UTF-8`  | Variable length 1-4 bytes    | Backward compatible with ASCII, widely used in web, efficient for English |
| `UTF-16` | Variable length 2 or 4 bytes | Efficient for Asian scripts                                               |
| `UTF-32` | Fixed length 4 bytes         | Simple but uses more memory                                               |


---
</details>
<!-------------Unicode------------->

<details>
  <summary> 6. <b> UTF-8, UTF-16 and UTF-32 </b> </summary>


### UTF-8, UTF-16 and UTF-32

> UTF stands for **Unicode Transformation Format**.

These are Unicode encoding formats.

**A. `UTF-8`**
- [x] Uses **1 to 4 bytes per character**.
- [x] **Variable-length** encoding.
- [x] fully backwards **Compatible with ASCII for the first 128 code** points.
- [x] Widely used on **websites** and the internet.
- [x] ~99% of sites as of 2027 uses UTF-8

---
**B. `UTF-16`**
- [x] Uses **2 or 4 bytes per character**.
- [x] **Variable-length** encoding.
- [x] Uses surrogate pairs for code points outside the Basic Multilingual Plane.

---
**C. `UTF-32`**
- [x] Uses **4 bytes per code point**.
- [x] **Fixed-length** encoding.
- [x] Simple representation, but requires more storage for many texts.


Comparison Table
| Feature	            | UTF-8	                      | UTF-16	                         | UTF-32                     |
|---------------------|:---------------------------:|:--------------------------------:|:--------------------------:|
| Encoding length	    | 1-4 bytes	                  | 2 or 4 bytes	                   | 4 bytes                    |
| Type	              | Variable	                  | Variable	                       | Fixed                      |
| ASCII compatibility | Yes	                        | No, as byte representation	     | No, as byte representation |
| Storage efficiency	| Often efficient for English	| Often efficient for many scripts | Generally uses more space  |
| Common use	        | Web pages	                  | Some software and systems	       | Specialized applications   |


<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/275888e2-bc1d-4bf7-9105-f5d9fad08ad2" />

---
</details>
<!---------UTF-8, UTF-16 and UTF-32------------->

<details>
  <summary> 7. <b> Other Character Encoding Standards </b> </summary>


### Other Character Encoding Standards

| Standard	       | Important information                                                       |
|------------------|-----------------------------------------------------------------------------|
| **ISO-8859-1**	 | Also known as Latin-1; an `8-bit` encoding for Western European languages   |
| **Windows-1252** | Common Windows encoding for Western European text                           |
| **ISCII**	       | Indian Script Code for Information Interchange; designed for Indian scripts |
| **ANSI**	       | A term often used for Windows code pages, not one universal encoding        |
| **ASCII**	       | `7-bit` character encoding                                                  |
| **EBCDIC**	     | `8-bit` IBM encoding                                                        |

> ***ISCII is particularly relevant when studying Indian-language character encoding***.

**ISO 8859-1** (latin-1) - 1987
- [x] 8-bit character set for Western European languages.
- [x] Several parts: ISO 8859-1,-2, etc for different scripts.
- [x] Still limited in scope.

---
</details>
<!---------Other Character Encoding Standards--------------->

<details>
  <summary> 8. <b> ASCII vs Unicode vs EBCDIC </b> </summary>


### ASCII vs Unicode vs EBCDIC

| Feature	            | ASCII	                         | Unicode	                          | EBCDIC                |
|---------------------|--------------------------------|------------------------------------|-----------------------|
| Developed by	      | ANSI-associated standards work | Unicode Consortium	                | IBM                   |
| Main purpose	      | Character representation	  | Universal character representation | Character representation |
| Original/basic size	| 7 bits	                    | Code points, not a fixed bit width	  | 8 bits                |
| Characters	        | 128	                        | Over one million possible code points | 256 code values       |
| Usage	              | English and legacy systems	| Modern multilingual computing         | IBM systems           |

---
</details>
<!---------ASCII vs Unicode vs EBCDIC-------------->

<details>
  <summary> 9. <b> Other Concepts </b> </summary>

<br/>
 
**Character Set** <br/>
A character set is a collection of characters that a system can represent.

Example: English uppercase letters A-Z.

**Code Point** <br/>
A code point is a numerical value assigned to a character in Unicode.

Example: `A` = `U + 0041`

**Encoding** <br/>
Encoding defines how character code points are represented as bytes.

Example: `UTF-8` represents `A` using one byte: `01000001`.

**Decoding** <br/>
Decoding converts encoded bytes back into characters.


**Encoding vs Encryption**
| Encoding	                                | Encryption                                    |
|-------------------------------------------|-----------------------------------------------|
| Converts data into another representation	| Protects information from unauthorized access |
| Not intended to provide secrecy	          | Intended to provide confidentiality           |
| Example: `UTF-8`, `Base64``      | Example: AES (Advanced Encryption Standard), RSA, 3DES |

> **Base64 is an encoding scheme, not encryption**.
⁠
---
</details>
<!------------Important Concepts---------------->

<details>
  <summary> 10. <b> Quick recap and Quiz: Encoding </b> </summary>

<br/>

1. ASCII uses 7 bits.
2. Standard ASCII contains 128 characters i.e, `7-bits`.
3. Extended ASCII commonly refers to `8-bit` code pages.
4. EBCDIC was developed by IBM.
5. EBCDIC uses `8 bit`s.
6. Unicode supports multilingual characters.
7. `UTF-8` uses 1-4 bytes.
8. `UTF-16` uses 2 or 4 bytes.
9. `UTF-32` uses 4 bytes.
10. `UTF-8` is backward-compatible with ASCII.
11. ISCII is related to Indian scripts.
12. Unicode code point of `A = U+0041`.
13. ASCII value of `A` = 65.
14. ASCII value of `a` = 97.
14. ASCII value of `0` = 48.
15. Base64 is encoding, not encryption.

Q1. **How many characters are represented by standard ASCII**?
- [ ] A. 64
- [x] B. **128**
- [ ] C. 256
- [ ] D. 512

> ***Standard ASCII uses `7 bits`, so `2⁷ = 128` characters***.

Q2. **ASCII code of uppercase letter 'A' in decimal** is:
- [ ] A. 97
- [x] B. **65**
- [ ] C. 48
- [ ] D. 90

> ***Uppercase A = 65 decimal, hexadecimal 41***.

Q3. Which **character encoding standard was developed by IBM**?
- [ ] A. ASCII
- [ ] B. Unicode
- [x] C. **EBCDIC**
- [ ] D. UTF-8

> ***EBCDIC stands for Extended Binary Coded Decimal Interchange Code and was developed by IBM***.

Q4. Which **Unicode encoding uses 1 to 4 bytes**?
- [x] A. **`UTF-8`**
- [ ] B. `UTF-32`
- [ ] C. ASCII
- [ ] D. EBCDIC

> ***`UTF-8` is variable-length and uses between 1 and 4 bytes per code point***.

Q5. Which **encoding is backward-compatible with ASCII**?
- [x] A. **`UTF-8`**
- [ ] B. `UTF-32`
- [ ] C. EBCDIC
- [ ] D. `UTF-16`

> ***`UTF-8` preserves the same byte values as ASCII for the first 128 characters***.

Q6. **Unicode code point of uppercase 'A'** is:
- [ ] A. `U+0097`
- [x] B. **`U+0041`**
- [ ] C. `U+0061`
- [ ] D. `U+0048`

> ***Unicode assigns `U+0041` to uppercase A***.

Q7. Which **encoding uses a fixed 4 bytes per code point**?
- [ ] A. UTF-8
- [ ] B. UTF-16
- [x] C. **`UTF-32`**
- [ ] D. ASCII

> ***`UTF-32` uses `32 bits`, equivalent to `4 bytes`, for each code point***.

Q8. **ISCII is mainly associated with**:
- [ ] A. Chinese characters only
- [x] B. **Indian scripts**
- [ ] C. Greek characters only
- [ ] D. Binary arithmetic

> ***ISCII stands for Indian Script Code for Information Interchange.***

Q9. Which of the following is **NOT encryption**?
- [ ] A. AES
- [ ] B. RSA
- [x] C. **Base64**
- [ ] D. 3DES

> ***Base64 is a data encoding method, not an encryption algorithm***.


Q10. The **ASCII decimal value of lowercase 'a'** is:
- [ ] A. 65
- [ ] B. 90
- [x] C. **97**
- [ ] D. 122

> ***Lowercase a = 97. The difference between uppercase A (65) and lowercase a (97) is 32***.


</details>

---  
</details>
<!------------Character Encoding---------------->


---
Digital System and Character Encoding.
