# Day 01 – Number Systems and Boolean Algebra

**Domain:** Digital Electronics  
**Learning Track:** VLSI Engineering  
**Topics:** Number Systems, Number Conversions, 1's and 2's Complement, Binary Arithmetic, Boolean Algebra and De Morgan's Laws.

---

# 1. Overview

Digital electronics forms the foundation of VLSI design. Digital circuits operate using two logical states, represented as binary 0 and 1.

These states correspond to LOW and HIGH voltage ranges in electronic circuits.

Understanding number systems and Boolean algebra is essential for designing digital circuits, writing RTL code, understanding processor arithmetic and optimizing hardware.

### Learning Objectives

- Understand binary, decimal, octal and hexadecimal number systems.
- Perform conversions between different number systems.
- Understand 1's complement and 2's complement.
- Understand signed and unsigned number representations.
- Learn binary arithmetic and overflow.
- Understand fundamental Boolean operations.
- Apply Boolean algebra laws to simplify logic expressions.
- Understand De Morgan's laws.
- Connect Boolean expressions to digital hardware and Verilog.

---

# 2. Concept

## 2.1 Number Systems

A number system is a method of representing numbers using a set of digits and a base (radix).

The base determines the number of unique digits used in that number system.

| Number System | Base | Allowed Digits |
|---|---:|---|
| Binary | 2 | 0, 1 |
| Decimal | 10 | 0–9 |
| Octal | 8 | 0–7 |
| Hexadecimal | 16 | 0–9, A–F |

### A. Decimal Number System

- Base: 10
- Uses digits from 0 to 9.
- Each position represents a power of 10.

Example:

```text
(253)10

= 2 × 10^2 + 5 × 10^1 + 3 × 10^0

= 200 + 50 + 3

= 253
```

### B. Binary Number System

- Base: 2
- Uses only 0 and 1.
- Each position represents a power of 2.

Example:

```text
(1011)2

= 1 × 2^3 + 0 × 2^2 + 1 × 2^1 + 1 × 2^0

= 8 + 0 + 2 + 1

= (11)10
```

**Important terminology:**

- Bit: One binary digit.
- Nibble: 4 bits.
- Byte: 8 bits.
- Word: A processor-dependent data width, commonly 16, 32 or 64 bits.

### C. Octal Number System

- Base: 8
- Uses digits from 0 to 7.
- Each position represents a power of 8.

Example:

```text
(25)8

= 2 × 8^1 + 5 × 8^0

= 16 + 5

= (21)10
```

### D. Hexadecimal Number System

- Base: 16
- Uses digits 0–9 and letters A–F.

| Decimal | Hexadecimal |
|---:|---|
| 0–9 | 0–9 |
| 10 | A |
| 11 | B |
| 12 | C |
| 13 | D |
| 14 | E |
| 15 | F |

Example:

```text
(2F)16

= 2 × 16^1 + 15 × 16^0

= 32 + 15

= (47)10
```

**Why is hexadecimal important?**

Hexadecimal provides a compact representation of binary numbers.

Example:

```text
Binary:       11111111
Hexadecimal:  FF
```

One hexadecimal digit represents exactly four binary bits.

This makes hexadecimal useful for representing memory addresses, register values and machine-level data.

---

## 2.2 Number System Conversions

### A. Decimal to Binary

**Method:** Repeated division by 2.

Example: Convert 25 from decimal to binary.

| Division | Quotient | Remainder |
|---|---:|---:|
| 25 / 2 | 12 | 1 |
| 12 / 2 | 6 | 0 |
| 6 / 2 | 3 | 0 |
| 3 / 2 | 1 | 1 |
| 1 / 2 | 0 | 1 |

Read the remainders from bottom to top.

```text
25 in decimal = 11001 in binary
```

### B. Binary to Decimal

Multiply each binary digit by its corresponding power of 2.

Example:

```text
(11010)2

= 1 × 2^4 + 1 × 2^3 + 0 × 2^2 + 1 × 2^1 + 0 × 2^0

= 16 + 8 + 0 + 2 + 0

= (26)10
```

### C. Binary to Octal

Group binary digits into sets of three, starting from the right.

Example:

```text
Binary: 1101011

Grouping: 001 101 011

001 = 1
101 = 5
011 = 3

Answer: (153)8
```

### D. Binary to Hexadecimal

Group binary digits into sets of four, starting from the right.

Example:

```text
Binary: 10111100

Grouping: 1011 1100

1011 = B
1100 = C

Answer: (BC)16
```

### Conversion Shortcuts

