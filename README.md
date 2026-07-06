# 🎓 Student Information Management System (SIMS)

[![Release](https://img.shields.io/github/v/release/Mahmoud976/STM32-Smart-Car-Parking-System)](https://github.com/Mahmoud976/Student_Information_Management_System/releases/tag/v1.0.0
)

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)


A highly optimized, production-grade **C-based Management System** driven by a customized infrastructure backend. This project features a **complete bare-metal implementation of the standard C string and memory library (`string.h`) from scratch** combined with a robust **Binary Object-File Database System**. It demonstrates deep competence in translation unit architecture, pointer arithmetic, static tracking, and defensive input validation crucial for **Embedded Systems**, automotive software, and high-reliability programming.

---

## 🛠️ Software Architecture & Design Framework
- **Language Standard:** ANSI C (100% Type-Safe Structure Matrix).
- **Core Design Goal:** Zero dependency on external standard C text utilities (`<string.h>`). Every single dynamic string processing manipulation inside the system runs through proprietary verified algorithms.
- **Project Design:** Object-Oriented design patterns implemented in standard C (Encapsulation via independent modules using independent `.c` and `.h` translation units).
- **Data Persistence:** In-memory cached operations integrated with dynamic Binary File I/O stream serialization.

---

## 📁 Repository Structure Topology

The physical layout layout mirrors the underlying project source structure within the environment:

```text
Student_Information_Management_System/
├── Student_Information_Management_System_v1/
│   ├── APP/                # Application Orchestration Layer
│   │   ├── App.c           # Master execution switch loop & interactive console UI
│   │   └── App.h           # Core system state configurations
│   ├── String_L/           # Proprietary Infrastructure & Custom C-Standard Library
│   │   ├── String.c        # In-house implementation of memory & string operations (Zero string.h)
│   │   ├── String.h        # Exposed custom prototypes with explicit type-safety guards
│   │   └── My Typedef.h    # Environment basic data-types overrides and core structs
│   ├── System/             # Database Core Management Logic
│   │   ├── System.c        # Student binary storage handling & CRUD logic mutations
│   │   └── System.h        # Student record configuration data-structures & course matrices
│   ├── main.c              # Application bootstrap routine (triggers App_System)
│   └── .gitignore          # Production environment file system filter (Toptal template)
└── Student_Information_Management_System_v1.sln  # Visual Studio Solution File
```

---

## 🔀 Deep System Logic Flowcharts

### 1. Master Application Flowchart (`App.c`)
The following diagram tracks the runtime execution loop, command decoding sequence, and dynamic module interactions controlled by `App_System()`:

```mermaid
graph TD
    A([Bootstrap: main.c]) --> B[Invoke App_System Loop]
    B --> C[Render Administrative Console GUI Menu]
    C --> D{Capture Choice 1-11}
    
    %% Option 1: Manual Input
    D -- "1" --> E[Add Student Manually] --> E1[Scan Record Values from Stdin]
    E1 --> E2[Parse Name Input via custom my_strcspn] --> E3{Add_Student_Manually}
    E3 -- F_OK --> S1[Print: Student added successfully] --> C
    E3 -- Error --> Err1[Print: Error adding student] --> C

    %% Option 2: File Handling
    D -- "2" --> F[Add Students From File] --> F1[Scan Target Filename String]
    F1 --> F2{Add_Student_From_File}
    F2 -- F_OK --> S2[Print: Students imported successfully] --> C
    F2 -- Error --> Err2[Print: Error importing students] --> C

    %% Option 3: Search ID
    D -- "3" --> G[Find Student By ID] --> G1{Find_Student_By_ID}
    G1 -- F_OK --> G2[Invoke Print_Student] --> C
    G1 -- Error --> Err3[Print: Student not found] --> C

    %% Option 4: Search Name
    D -- "4" --> H[Find Student By First Name] --> H1{Find_Student_By_First_Name}
    H1 -- F_OK --> H2[Output Matched Records Profile] --> C
    H1 -- Error --> Err4[Print: No students found with that first name] --> C

    %% Option 5: Filter Course
    D -- "5" --> I[Get Students By Course] --> I1{Get_Students_By_Course}
    I1 -- F_OK --> I2[Render Multi-Student Grade Table] --> C
    I1 -- Error --> Err5[Print: No students found in this course] --> C

    %% Option 6 & 7: Mutations
    D -- "6" --> J[Update Student Engine] --> J1{Update_Student} --> C
    D -- "7" --> K[Delete Single Student] --> K1{Delete_Student} --> C
    
    %% Option 8, 9 & 10: DB Control
    D -- "8" --> L[Show All Students] --> L1{Show_All_Students} --> C
    D -- "9" --> M[Delete All Students Safely] --> M1{Delete_All_Students_Safe} --> C
    D -- "10" --> N[Restore DB from Backup] --> N1{Restore_Student_DB} --> C
    
    %% Exit
    D -- "11" --> O([Exit Session: Break Loop])
    D -- Default --> CD[Print: Invalid Choice] --> C

    style A fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style D fill:#FF9800,stroke:#333,stroke-width:2px,color:#fff
    style O fill:#f44336,stroke:#333,stroke-width:2px,color:#fff
```

