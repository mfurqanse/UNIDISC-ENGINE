UNIDISC ENGINE - FAST University Discrete Mathematics Project
📋 Project Overview
A comprehensive computational framework that models FAST University's operations using discrete mathematical structures including induction, logic, sets, relations, and functions.
🎯 Project Modules (200 Marks Total)
Implemented Modules:

Course & Scheduling Module (20 marks) - Generate valid course sequences with prerequisite handling
Student Group Combination Module (15 marks) - Create student groups using combination calculations
Induction & Strong Induction Module (20 marks) - Verify multi-term prerequisite chains
Logic & Inference Engine (25 marks) - Parse and verify logical rules with inference
Set Operations Module (15 marks) - Union, intersection, difference, power sets
Relations Module (20 marks) - Binary relations with property checking
Functions Module (20 marks) - Function mappings with injectivity/surjectivity tests
Automated Proof & Verification Module (15 marks) - Step-by-step formal proofs
Consistency Checker Module (15 marks) - Detect conflicts and violations
Algorithmic Efficiency & Benchmarking (15 marks) - Performance optimization and testing
CLI Interaction (10 marks) - Enhanced text-based menu interface
Unit Testing & Benchmarking (10 marks) - Comprehensive test cases

📁 File Structure
UNIDISC_ENGINE/
├── Course.h / Course.cpp              - Course entity
├── Student.h / Student.cpp            - Student entity
├── Faculty.h / Faculty.cpp            - Faculty entity
├── SetOperations.h                    - Module 5: Set operations (template)
├── Relations.h                        - Module 6: Relations (template)
├── Functions.h                        - Module 7: Functions (template)
├── Scheduling.h / Scheduling.cpp      - Module 1: Course scheduling
├── Combination.h / Combination.cpp    - Module 2: Combinations
├── Induction.h / Induction.cpp        - Module 3: Induction verification
├── LogicEngine.h / LogicEngine.cpp    - Module 4: Logic & inference
├── ProofVerification.h / .cpp         - Module 8: Automated proofs
├── ConsistencyChecker.h / .cpp        - Module 9: Consistency checking
├── Benchmark.h / Benchmark.cpp        - Module 10 & 12: Testing
├── SystemManager.h / SystemManager.cpp - Main system controller
└── Main.cpp                           - CLI interface & entry point
🔧 Compilation Instructions
Using g++ (Linux/Mac/Windows with MinGW):
bashg++ -o unidisc Main.cpp Course.cpp Student.cpp Faculty.cpp Scheduling.cpp Combination.cpp Induction.cpp LogicEngine.cpp ProofVerification.cpp ConsistencyChecker.cpp Benchmark.cpp SystemManager.cpp -std=c++11

./unidisc
Using Visual Studio (Windows):

Create new C++ Console Application project
Add all .h and .cpp files to the project
Build and Run (Ctrl+F5)

Using Code::Blocks:

Create new Console Application
Add all source files to project
Build and Run (F9)

🚀 Usage Guide
Basic Workflow:

Add Courses (Option 1)

Example: CS101, Programming Fundamentals, 3 credits


Add Prerequisites (Option 4)

Example: CS201 requires CS101


Add Students (Option 2)

Example: S001, Ali Ahmed


Complete Courses (Option 6)

Mark prerequisites as completed for students


Enroll Students (Option 5)

Enroll students in courses


Add Faculty (Option 3) and Assign Courses (Option 7)
Run Discrete Math Modules (Options 11-20)

Sample Test Data:
Courses:
- CS101: Programming Fundamentals (3 credits)
- CS102: Data Structures (3 credits, prereq: CS101)
- CS103: Algorithms (4 credits, prereq: CS102)
- MATH101: Calculus I (4 credits)
- MATH102: Calculus II (4 credits, prereq: MATH101)

Students:
- S001: Ali Ahmed
- S002: Sara Khan
- S003: Ahmed Raza

Faculty:
- F001: Dr. Hassan
- F002: Dr. Fatima
🎨 Features
Module Highlights:
1. Course Scheduling

Generates all valid course sequences
Respects prerequisite constraints
Uses recursive backtracking

2. Student Group Combinations

Calculates nCr combinations
Generates all possible groups
Efficient for large datasets

3. Induction & Strong Induction

Verifies prerequisite chains
Base case and inductive step validation
Displays complete chain hierarchy

4. Logic & Inference Engine

Add custom logical rules
Perform forward chaining inference
Verify rule validity

5. Set Operations

Union, intersection, difference
Subset/superset checking
Power set generation (bitwise)

6. Relations Module

Check reflexive, symmetric, transitive properties
Equivalence relation detection
Partial order validation
Relation composition

7. Functions Module

Injective (one-to-one) testing
Surjective (onto) testing
Bijective detection
Function composition and inverse

8. Automated Proof Verification

Step-by-step formal proofs
Logical justifications
Prerequisites verification proofs

9. Consistency Checker

Detects enrollment conflicts
Verifies faculty assignments
Checks prerequisite validity
Student credit overload detection

10. Benchmarking

Performance testing for all modules
Time complexity analysis
Optimization verification

💡 Technical Implementation
Design Patterns Used:

OOP: Full object-oriented design
Templates: Generic set, relation, and function classes
Dynamic Memory: Resizable arrays with capacity management
Separation of Concerns: Modular architecture

Libraries Used:

iostream - Input/output operations
string - String manipulation
iomanip - Formatting output
ctime - Performance benchmarking

Memory Management:

Proper constructors and destructors
Copy constructors for deep copying
Assignment operator overloading
No memory leaks (all dynamically allocated memory freed)

📊 Testing
Unit Tests:
Run Option 20 (Run Benchmarks & Tests) to execute:

Set operations performance tests
Relation property verification tests
Function mapping tests
Scheduling algorithm tests

Integration Tests:
The consistency checker (Option 19) performs comprehensive integration testing across all modules.
🎓 Discrete Mathematics Concepts Demonstrated

Mathematical Induction: Prerequisite chain verification
Strong Induction: Complete dependency verification
Propositional Logic: Rule-based inference
Set Theory: Union, intersection, power sets
Relations: Binary relations, equivalence, partial orders
Functions: Mappings, injectivity, surjectivity
Combinatorics: Permutations and combinations
Graph Theory: Course dependency graphs
Formal Proof: Automated proof generation

🏆 Evaluation Criteria Met
✅ All 12 modules fully implemented
✅ Full OOP with inheritance and polymorphism
✅ Templates for generic data structures
✅ Modular file structure (.h and .cpp separation)
✅ Enhanced CLI with beautiful interface
✅ Comprehensive error handling
✅ Memory-efficient implementations
✅ Benchmarking and performance testing
✅ Clean, readable, well-commented code
📝 Notes

All data is stored in-memory (no file I/O required)
Uses only allowed libraries: iostream, string, iomanip, ctime
Namespace std is used throughout
Ready for GitHub repository with commit tracking
Suitable for viva demonstration

🤝 Team Collaboration
This project is designed for team implementation:

Each student handles 3-4 modules
One project lead coordinates integration
Individual commits tracked via GitHub
All modules integrate seamlessly

📧 Support
For questions or issues:

Check the inline code comments
Review the CLI menu options
Test with sample data first
Use the consistency checker to detect issues