| Conversion | Method |
|---|---|
| Decimal to Binary | Repeated division by 2 |
| Binary to Decimal | Positional weights of powers of 2 |
| Binary to Octal | Group 3 bits |
| Octal to Binary | Convert each octal digit into 3 bits |
| Binary to Hexadecimal | Group 4 bits |
| Hexadecimal to Binary | Convert each hexadecimal digit into 4 bits |

---

## 2.3 1's Complement

1's complement is obtained by inverting every bit.

Rules:

- 0 becomes 1.
- 1 becomes 0.

Example:

```text
Original:       10110010
1's Complement: 01001101
```

Historically, 1's complement was used for signed number representation.

It has two representations of zero:

```text
Positive zero: 00000000
Negative zero: 11111111
```

This is one of its disadvantages.

---

## 2.4 2's Complement

2's complement is obtained by:

1. Taking the 1's complement.
2. Adding 1 to the result.

Example: Find the 2's complement of 00000101.

**Step 1: Take 1's complement**

```text
Original:       00000101
1's Complement: 11111010
```

**Step 2: Add 1**

```text
  11111010
+ 00000001
-----------
  11111011
```

Therefore:

```text
2's Complement = 11111011
```

This represents -5 in 8-bit 2's complement.

### Why is 2's Complement Preferred?

- It has only one representation of zero.
- It simplifies signed arithmetic.
- Addition and subtraction can use the same adder hardware.
- It avoids the end-around carry correction required by 1's complement.

### Signed 2's Complement Range

For an N-bit signed number:

```text
Minimum = -2^(N-1)

Maximum =  2^(N-1) - 1
```

For 8 bits:

```text
Minimum = -2^7 = -128

Maximum =  2^7 - 1 = 127
```

Therefore, the range is:

```text
-128 to +127
```

### Signed vs Unsigned Representation

| Representation | 8-bit range |
|---|---|
| Unsigned | 0 to 255 |
| Signed 2's complement | -128 to 127 |

---

## 2.5 Binary Arithmetic and Overflow

Binary arithmetic follows the same basic principles as decimal arithmetic.

### Binary Addition Rules

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

### Example: 8-bit Overflow

Given an 8-bit register:

```text
A = 11111111
```

Add 1:

```text
  11111111
+ 00000001
-----------
 100000000
```

The mathematical result requires 9 bits.

However, an 8-bit register can store only 8 bits.

The most significant carry bit is discarded.

Therefore:

```text
Stored result = 00000000
```

For unsigned arithmetic:

```text
255 + 1 = 256
```

But the 8-bit stored result is 0.

This is called wraparound in fixed-width arithmetic.

**Important:** Overflow does not mean that the result is always zero. It depends on the operands and the width of the register.

---

# 3. Boolean Algebra

Boolean algebra is the mathematical foundation of digital logic circuits.

Boolean variables can have only two possible values:

```text
A = 0 or 1
```

### Notation Used Throughout This Repository

| Operation | Notation | Meaning |
|---|---|---|
| AND | A.B | Both inputs must be 1 |
| OR | A + B | At least one input must be 1 |
| NOT | A' | Inverts the input |
| XOR | A XOR B | Inputs are different |

## 3.1 AND Operation

Expression:

```text
Y = A.B
```

The output is 1 only when both inputs are 1.

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## 3.2 OR Operation

Expression:

```text
Y = A + B
```

The output is 1 when at least one input is 1.

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

## 3.3 NOT Operation

Expression:

```text
Y = A'
```

NOT operation inverts the input.

| A | Y |
|---|---|
| 0 | 1 |
| 1 | 0 |

---

## 3.4 Important Boolean Algebra Laws

These laws are frequently used to simplify logic expressions.

