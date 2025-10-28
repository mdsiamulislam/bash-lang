# 🐚 **Bash Notes – The Bourne Again Shell**

---

## 🧭 **What is Bash?**

**Bash (Bourne Again SHell)** is a command-line interpreter for Unix/Linux systems.
It lets you **run commands, automate tasks, and write shell scripts** to control system behavior.

* **Full Form:** Bourne Again Shell
* **File Extension:** `.sh`
* **Run Command:** `bash filename.sh` or `./filename.sh`

---

## 🧩 **Shell vs Bash Shell**

| Term           | Description                                                                                                      |
| -------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Shell**      | Any command-line interface used to interact with the operating system (like Bash, Zsh, Fish, etc.).              |
| **Bash Shell** | A specific type of shell — the most common on Linux and macOS — providing scripting and automation capabilities. |

---

## ⚙️ **Practical Uses of Bash**

| Role                      | Common Uses                                                         |
| ------------------------- | ------------------------------------------------------------------- |
| **System Administrators** | Automate tasks, manage users, monitor processes, schedule backups.  |
| **Developers**            | Build automation, testing, deployment, and data processing scripts. |

---

## 🧾 **Printing and Basic Syntax**

```bash
#!/bin/bash   # Shebang line, defines interpreter
echo "Hello World"   # Prints text to the terminal
```

💡 **Note:** `echo` is used to print messages or variable values.

Example:

```bash
name="Sumaiya"
echo "Hello, $name!"
```

Output:

```
Hello, Sumaiya!
```

---

## 📁 **Common Linux Commands**

### 🧱 `ls` – List Directory Contents

| Option | Description                                                |
| ------ | ---------------------------------------------------------- |
| `-l`   | Long listing format (shows permissions, owner, size, date) |
| `-a`   | Include hidden files                                       |
| `-h`   | Human-readable sizes (e.g., KB, MB)                        |
| `-t`   | Sort by modification time                                  |
| `-r`   | Reverse order                                              |
| `-R`   | List subdirectories recursively                            |
| `-S`   | Sort by file size                                          |
| `-1`   | One file per line                                          |
| `-d`   | Show directories only                                      |
| `-F`   | Append indicator like `/` for folders                      |

---

### 📂 `cd` – Change Directory

| Command | Meaning                      |
| ------- | ---------------------------- |
| `cd ..` | Move up one directory        |
| `cd ~`  | Go to home directory         |
| `cd -`  | Switch to previous directory |
| `cd /`  | Go to root directory         |

---

### 📍 `pwd` – Print Working Directory

| Option | Description                              |
| ------ | ---------------------------------------- |
| `-L`   | Logical path (default, follows symlinks) |
| `-P`   | Physical path (ignores symlinks)         |

---

### 🗣️ `echo` – Display Text or Variables

| Option | Description                                  |
| ------ | -------------------------------------------- |
| `-n`   | Do not add a new line                        |
| `-e`   | Interpret special characters like `\n`, `\t` |
| `-E`   | Disable escape sequences (default)           |

Example:

```bash
echo -e "Hello\nWorld"
```

Output:

```
Hello
World
```

---

### 📖 `cat` – Display or Combine Files

| Option | Description                   |
| ------ | ----------------------------- |
| `-n`   | Number all lines              |
| `-b`   | Number only non-blank lines   |
| `-s`   | Suppress repeated empty lines |
| `-v`   | Show non-printing characters  |

---

### 📑 `cp` – Copy Files or Directories

| Option | Description                       |
| ------ | --------------------------------- |
| `-r`   | Copy directories recursively      |
| `-i`   | Ask before overwriting            |
| `-u`   | Copy only if source is newer      |
| `-v`   | Verbose – show files being copied |

---

### 🚚 `mv` – Move or Rename Files

| Option | Description                  |
| ------ | ---------------------------- |
| `-i`   | Ask before overwrite         |
| `-u`   | Move only if source is newer |
| `-v`   | Verbose output               |

---

### 🗑️ `rm` – Remove Files or Directories

| Option | Description                       |
| ------ | --------------------------------- |
| `-r`   | Remove directories recursively    |
| `-i`   | Confirm before deleting each file |
| `-f`   | Force delete without confirmation |
| `-v`   | Show deleted items                |

---

### 📝 `touch` – Create or Update Files

