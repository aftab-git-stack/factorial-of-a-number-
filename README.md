# FACTORIAL-OF-A-NUMBER
# FACTORIAL OF A NUMBER USING 8051 (Keil)

## AIM
To write and execute an Assembly language program to perform the factorial of a number using 8051 Keil.

---

## APPARATUS REQUIRED
- Personal computer with Keil software

---

## ALGORITHM
1. **Start**
2. **Input**: Read the number `n`.
3. **Initialize**:
   - Store the input number in register `R0`.
4. **Loop**:
   - Decrement `R0` by 1.
   - Multiply the accumulator value with `R0`.
   - Repeat until `R0` reaches 1.
5. **Output**: Store the factorial result in memory location `4501H`.
6. **End**

---

## FLOWCHART

<img width="506" height="525" alt="image" src="https://github.com/user-attachments/assets/f3b47187-6f0f-490c-8704-f2973cb2b276" />

---

## PROGRAM

```asm
ORG 0000H
MOV DPTR,#4500H
MOVX A,@DPTR
MOV R0,A
INC DPTR
ACALL FACTORIAL
MOVX @DPTR,A
SJMP THIN

FACTORIAL:
DEC R0
CJNE R0,#01H,PRODUCT
SJMP THICK

PRODUCT:
MOV B,R0
MUL AB
ACALL FACTORIAL

THICK:
RET

THIN:
RET

END
```

## OUTPUT

**Sample Input:**

```text
Memory Location 4500H = 05H
```

**Calculation:**

```text
5! = 5 × 4 × 3 × 2 × 1
   = 120
```

**Expected Output:**

```text
Memory Location 4501H = 78H
Decimal Output = 120
```

(Keil output screenshot can be inserted here)

---

## MANUAL CALCULATIONS

Given number = 5

\[
5! = 5 \times 4 \times 3 \times 2 \times 1
\]

\[
5! = 120
\]

Converting decimal to hexadecimal:

\[
120_{10} = 78_{16}
\]

Therefore,

**Final Output = 78H (120 in decimal)**

---

## RESULT

Thus, the factorial of a number was calculated and executed successfully using 8051 Keil.