### 2. Core Database Mechanism Flowchart (`System.c`)
This flowchart details the low-level binary parsing and validation checks occurring within the structural database layer:

```mermaid
graph TD
    %% System Initialization
    StartInit([Call: System_Init]) --> OpenInit[fopen: Students_Information.db with ab+]
    OpenInit --> CheckInit{Is fptr NULL?}
    CheckInit -- Yes --> RetFileError[Return: F_FILE_OPEN_ERROR]
    CheckInit -- No --> CloseInit[fclose fptr & Guarantee Existence] --> RetOK[Return: F_OK]

    %% Add Student From File
    StartFile([Call: Add_Student_From_File]) --> CheckParam{import_file NULL?}
    CheckParam -- Yes --> RetNotOK[Return: F_NOT_OK]
    CheckParam -- No --> OpenImport[Open import_file with r & db with ab+]
    OpenImport --> LoopLine{fgets: Read Line by Line}
    
    %% Parsing Loop
    LoopLine -- Line Found --> ResetStruct[my_memset Student Struct to 0]
    ResetStruct --> ParseID[Extract ID via my_strtok & atoi]
    ParseID --> CheckDupDB[Scan DB for ID Collision]
    CheckDupDB --> ParseName[Extract First/Last Name via my_strncpy]
    ParseName --> ParseGPA[Extract & Validate GPA 0.0 to 4.0]
    ParseGPA --> ParseCourses[Loop my_strtok: Validate & Filter Course IDs]
    ParseCourses --> FinalCheck{Duplicate ID OR Invalid Course OR Count Mismatch?}
    
    FinalCheck -- Yes (Errors) --> PrintSkip[Print Error Status & Skip Line] --> LoopLine
    FinalCheck -- No (Valid) --> WriteDB[fwrite: Append Student Struct to DB File] --> LoopLine
    
    LoopLine -- EOF --> CloseFiles[fclose Both Files] --> PrintComp[Print: Import completed] --> RetStatus[Return: status]

    %% Add Student Manually
    StartManual([Call: Add_Student_Manually]) --> OpenManual[Open DB with ab & rb]
    OpenManual --> CheckDupManual{fread Loop: Does ID Exist & Active?}
    CheckDupManual -- Yes --> RetExists[Return: F_ID_ALREADY_EXISTS]
    CheckDupManual -- No --> WriteManual[fwrite: Append Struct to DB File] --> CloseManual[fclose Files] --> RetOK2[Return: F_OK]

    style StartInit fill:#00BCD4,stroke:#333,stroke-width:2px,color:#fff
    style StartFile fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style StartManual fill:#9C27B0,stroke:#333,stroke-width:2px,color:#fff
    style RetFileError fill:#f44336,stroke:#333,stroke-width:1px,color:#fff
```

---

## 🧠 Core Algorithms & Validation Logics

### 1. Binary Object Database Engine (`System/`)
Instead of storing records as vulnerable, slow-parsing plain text, the engine utilizes dynamic raw binary streams (`Students_Information.db`). It commits and extracts whole sequential memory blocks using `fwrite` and `fread` mapped directly to `sizeof(Student_t)`. This achieves hardware logging determinism equivalent to **EEPROM Flash Memory Logging**.

### 2. Comma-Separated Token Verification (`Add_Student_From_File`)
A robust transactional parsing pipeline that acts as a gatekeeper for incoming file data:
- **Tokenization:** Calls the custom `my_strtok` to extract fields.
- **GPA Bounds Constraints:** Validates if `GPA` is strictly within academic range boundaries `[0.0f - 4.0f]`.
- **Course Integrity Filters:** Screens isolated course sequences to prevent duplicate entries for a single student profile and automatically rejects misconfigured input records to protect runtime stability.

### 3. Advanced Custom Text Utilities (`String_L/`)
- **Stateful Parsing (`my_strtok`):** Employs an internal context tracker (`static char* next`) allowing continuous multi-module phrase segmentation without risking pointer decay or scope leakage.
- **Safe Boundary Truncation (`my_strncpy` / `my_strcspn`):** Custom functions substitute dangerous legacy string buffers to systematically strip newline formatting characters and enforce null-termination (`'\0'`), preventing buffer overflow vulnerabilities.

---

## 🧪 Exhaustive Quality Verification Matrix (Test Suite)

The system components were verified using a precise, deterministic test suite covering core operations, constraint enforcement, and exceptional error branches to prove absolute runtime predictability and data integrity:

### 1. System Module & Binary DB Validation (`System.c`)