| Option | Description                   |
| ------ | ----------------------------- |
| `-a`   | Update access time only       |
| `-m`   | Update modification time only |
| `-t`   | Set a custom timestamp        |
| `-c`   | Do not create file if missing |

---

### 📦 `mkdir` – Create New Directories

| Option | Description                                |
| ------ | ------------------------------------------ |
| `-p`   | Create parent directories as needed        |
| `-v`   | Display message for each directory created |
| `-m`   | Set permissions for directory              |

---

## 🧮 **Variables**

```bash
#!/bin/bash
txt="Hello World"
echo "Hi, this is $txt"

num1=5
num2=10
sum=$((num1 + num2))
difference=$((num2 - num1))
product=$((num1 * num2))
quotient=$((num2 / num1))

echo "Sum: $sum, Difference: $difference, Product: $product, Quotient: $quotient"
```

---

## 🍎 **Arrays**

```bash
fruits=("apple" "banana" "cherry")
echo "First fruit: ${fruits[0]}"
echo "All fruits: ${fruits[@]}"
```

---

## 🔢 **Operators**

### Comparison (Numbers)

| Operator | Meaning               |
| -------- | --------------------- |
| `-eq`    | Equal                 |
| `-ne`    | Not equal             |
| `-lt`    | Less than             |
| `-le`    | Less than or equal    |
| `-gt`    | Greater than          |
| `-ge`    | Greater than or equal |

---

### String Comparison

| Operator | Meaning                    |
| -------- | -------------------------- |
| `=`      | Equal                      |
| `!=`     | Not equal                  |
| `<`      | Less than (ASCII order)    |
| `>`      | Greater than (ASCII order) |

---

### Arithmetic

| Symbol | Meaning        |
| ------ | -------------- |
| `+`    | Addition       |
| `-`    | Subtraction    |
| `*`    | Multiplication |
| `/`    | Division       |
| `%`    | Modulus        |

> For advanced math (like powers), use:

```bash
echo "2^3" | bc
```

---

### Logical

| Operator | Meaning |   |    |
| -------- | ------- | - | -- |
| `&&`     | AND     |   |    |
| `        |         | ` | OR |
| `!`      | NOT     |   |    |

---

### File Test Operators

| Operator | Test              |
| -------- | ----------------- |
| `-e`     | File exists       |
| `-d`     | Directory exists  |
| `-f`     | Regular file      |
| `-s`     | File is not empty |

---

## 🔁 **Conditional Statements**

### 🧠 If Statement

```bash
num=15
if [ $num -gt 10 ]; then
  echo "Number is greater than 10"
fi
```

### If-Else

```bash
num=8
if [ $num -gt 10 ]; then
  echo "Number is greater than 10"
else
  echo "Number is 10 or less"
fi
```

### If-Elif-Else

```bash
num=10
if [ $num -gt 10 ]; then
  echo "Greater than 10"
elif [ $num -eq 10 ]; then
  echo "Exactly 10"
else
  echo "Less than 10"
fi
```

---

## 🔄 **Loops**

### For Loop

```bash
for i in {1..5}; do
  echo "Iteration $i"
done
```

### While Loop

```bash
count=1
while [ $count -le 5 ]; do
  echo "Count is $count"
  ((count++))
done
```

### Until Loop

```bash
count=1
until [ $count -gt 5 ]; do
  echo "Count is $count"
  ((count++))
done
```

---

## 🧨 **Break and Continue**

```bash
for i in {1..5}; do
  if [ $i -eq 3 ]; then
    continue
  fi
  echo "Number $i"
  if [ $i -eq 4 ]; then
    break
  fi
done
```

---

## 🧩 **Functions**

### Simple Function

```bash
my_function() {
  echo "Hello, World!"
}
my_function
```

### Function with Parameters

```bash
greet() {
  local name=$1
  echo "Hello, $name!"
}
greet "Alice"
```

### Function with Return Value

```bash
add() {
  local sum=$(($1 + $2))
  echo $sum
}
result=$(add 5 3)
echo "The sum is $result"
```

---

## 🧠 **Summary Table**

| Concept   | Example                      | Description            |
| --------- | ---------------------------- | ---------------------- |
| Variable  | `name="Sumaiya"`             | Stores data            |
| Array     | `arr=(1 2 3)`                | Stores multiple values |
| Condition | `[ $a -gt $b ]`              | Logical test           |
| Loop      | `for i in ...; do ...; done` | Repeats code           |
| Function  | `myfunc() { ... }`           | Reusable code block    |
