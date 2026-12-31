<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1D4ED8,50:1E3A8A,100:0B1220&amp;height=200&amp;section=header&amp;text=Student%20Information%20Management%20System&amp;fontSize=46&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=38&amp;desc=A%20binary-file%20database%20and%20its%20own%20string%20library%2C%20in%20C&amp;descSize=19&amp;descAlignY=62" width="100%" alt="Student Information Management System"/>

<a href="https://github.com/Mahmoud976/Student_Information_Management_System">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;pause=1100&amp;color=2563EB&amp;center=true&amp;vCenter=true&amp;width=920&amp;height=40&amp;lines=Seventeen+string+functions+written+from+scratch;Records+as+fixed+size+binary+blocks%2C+not+text;Logical+delete%2C+backup+and+restore+built+in" alt="Typing animation"/>
</a>

<br/>

![C](https://img.shields.io/badge/C-ANSI%20C-1D4ED8?style=for-the-badge&logo=c&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-v143%20toolset-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-binary%20record%20file-0EA5E9?style=for-the-badge)
![std](https://img.shields.io/badge/string.h-not%20used-6B7280?style=for-the-badge)

![Kind](https://img.shields.io/badge/kind-course%20project-1D4ED8?style=flat-square)
![Interface](https://img.shields.io/badge/interface-console%20menu-8957E5?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-2EA44F?style=flat-square)

<br/>

<table align="center">
<tr>
<td align="center"><h2>11</h2><sub>menu<br/>operations</sub></td>
<td align="center"><h2>17</h2><sub>string functions<br/>written from scratch</sub></td>
<td align="center"><h2>784</h2><sub>lines in the<br/>database module</sub></td>
<td align="center"><h2>10</h2><sub>courses in<br/>the enum</sub></td>
<td align="center"><h2>0</h2><sub>external<br/>dependencies</sub></td>
</tr>
</table>

<br/>

**[Overview](#overview) · [Where the code is](#sources) · [Architecture](#architecture) · [Record format](#record) · [Menu](#menu) · [Import format](#import) · [String library](#strings) · [Status codes](#codes) · [Build](#build) · [Limits](#limits) · [Layout](#layout) · [Author](#author)**

</div>

<br/>

<a id="overview"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Overview&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Overview"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=2563EB&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=One+record+struct%2C+written+and+read+as+a+whole+block" alt="Section subtitle"/>
</div>

A console student records system built to show two things: that a database can be a plain binary file when the record is a fixed-size struct, and that the string handling underneath it can be written by hand instead of taken from `<string.h>`.

Students are added one at a time or imported from a comma-separated file. Records are searched by ID, by first name and by course, updated in place, deleted logically, and the whole file can be backed up, cleared and restored. The interface is a numbered menu; every operation returns a status code from one enum.

### 📇 Project card

| | |
|---|---|
| 🏷 **Type** | Course project, data structures and file handling in C |
| 🧰 **Toolchain** | Microsoft Visual Studio, `v143`, MSVC |
| 💾 **Storage** | `Students_Information.db`, a binary file of `Student_t` blocks |
| 🧵 **Interface** | 11-option console menu |
| 🧩 **Own code** | 17 string and memory functions, no `<string.h>` |
| 📜 **Licence** | MIT |

<br/>

<a id="sources"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Where%20the%20Code%20Is&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Where the Code Is"/>
</div>

The eight source files and `Data.txt` sit in the repository root, next to the solution. The project file refers to them as `..\Student_Information_Management_System\App.c` and so on, which resolves back to this same folder as long as the repository keeps its name:

```text
Student_Information_Management_System/          <- clone here
├── Student_Information_Management_System_v1.sln
├── Student_Information_Management_System_v1.vcxproj
├── App.c      App.h
├── System.c   System.h
├── String.c   String.h
├── My_Typedef.h
├── main.c
└── Data.txt
```

> [!NOTE]
> The same sources are also kept in the master's archive, [Master_Embedded_Systems → Projects/First_Term/Student_Information_Management_System](https://github.com/Mahmoud976/Master_Embedded_Systems/tree/main/Projects/First_Term/Student_Information_Management_System), together with the technical report for the project. The description below was read from these files.

<br/>

<a id="architecture"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Architecture&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Architecture"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=2563EB&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=Three+modules%2C+one+record+struct%2C+one+file" alt="Section subtitle"/>
</div>

```mermaid
flowchart TD
    MAIN["main.c<br/>calls App_System()"] --> APP["App.c<br/>menu, prompts, switch on 1-11"]
    APP --> SYS["System.c<br/>CRUD, validation, backup, restore"]
    SYS --> STR["String.c<br/>17 hand-written string functions"]
    SYS -->|"fwrite / fread<br/>whole Student_t"| DB[("Students_Information.db")]
    SYS -->|"copy"| BK[("Backup_Students_Information.db")]
    APP -->|"option 2"| IMP["Data.txt<br/>comma-separated import"]

    style MAIN fill:#1D4ED8,color:#fff
    style APP fill:#2563EB,color:#fff
    style SYS fill:#3B82F6,color:#fff
    style STR fill:#0EA5E9,color:#fff
```

| Module | Lines | Responsibility |
|---|---:|---|
| `App.c` | 149 | The menu loop, the prompts, and the switch that routes each choice to the system layer |
| `System.c` | 784 | Every database operation, plus the two `static` helpers `Is_ID_In_DB` and `Backup_Student_DB` |
| `String.c` | 441 | The string and memory functions the rest of the code calls instead of the C library |
| `main.c` | 4 | Calls `App_System()` and returns |

<br/>

<a id="record"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20Record%20and%20the%20File&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The Record and the File"/>
</div>

One student is one struct, and one struct is one write:

```c
typedef struct
{
    uint32_t id;                     /* unique student ID            */
    char     first_name[50];
    char     last_name[50];
    float    GPA;
    uint8_t  courses[10];            /* course IDs, 1..10            */
    uint8_t  course_count;           /* how many are in use          */
    bool     is_active;              /* logical delete flag          */
} Student_t;
```

Because the size is fixed, the file needs no parser and no index: record *n* is at offset `n * sizeof(Student_t)`, so `fread`/`fwrite` of one struct moves exactly one student. That is why an update rewrites the file in place rather than patching text.

| Field | Type | Rule enforced on import |
|---|---|---|
| `id` | `uint32_t` | must not already exist as an active record |
| `first_name`, `last_name` | 50 bytes each | truncated to 49 characters plus terminator |
| `GPA` | `float` | rejected outside `0.0` to `4.0` |
| `courses[]`, `course_count` | up to 10 IDs | count must be 1 to 10, each ID 1 to 10, no duplicates |
| `is_active` | `bool` | set to 1 on insert; cleared by delete |

<br/>

<a id="menu"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20Menu&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The Menu"/>
</div>

| # | Operation | Function | Notes |
|:-:|---|---|---|
| 1 | Add student manually | `Add_Student_Manually` | reads ID, names, GPA, then each course ID |
| 2 | Add students from file | `Add_Student_From_File` | validates every row, skips bad ones, prints why |
| 3 | Find by ID | `Find_Student_By_ID` then `Print_Student` | prints the full record |
| 4 | Find by first name | `Find_Student_By_First_Name` | prints every match |
| 5 | Get students by course | `Get_Students_By_Course` | iterates the file, filters on `courses[]` |
| 6 | Update student | `Update_Student` | rewrites the record in place |
| 7 | Delete single student | `Delete_Student` | sets `is_active = 0`, keeps the bytes |
| 8 | Show all students | `Show_All_Students` | active records only |
| 9 | Delete all students | `Delete_All_Students_Safe` | backs up first, then truncates the file |
| 10 | Restore from backup | `Restore_Student_DB` | copies the backup over the database |
| 11 | Exit | — | returns from `App_System` |

Delete is logical: the record stays in the file and every reader skips it when `is_active` is false. Option 9 is the only operation that really empties the file, and it takes a backup first so option 10 can bring the data back.

<br/>

<a id="import"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20Import%20Format&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The Import Format"/>
</div>

One student per line, comma separated, no header row:

```text
id,first_name,last_name,GPA,course_count,course_1,...,course_n
```

```text
1,Ahmed,Ali,3.45,3,1,3,5
2,Mohamed,Salah,3.80,2,2,4
3,Sara,Hassan,3.20,4,1,2,6,8
5,mahmoud,saleh,3.9,6,1,2,3,4,5,6
```

`Data.txt` in the archive ships with that sample, including a deliberately repeated ID 5 further down the file, which is what the duplicate check is for. A rejected row never stops the import: the reason is printed (`Invalid GPA 4.50 for student ID 7`, `Duplicate course 5`, and so on) and the next line is read.

The tokenizer is the project's own `my_strtok`, which keeps its position in a `static` pointer between calls, the way the standard function does.

<br/>

<a id="strings"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20String%20Library&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The String Library"/>
</div>

`String.c` implements the subset of the C library the system needs, under `my_` names, so the code base never includes `<string.h>`:

| Group | Functions |
|---|---|
| Memory | `my_memcpy`, `my_memset`, `my_memcmp` |
| Length and search | `my_strlen`, `my_chinstr`, `my_strchr`, `my_strrchr`, `my_strstr`, `my_strpbrk` |
| Span | `my_strspn`, `my_strcspn` |
| Copy and join | `my_strcpy`, `my_strncpy`, `my_strcat`, `my_strncat` |
| Tokenising and transform | `my_strtok`, `my_strxfrm` |

The headers still pull in `<stdio.h>`, `<stdlib.h>` and `<stdbool.h>`, so this is a replacement for the string functions, not a freestanding build.

<br/>

<a id="codes"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Status%20Codes&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Status Codes"/>
</div>

Every database function returns `F_Return_t`:

| Code | Meaning |
|---|---|
| `F_OK` | the operation completed |
| `F_NOT_OK` | generic failure, including a null argument |
| `F_FILE_OPEN_ERROR` | the database or import file could not be opened |
| `F_FILE_READ_ERROR` | a read from the file failed |
| `F_FILE_WRITE_ERROR` | a write to the file failed |
| `F_ID_ALREADY_EXISTS` | the ID is already in use by an active record |
| `F_ID_NOT_FOUND` | no active record with that ID |
| `F_FNAME_NOT_FOUND` | no record with that first name |
| `F_COURSE_NOT_FOUND` | no student registered for that course |
| `F_FILE_IS_EMPTY` | the database holds no active records |

<br/>

<a id="build"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Build%20and%20Run&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Build and Run"/>
</div>

```bash
git clone https://github.com/Mahmoud976/Student_Information_Management_System.git
```

Open `Student_Information_Management_System_v1.sln` in Visual Studio, `Ctrl + Shift + B` builds, `Ctrl + F5` runs. There is no copy step: the project's `..\Student_Information_Management_System\` paths point back at the repository root when the clone folder keeps that name.

With GCC, build the four files directly:

```bash
cc -std=gnu11 -o sims main.c App.c System.c String.c
./sims
```

Verified with GCC 11.4 on x86-64 Linux: 0 errors, 51 warnings (mostly format-specifier and implicit-declaration notes), and the sessions below were run from that build.

### A recorded session

Add a student by hand, then find the same record by ID:

```text
Enter your choice: 1
Enter student details:
ID: 101
First Name: Ali
Last Name: Hassan
GPA: 3.5
Number of courses: 2
Course 1: 1
Course 2: 3
Student added successfully.

Enter your choice: 3
Enter Student ID: 101

=============================================================================================================
ID             : 101
Name           : Ali Hassan
GPA            : 3.50
Courses IDs    : 1 3
Courses Names  : Math, Operating Systems,
=============================================================================================================
```

Import a file, with the validation doing its job on the bad rows:

```text
Enter your choice: 2
Enter import filename: Data.txt
Skipping student ID 5 due to errors:
  - Duplicate ID in DB
  - Course count mismatch (expected 6, got 3)
Invalid course ID 11 for student ID 6
Skipping student ID 6 due to errors:
  - Invalid courses detected
  - Course count mismatch (expected 6, got 9)
Student import completed.
Students imported successfully.
```

Five students are written, the three malformed rows are rejected with the reason, and option 8 prints all five with their course names resolved from the enum.

The program creates `Students_Information.db` in its working directory on first use and looks for `Backup_Students_Information.db` there when you restore, so run it from the folder that holds the data files.

<br/>

<a id="limits"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Known%20Limits&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Known Limits"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=2563EB&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=What+the+code+does+not+do" alt="Section subtitle"/>
</div>

<details open>
<summary><b>⚠️ Honest notes</b></summary>

<br/>

| Limit | Detail |
|---|---|
| **The binary file is not portable** | Records are written with `fwrite` on `sizeof(Student_t)`, so the layout depends on the compiler's padding and on `float` and `long` sizes. A file written by MSVC is not guaranteed to read back correctly under another compiler. |
| **`My_Typedef.h` redefines the fixed-width types** | It typedefs `uint8_t`, `uint16_t`, `uint32_t` itself rather than including `<stdint.h>`, and maps `uint32_t` to `unsigned long`. That is correct on Windows, where `long` is 32 bits, but not on a 64-bit Linux build. |
| **A standard call slipped through** | Option 1 in `App.c` trims the name with `strcspn` from the C library, while `String.c` provides `my_strcspn`. Both work; the "no C string library" claim is only true for the modules that use the `my_` versions. |
| **GPA and course input are trusted at the keyboard** | The range checks run in the file import path; the manual entry path stores whatever `scanf` accepts. |
| **Deletes are logical and never reclaimed** | `Delete_Student` only clears `is_active`, so the file keeps growing and a deleted ID can be added again. |
| **Backup is a copy, not a history** | `Backup_Student_DB` copies the current database over the backup file, so there is exactly one restore point: the state just before the last clear. |
| **No tests, no CI** | Verification was manual, through the menu. |

</details>

<br/>

<a id="layout"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Repository%20Layout&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Repository Layout"/>
</div>

```text
Student_Information_Management_System/
├── Student_Information_Management_System_v1.sln  # solution to open
├── Student_Information_Management_System_v1.vcxproj
├── Student_Information_Management_System_v1.vcxproj.filters
│                                                 # filters: APP, System, String_L, Source Files
├── main.c                                        # the application
├── App.c / App.h                                 # menu and prompts
├── System.c / System.h                           # database operations
├── String.c / String.h                           # the 17 string functions
├── My_Typedef.h                                  # fixed-width type aliases
├── Data.txt                                      # sample import file
├── LICENSE
└── README.md
```

The two database files, `Students_Information.db` and `Backup_Students_Information.db`, are created in the working directory at run time; they are not tracked here.

<br/>

<a id="author"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Author&amp;fontSize=34&amp;color=0:1D4ED8,100:0B1220&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Author"/>
</div>

**Mahmoud Saleh** — embedded systems engineer
[GitHub](https://github.com/Mahmoud976) · [LinkedIn](https://www.linkedin.com/in/mahmoud-m-saleh/)

Licensed under the [MIT License](LICENSE).

<br/>

<div align="center">

<sub>A database of one struct, and the string library it stands on.</sub>

⭐ **If this project is useful to you, a star helps it reach other embedded engineers.**

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1D4ED8,50:1E3A8A,100:0B1220&amp;height=120&amp;section=footer" width="100%" alt="footer"/>

</div>
