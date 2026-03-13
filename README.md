### Title: X86/64 ALP to Convert 5-Digit BCD Number to Equivalent HEX Number

## 1. Student Information

* **Name:** Shinde Veena Vinod
* **Roll No.:** CO2137
* **Title:** Write X86/64 ALP to convert a **5-digit BCD number into its equivalent HEX number**.

---

# 2. Objective

To write an **x86-64 Assembly Language Program** that accepts a **BCD number from the user** and converts it into its **equivalent hexadecimal number**.

---

# 3. Problem Statement

Develop an assembly program that:

1. Accepts a **BCD number (entered as ASCII digits)**.
2. Converts the **ASCII digits into a decimal number**.
3. Converts the **decimal number into hexadecimal representation**.
4. Displays the hexadecimal equivalent.

---

# 4. System Requirements

* **Processor Architecture:** x86-64
* **Assembler:** NASM
* **Operating System:** Linux
* **Linker:** `ld`

---

# 5. Tools Used

* NASM Assembler
* Linux Terminal
* GNU Linker

---

# 6. Algorithm

### Step 1: Display Input Message

Display the message **"Enter 4 digit BCD number:"**.

### Step 2: Accept Input

Read **4 ASCII digits** from the user.

### Step 3: Convert ASCII to Decimal

1. Initialize **RAX = 0**.
2. For each digit:

   * Convert ASCII to numeric value by subtracting `'0'`.
   * Multiply the current result by **10**.
   * Add the new digit to the result.

Example:

```
"1234" → 1234
```

### Step 4: Convert Decimal to HEX

1. Set **divisor = 16**.
2. Repeatedly divide the decimal value by **16**.
3. Store the **remainders**.
4. Convert remainders to ASCII HEX characters:

   * `0–9` → `'0'–'9'`
   * `10–15` → `'A'–'F'`

### Step 5: Display Result

Print the message **"Equivalent HEX number:"** and display the HEX digits.

### Step 6: Exit Program

Terminate using the **exit system call**.

---

# 7. System Calls Used

| System Call | Number | Purpose           |
| ----------- | ------ | ----------------- |
| read        | 0      | Accept input      |
| write       | 1      | Display output    |
| exit        | 60     | Terminate program |

A **macro `scall`** is used to simplify system calls.

---

# 8. Data Structures

### Data Section

Stores:

* Input prompt message
* Output result message

### BSS Section

Stores:

* `num` → Input BCD digits
* `hex` → Resulting HEX digits

---

# 9. Program Flow

```
Start
 ↓
Display message
 ↓
Read BCD number
 ↓
ASCII → Decimal conversion
 ↓
Decimal → HEX conversion
 ↓
Display HEX result
 ↓
Exit
```

---

# 10. Example

### Input

```
Enter 4 digit BCD number: 1234
```

### Conversion

```
Decimal: 1234
Hexadecimal: 04D2
```

### Output

```
Equivalent HEX number: 04D2
```

---

# 11. Compilation and Execution

### Assemble

```bash
nasm -f elf64 bcd_to_hex.asm
```

### Link

```bash
ld -o bcd_to_hex bcd_to_hex.o
```

### Run

```bash
./bcd_to_hex
```

---

# 12. Conclusion

This program demonstrates:

* **ASCII to Decimal conversion**
* **Decimal to HEX conversion**
* Use of **division operations in assembly**
* Implementation of **Linux system calls using macros**

It helps in understanding **number system conversion and low-level programming in x86-64 Assembly Language**.
