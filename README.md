# 🎓 Student Information Management System (SIMS)

A professional, highly modular **C-based Management System** designed with an architecture-driven topology to process student academic logs, performance metrics, and in-memory database indexing. This project showcases strict adherence to procedural software design, custom memory string libraries, functional encapsulation, and defensive programming essential for **Systems Programming** and **Embedded Data Logging**.

---

## 🛠️ Software Architecture & Design Patterns
- **Language Standard:** ANSI C (100% Type-Safe) with deep modular decoupling.
- **Architectural Pattern:** Layered State-Machine architecture separating user control orchestration, data operations, and infrastructure libraries.
- **Object-Oriented in C:** Encapsulated design pattern where each domain maintains independent control of its parameters via discrete translation units (`.c` and `.h`).

---

## 📁 Repository Structure Topology

The physical layout mapping mirrors the internal Visual Studio Filter structure for seamless navigation and maintenance:

```text
Student_Information_Management_System/
├── Student_Information_Management_System_v1/
│   ├── APP/                # Application Orchestration Layer
│   │   ├── App.c           # Implements the master loop & system state machine
│   │   └── App.h           # Main program interface routing declarations
│   ├── String_L/           # Custom String Infrastructure & Data Types
│   │   ├── String.c        # Vulnerability-free text parsing & processing engines
│   │   ├── String.h        # Secure string manipulation interfaces
│   │   └── My Typedef.h    # Standard environment typedef overrides & student structs
│   ├── System/             # Database Management Engine
│   │   ├── System.c        # Core CRUD data mutations (Add, View, Edit, Remove)
│   │   └── System.h        # Database structures, constants & operational boundaries
│   ├── main.c              # Application bootstrap entry point (invokes App_System)
│   └── .gitignore          # Production build artifact filtering configuration
└── Student_Information_Management_System_v1.sln  # Visual Studio Solution Workspace
```

---

## 🔀 Deep System Logic Flowchart

The diagram below details the operational runtime loop, conditional routing paths, and underlying data flow boundaries handled by the system controller:

```mermaid
graph TD
    A([Bootstrap: main]) --> B[Invoke App_System Engine]
    B --> C[Render Administrative Console GUI Menu]
    C --> D{Capture User Choice Action}
    
    %% Option 1: Create
    D -- "Choice == 1" --> E[Add Student Interface]
    E --> E1[Scan and Parse New UID]
    E1 --> E2{Is UID Already Assigned?}
    E2 -- "Yes (Collision)" --> E3[Raise System Alarm: DUPLICATE_ID] --> C
    E2 -- "No (Unique)" --> E4[Scan Name & Academic Grades]
    E4 --> E5{Validate Grade Constraints 0-100}
    E5 -- "Invalid Bounds" --> E6[Raise System Alarm: INVALID_RANGE] --> C
    E5 -- "Valid Bounds" --> E7[Commit Entry to Memory Database Array] --> C

    %% Option 2: Read All
    D -- "Choice == 2" --> F[View All Students Engine]
    F --> F1{Is DB Buffer Empty?}
    F1 -- "Yes" --> F2[Display Alert: DATABASE_EMPTY] --> C
    F1 -- "No" --> F3[Iterate Buffer and Render Tabular Output] --> C

    %% Option 3: Search
    D -- "Choice == 3" --> G[Search Record by Target UID]
    G --> G1[Execute Lookup Array Search Loop]
    G1 --> G2{Index Reference Found?}
    G2 -- "No Match" --> G3[Display Alert: RECORD_NOT_FOUND] --> C
    G2 -- "Match Found" --> G4[Extract Data Segment & Print to Console] --> C

    %% Option 4: Update
    D -- "Choice == 4" --> H[Update Record Engine]
    H --> H1[Locate Target Reference Index by UID]
    H1 --> H2{Reference Registered?}
    H2 -- "No" --> G3
    H2 -- "Yes" --> H3[Scan New Values & Run Bounds Assessment]
    H3 --> H4{Pass Validation?}
    H4 -- "No" --> E6
    H4 -- "Yes" --> H5[Over-write Cached Properties in Memory Block] --> C

    %% Option 5: Delete
    D -- "Choice == 5" --> I[Delete Record Engine]
    I --> I1[Locate Target Reference Index by UID]
    I1 --> I2{Reference Registered?}
    I2 -- "No" --> G3
    I2 -- "Yes" --> I3[Shift Memory Arrays to Over-write Index Block]
    I3 --> I4[Decrement Master Database Size Indicator Counter] --> C

    %% Option 6: Terminate
    D -- "Choice == 6" --> K[Graceful Session Termination]
    K --> L([De-allocate Engine and Return 0])

    style A fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#2196F3,stroke:#333,stroke-width:1px,color:#fff
    style D fill:#FF9800,stroke:#333,stroke-width:2px,color:#fff
    style L fill:#f44336,stroke:#333,stroke-width:2px,color:#fff
```

