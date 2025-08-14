# Labrirint Scape Algorithm

## 📌 Overview
This project implements a **labirint solver in Java** using a combination of **stack** and **queue** data structures.
The solver navigates mazes provided as text files, demonstrating classical algorithms for pathfinding and backtracking.

The codebase is organized into clear packages (coordinates, maze operations, stack, queue, and cloning).

---

## ⚙️ Requirements
- **Java JDK 8+**
- Any terminal or IDE (IntelliJ, Eclipse, NetBeans, VS Code)

---

## 🚀 How to Compile and Run
### 1) Compile
From the repository root:
```
javac program/**/*.java
```

### 2) Run
```bash
java program.Main <path_to_test_file>
```

Example:
```bash
java program.Main testes/teste1.txt
```

---

## 📜 Input Format
- `#` → Wall  
- `S` → Start (must be on a border)  
- `E` → End (must be on a border)  
- (space) → Free path

**Example from `teste1.txt`:**
```
#######
E#    #
## ## #
# ## ##
#     #
### # #
#S#####
```

---

## 🧪 Test Cases
Use the sample files in `testes/` (`teste1.txt` … `teste10.txt`) to validate the solver.

---

## 📄 License
Licensed under the **MIT License**. See [LICENSE](LICENSE) for details.