| Test Case ID | Monitored Target Routine | Inputs / Simulation Conditions | Expected Return Status / Log Output | Pass/Fail |
| :--- | :--- | :--- | :--- | :---: |
| **TC_SYS_001** | `System_Init` | First system boot (DB file does not exist) | Returns `F_OK` -> Creates blank `Students_Information.db` | ✅ Pass |
| **TC_SYS_002** | `Add_Student_From_File` | Pass a `NULL` pointer as a file path | Returns `F_NOT_OK` -> Safety guard triggers | ✅ Pass |
| **TC_SYS_003** | `Add_Student_From_File` | Provide non-existing filename or path | Returns `F_FILE_OPEN_ERROR` -> Aborts operation | ✅ Pass |
| **TC_SYS_004** | `Add_Student_From_File` | Parse row with invalid GPA out of bounds (e.g., `4.5` or `-0.5`) | Logs: `"Invalid GPA [Value] for student ID [ID]"` -> Row Ignored | ✅ Pass |
| **TC_SYS_005** | `Add_Student_From_File` | Parse row with invalid expected course count (`> MAX_COURSES`) | Logs: `"Invalid expected course count [Count]"` -> Row Ignored | ✅ Pass |
| **TC_SYS_006** | `Add_Student_From_File` | Parse row with out-of-range Course ID (`< 1` or `> MAX_COURSE_ID`) | Logs: `"Invalid course ID [Course_ID]"` -> Course Skipped | ✅ Pass |
| **TC_SYS_007** | `Add_Student_From_File` | Parse row with redundant identical courses (e.g., `5, 5`) | Logs: `"Duplicate course [Course_ID]"` -> Deduplication Guard | ✅ Pass |
| **TC_SYS_008** | `Add_Student_From_File` | Parse row with duplicate ID already active in the Database file | Logs: `"Skipping student ID [ID] due to errors: - Duplicate ID"` | ✅ Pass |
| **TC_SYS_009** | `Add_Student_Manually` | Insert pointer pointing to `NULL` block structure | Returns `F_NOT_OK` -> Pointer protection guard | ✅ Pass |
| **TC_SYS_010** | `Add_Student_Manually` | Manual commit with a completely unique Student ID reference | Returns `F_OK` -> Struct serialized and written to DB | ✅ Pass |
| **TC_SYS_011** | `Add_Student_Manually` | Manual commit with an ID already allocated and active in binary DB | Returns `F_ID_ALREADY_EXISTS` -> Data integrity lock | ✅ Pass |

### 2. Application Control & UI Router Validation (`App.c`)

| Test Case ID | Interface Choice Option | Runtime Scenario Triggered | Expected UI Behavior & Response Logs | Pass/Fail |
| :--- | :--- | :--- | :--- | :---: |
| **TC_APP_001** | `Choice == 1` (Manual Input) | Successful completion of sequential manual entry | Console output: `"Student added successfully."` | ✅ Pass |
| **TC_APP_002** | `Choice == 2` (File Import) | All comma-separated records inside text file are valid | Console output: `"Students imported successfully."` | ✅ Pass |
| **TC_APP_003** | `Choice == 3` (Find ID) | Input an existing registered Student ID integer | Invokes `Print_Student()` -> Renders mapped profile table | ✅ Pass |
| **TC_APP_004** | `Choice == 3` (Find ID) | Input an unassigned/inactive Student ID integer | Console output: `"Student not found."` | ✅ Pass |
| **TC_APP_005** | `Choice == 4` (Find Name) | Input a name string not found anywhere in system cache | Console output: `"No students found with that first name."` | ✅ Pass |
| **TC_APP_006** | `Choice == 5` (Get Course) | Query a Course ID that has zero student profiles enrolled | Console output: `"No students found in this course."` | ✅ Pass |
| **TC_APP_007** | `Choice == 6` (Update) | Attempt to update details of an unregistered Student ID | Console output: `"Student not found."` | ✅ Pass |
| **TC_APP_008** | `Choice == 7` (Delete Single) | Attempt to remove an unregistered Student ID from system | Console output: `"Student not found."` | ✅ Pass |
| **TC_APP_009** | `Choice == 8` (Show All) | Trigger master list display when database array contains zero records | Console output: `"No active students to display."` | ✅ Pass |
| **TC_APP_010** | `Choice == 9` (Wipe DB) | Safe global deletion invoked by administrative choice | Console output: `"All students deleted successfully."` | ✅ Pass |
| **TC_APP_011** | `Choice == 10` (Restore) | Request structural runtime rollback from local backup sector | Console output: `"Database restored from backup successfully."` | ✅ Pass |
| **TC_APP_012** | `Choice == Invalid` | Enter integer out of range or characters (e.g., `12` or `abc`) | Console output: `"Invalid choice. Please try again."` | ✅ Pass |

---

## 🚀 Compilation & Deployment Guidelines

1. Pull the remote repository workspace layout to your workstation machine:
   ```bash
   git clone https://github.com
   ```
2. Open `Student_Information_Management_System_v1.sln` inside **Microsoft Visual Studio**.
3. Rebuild the solution environment (`Ctrl + Shift + B`).
4. Execute `Ctrl + F5` to compile, link, and invoke the native interactive console administration terminal dashboard.

---

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author
**Mahmoud Saleh**
* Embedded Systems Engineer
* [GitHub Profile](https://github.com/Mahmoud976)
* [LinkedIn Profile](https://www.linkedin.com/in/mahmoud-m-saleh/)