| Law | Expression |
|---|---|
| Identity | A + 0 = A |
| Identity | A.1 = A |
| Null | A + 1 = 1 |
| Null | A.0 = 0 |
| Idempotent | A + A = A |
| Idempotent | A.A = A |
| Complement | A + A' = 1 |
| Complement | A.A' = 0 |
| Involution | (A')' = A |
| Commutative | A + B = B + A |
| Associative | A + (B + C) = (A + B) + C |
| Distributive | A.(B + C) = A.B + A.C |
| Absorption | A + A.B = A |
| Absorption | A.(A + B) = A |

---

## 3.5 De Morgan's Laws

De Morgan's laws are important for simplifying Boolean expressions and understanding NAND/NOR implementations.

### First Law

Complement of AND becomes OR with complemented inputs.

```text
(A.B)' = A' + B'
```

### Second Law

Complement of OR becomes AND with complemented inputs.

```text
(A + B)' = A'.B'
```

### Important Understanding

When applying De Morgan's law:

1. Complement each individual input.
2. Change AND to OR or OR to AND.
3. Apply the transformation to the expression that is actually complemented.

Do not introduce an extra complement that is not present in the original expression.

---

# 4. Implementation – Solved Boolean Problems

The following problems were solved during the Day 1 practice session.

## Exercise 1

Simplify:

```text
Y = A + A.B
```

**Solution:**

Take A common:

```text
Y = A.(1 + B)
```

Since:

```text
1 + B = 1
```

Therefore:

```text
Y = A.1

Y = A
```

**Final Answer: Y = A**

**Law used:** Absorption Law.

## Exercise 2

Simplify:

```text
Y = A.(A + B)
```

**Solution:**

Apply distributive law:

```text
Y = A.A + A.B
```

Since:

```text
A.A = A
```

```text
Y = A + A.B
```

Using absorption law:

```text
Y = A
```

**Final Answer: Y = A**

## Exercise 3

Simplify:

```text
Y = (A.B)'
```

Using De Morgan's first law:

```text
Y = A' + B'
```

**Final Answer: Y = A' + B'**

## Exercise 4

Simplify:

```text
Y = A.B + A.B'
```

Take A common:

```text
Y = A.(B + B')
```

Using complement law:

```text
B + B' = 1
```

Therefore:

```text
Y = A.1

Y = A
```

**Final Answer: Y = A**

## Exercise 5

Simplify:

```text
Y = (A + B)(A + B')
```

Expand:

```text
Y = A.A + A.B' + A.B + B.B'
```

Using:

```text
A.A = A
B.B' = 0
```

```text
Y = A + A.B' + A.B
```

Using absorption law:

```text
Y = A
```

**Final Answer: Y = A**

## Exercise 6 – Majority Function

Simplify:

```text
Y = A.B + A.C + B.C
```

This expression represents a majority function.

The output is 1 when at least two of the three inputs are 1.

The expression is already minimal in its standard Sum of Products form.

```text
Final Answer:

Y = A.B + A.C + B.C
```

It is not equivalent to:

```text
Y = A.B.C
```

**Example:**

For:

```text
A = 1
B = 1
C = 0
```

Original expression:

```text
Y = (1.1) + (1.0) + (1.0)

Y = 1 + 0 + 0

Y = 1
```

But:

```text
A.B.C = 1.1.0 = 0
```

Therefore, the two expressions are not equivalent.

## Exercise 7 – De Morgan's Law

Simplify:

```text
Y = (A.B + A.C)'
```

Apply De Morgan's law:

```text
Y = (A.B)'.(A.C)'
```

Apply De Morgan's law again:

```text
Y = (A' + B').(A' + C')
```

Expand:

```text
Y = A'.A' + A'.C' + A'.B' + B'.C'
```

Since:

```text
A'.A' = A'
```

Using absorption:

```text
Y = A' + B'.C'
```

**Final Answer:**

```text
Y = A' + B'.C'
```

## Exercise 8 – Additional Interview Problem

Simplify:

```text
Y = A.B + A.B' + C
```

Take A common:

```text
Y = A.(B + B') + C
```

Since:

```text
B + B' = 1
```

```text
Y = A.1 + C
```

Therefore:

```text
Y = A + C
```

**Final Answer: Y = A + C**

---

# 5. Practical RTL Implementation

Consider the Boolean expression:

```text
Y = A.B + A.C
```

### Verilog Implementation – Original Expression

```verilog
module boolean_demo (
    input  wire A,
    input  wire B,
    input  wire C,
    output wire Y
);

assign Y = (A & B) | (A & C);

endmodule
```

### Simplified Implementation

Using distributive law:

```text
Y = A.(B + C)
```

Verilog:

```verilog
module boolean_demo (
    input  wire A,
    input  wire B,
    input  wire C,
    output wire Y
);

assign Y = A & (B | C);

endmodule
```

Both implementations represent the same Boolean function.

### Practical Verification Task

- Create both implementations.
- Simulate all eight possible input combinations.
- Compare the outputs.
- Verify that both implementations produce identical results.

**Tools planned:** Icarus Verilog and GTKWave.

---

# 6. Engineering Relevance

Understanding number systems and Boolean algebra is essential in VLSI because digital hardware operates on binary data and implements logic functions using gates and transistors.

### Applications in Digital Design

| Concept | Engineering Application |
|---|---|
| Binary numbers | Digital data representation |
| Hexadecimal | Memory addresses and register debugging |
| 2's complement | Signed arithmetic in processors |
| Binary addition | Adders and ALUs |
| Overflow | Fixed-width arithmetic and counters |
| Boolean algebra | Logic circuit design |
| De Morgan's laws | NAND/NOR-based logic implementation |
| Boolean simplification | Logic optimization |

### Connection to RTL Design

Boolean expressions are translated into RTL code using Verilog or SystemVerilog.

Synthesis tools interpret RTL and generate hardware structures using available standard-cell libraries.

Boolean optimization can help reduce:

- Logic gate count.
- Hardware area.
- Switching activity.
- Propagation delay.

Actual implementation results depend on the target technology library and synthesis constraints.

---

# 7. Interview Questions and Answers

## Q1. Why do digital circuits use binary instead of decimal?

**Answer:**

Digital circuits use binary because electronic components, particularly transistors, can reliably represent two distinct logic states: 0 and 1.

Binary simplifies circuit implementation, improves noise immunity and makes logical operations easier to implement using digital gates.

Binary also supports arithmetic operations, including addition and subtraction. Signed arithmetic can be efficiently implemented using 2's complement.

## Q2. Why is 2's complement preferred over 1's complement?

**Answer:**

2's complement is preferred because it has only one representation of zero, provides a larger negative-number range than 1's complement and allows addition and subtraction to be implemented using the same binary adder.

It also avoids the end-around carry correction required in 1's complement arithmetic.

## Q3. What is the difference between a bit and a byte?

**Answer:**

A bit is the smallest unit of digital information and can represent either 0 or 1.

A byte consists of 8 bits and is commonly used to represent data and memory capacity.

- 4 bits = 1 nibble.
- 8 bits = 1 byte.

## Q4. Why is hexadecimal widely used in hardware debugging?

**Answer:**

Hexadecimal provides a compact and readable representation of binary data. Each hexadecimal digit represents exactly four bits, making it easier to inspect memory addresses, register values and hardware signals.

Example:

```text
Binary:       11111111
Hexadecimal:  FF
```

## Q5. How does Boolean simplification help reduce hardware area?

**Answer:**

Boolean simplification reduces the complexity of logic expressions, which can reduce the number of gates and transistors required.

This can reduce silicon area, switching power and potentially propagation delay.

## Q6. What happens when 1 is added to 11111111 in an 8-bit unsigned register?

**Answer:**

Binary addition:

```text
  11111111
+ 00000001
-----------
 100000000
```

The result requires 9 bits, but the register can store only 8 bits.

The most significant carry bit is discarded.

Therefore:

```text
Stored result = 00000000
```

This is fixed-width wraparound.

The unsigned value 255 + 1 mathematically equals 256, but the stored 8-bit result is zero.

---

# 8. Additional Interview Notes

### Important Number System Facts

- Binary base = 2.
- Decimal base = 10.
- Octal base = 8.
- Hexadecimal base = 16.
- 1 nibble = 4 bits.
- 1 byte = 8 bits.
- 8-bit unsigned range = 0 to 255.
- 8-bit signed 2's complement range = -128 to 127.

### Important Boolean Laws

```text
Absorption:       A + A.B = A

Complement:       A + A' = 1

Identity:         A + 0 = A

De Morgan 1:      (A.B)' = A' + B'

De Morgan 2:      (A + B)' = A'.B'
```

### Common Mistakes to Avoid

1. Confusing a nibble with a byte.
2. Confusing signed and unsigned number ranges.
3. Assuming 2's complement prevents overflow.
4. Introducing an additional complement when applying De Morgan's law.
5. Assuming that a simplified Boolean expression is always faster after synthesis.

---

# 9. What I Learned ⭐

1. Understood why binary is fundamental to digital electronics and VLSI.
2. Learned the four major number systems and their conversions.
3. Understood how 1's complement and 2's complement work.
4. Learned signed and unsigned number representations.
5. Understood binary arithmetic and fixed-width overflow.
6. Learned the fundamental Boolean operations: AND, OR and NOT.
7. Practised Boolean simplification using distributive, absorption and complement laws.
8. Applied De Morgan's laws to simplify logic expressions.
9. Understood the connection between Boolean algebra and hardware implementation.
10. Explored how Boolean expressions are represented in Verilog RTL.

---

# 10. References

- [Neso Academy – Digital Electronics](https://www.youtube.com/@nesoacademy)
- [All About Circuits – Digital Circuits](https://www.allaboutcircuits.com/textbook/digital/)
- [HDLBits – Verilog Practice](https://hdlbits.01xz.net/wiki/Main_Page)
- [IEEE 1800 SystemVerilog Standard](https://standards.ieee.org/ieee/1800/7743/)

---

**Progress:** Day 01 Completed

**Next Topic:** Logic Gates and Truth Tables

*This documentation is part of my structured VLSI Engineering learning journey, covering digital design fundamentals, RTL development, verification and ASIC engineering.*