---

## 🧠 Functional Component Breakdowns

### 1. Application Layer (`APP/`)
Provides high-level abstraction. `App_System()` coordinates console rendering, state persistence loops, and serves as the translation layer between raw input commands and execution hooks inside the system core.

### 2. Core Engine Layer (`System/`)
The database kernel. Implements stable, predictive memory operations. It handles the low-level data structures representing student entities, keeps tracking of the active indexes, and manages memory manipulation patterns without introducing fragmentation or memory corruption.

### 3. Utility Infrastructure Layer (`String_L/`)
Implements customized, safety-centric primitives via `My Typedef.h` and optimized string handling functions. This module avoids generic memory leaks and memory overrun conditions typical of unprotected native tracking libraries.

---

## 🧪 Exhaustive Quality Verification Matrix (Test Suite)

The system was subjected to rigorous deterministic boundary verification checks encompassing normal runtime parameters (**Happy Paths**) and explicit error injection tracking (**Edge Cases**):

| Test Case ID | Test Target Domain | Input Conditions Provided | Expected Software State / Code | Pass/Fail |
| :--- | :--- | :--- | :--- | :---: |
| **TC_SIMS_001** | Database Insertion | Unique UID, Formatted Name, Valid Grade (85) | `SUCCESS` -> Entry Appended | ✅ Pass |
| **TC_SIMS_002** | Collision Prevention | Attempt to insert an already assigned UID token | `ERROR_DUPLICATE_ID` -> Abort | ✅ Pass |
| **TC_SIMS_003** | Overflow Grade Bounds | Assign a negative metric or input > 100 (e.g., 105) | `ERROR_INVALID_RANGE` -> Abort | ✅ Pass |
| **TC_SIMS_004** | Global Empty Buffer | Invoke "View All Records" before any insertion | `ALERT_DATABASE_EMPTY` -> Notify | ✅ Pass |
| **TC_SIMS_005** | ID Lookup Match | Search for a valid, previously registered student UID | Returns exact matched entity metadata | ✅ Pass |
| **TC_SIMS_006** | ID Lookup Fault | Search for an unassigned random UID integer | `ALERT_RECORD_NOT_FOUND` -> Notify | ✅ Pass |
| **TC_SIMS_007** | Mutable Property Change | Input valid modifications for a registered record | Entry properties mutated inside cache | ✅ Pass |
| **TC_SIMS_008** | Entity Deletion | Request deletion of an active student record | Record erased, memory array shifted | ✅ Pass |
| **TC_SIMS_009** | Deletion Fault | Attempt to remove a non-existent UID reference | `ERROR_RECORD_NOT_FOUND` -> Abort | ✅ Pass |

---

## 🚀 Installation, Compilation & Launch

1. Pull the remote repository workspace down to your local machine:
   ```bash
   git clone https://github.com
   ```
2. Open the solution layout master workspace `Student_Information_Management_System_v1.sln` inside **Microsoft Visual Studio**.
3. Rebuild the solution environment.
4. Execute `Ctrl + F5` to fire up the native interactive console administration terminal dashboard.
