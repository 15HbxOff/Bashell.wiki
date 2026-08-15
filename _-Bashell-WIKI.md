# 🎛️ Welcome to the >_ Bashell WIKI

Welcome to the official documentation for **Bashell**. This wiki provides everything you need to know to run Bashell scripts, install external modules, and understand its core syntax.

---

## 🛠️ What is Bashell & How it works
**Bashell** bridges the gap between terminal scripting and full-featured programming. 
* **The Goal**: It brings the power, variables, loops, and logic of a language like Python, but wraps it completely inside the familiar syntax of **Bash and Batch**.
* **How it works**: Bashell reads your source files, parses the custom syntax, and executes the logic efficiently. It is built to be an open ecosystem where anyone can plug in their own features.

---

## 👤 Project Origins
This entire language, its interpreter/compiler, and its core design are built and maintained by **a single 16-year-old developer**. This repository runs entirely on pure passion, late-night coding, and one single PC. 

---

## 💻 CLI Commands (How to Run & Manage)

Bashell comes with a built-in Command Line Interface (CLI) to run your code and manage external APIs or modules.

### Running a script
To execute a `.bashell` (or your custom extension) script, open your terminal and run:
```bash
bsh run script.bsh
```

### Module & API Management
Bashell allows you to expand its core capabilities using external modules without violating its AGPL-3.0 license.

* **To install a module or API:**
  ```bash
  bsh install https//github.com/repository_module_link
  ```
* **To remove a module:**
  ```bash
  bsh uninstall module_name
  ```
* **To list all active modules:**
  ```bash
  bsh list
  ```

---

## 📝 Syntax Preview

Here is a quick look at how Bashell looks compared to standard programming. It uses a hybrid Bash/Batch feeling but behaves like a real programming language:

```bash

# var
set bsh.var; variable_name = value

# Hello World / console message
echo "Hello, World!"

# function
$func function_name() {
      #-- you'r code here
}

# If , else , elif

if bsh; condition:
   #-- you'r code here
elif bsh; condition:
   #-- you'r code here
else bsh:
   #-- you"r code here

# for
$for #-- you'r code here

# while

loops condition:
      #-- you'r code here
```

---

## 📸 Visual Previews

*(To add screenshots of your language running in your terminal, replace the placeholder links below with your uploaded image URLs)*

### 1. Bashell executing a script in the terminal
![Bashell Execution Preview](https://github.com)

### 2. Installing an external API module via CLI
![Bashell Module Install Preview](https://github.com)

---

## 📖 Going Further
* Ready to write your first program? Head over to the **[learn_bashell.md guide](https://github.com)** inside the repository for a complete syntax tutorial.
* Encountered a bug? Please open an issue in the **Issues** tab.
