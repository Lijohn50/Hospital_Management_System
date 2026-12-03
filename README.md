# Hospital Management System — Architectural Report

## 1. Executive Summary

The **Hospital Management System** (`hospital_management.c`) is a monolithic, single-process, menu-driven Command-Line Interface (CLI) application written in C. It relies exclusively on the C standard library (`<stdio.h>`, `<stdlib.h>`, `<string.h>`) and manages all runtime state in volatile memory without external databases, file persistence, or third-party dependencies.

The system models four independent hospital workflows behind a central interactive menu loop in `main()`:

1. **Patient Information** (singly linked list, pre-seeded at startup)
2. **Medical Records** (singly linked list)
3. **Billing Records** (singly linked list with insertion sort)
4. **Waiting Room** (fixed-capacity circular array queue)

---

## 2. Repository Structure & Version Selection

### Selected Version: Root Project (`hospital_management.c`)
A second copy of the project exists under `temp/` (`temp/temporary.c`, `temp/temporary`, and `temp/Untitled`). Comparing both versions:
- **Source Equivalence**: `diff` confirms `hospital_management.c` and `temp/temporary.c` are **byte-for-byte identical** (`26,673` bytes, `673` lines), sharing the exact same architecture, data structures, and defects.
- **Binary Comparison**: `hospital_management` (`25,432` bytes) and `temp/temporary` (`32,232` bytes) expose identical function symbols and `.text` addresses; `temp/temporary` simply includes DWARF debug info (`with debug_info`).
- **Workspace Hygiene**: `temp/` also contains an unrelated 5-line scratch file (`temp/Untitled`) with a broken `#include<iostram>` directive.

**Decision**: The **root project (`hospital_management.c` / `hospital_management`)** is selected as the canonical version due to proper domain naming and cleaner repository contents (while noting identical runtime architecture to `temp/temporary.c`).

### Repository Artifacts

| Artifact | Type | Role |
| :--- | :--- | :--- |
| `hospital_management.c` | C Source (`673` lines) | Complete canonical application source: data structures, CLI menus, and domain operations. |
| `hospital_management` | ELF 64-bit PIE Executable | Compiled Linux x86-64 binary (`25,432` bytes). |
| `hospital management.o` | x86-64 COFF Object File | Unstripped object artifact (`52` symbols, `7` sections). |
| `temp/temporary.c` | C Source (`673` lines) | Byte-for-byte duplicate of `hospital_management.c`. |
| `temp/temporary` | ELF 64-bit PIE Executable | Debug-info build (`32,232` bytes) of the same codebase. |
| `temp/Untitled` | C++ Scratch Snippet (`5` lines) | Unrelated scratch file (`#include<iostram>`). |
| `README.md` | Markdown | Project documentation and architectural report. |

---

## 3. High-Level Architecture

### Architectural Style
- **Monolithic Single-File Design**: All struct definitions, prototypes, presentation (`printf`/`scanf`), control flow, and in-memory data-structure mutations reside in `hospital_management.c`.
- **State Ownership**:
  - `node *phead` is declared as a **global pointer** (line 71) for Patient Information.
  - `MedicalReport *head`, `struct BillingRecord *invoices`, and `WaitingRoom wr` are **stack-local variables** inside `main()` (lines 85, 90, 96) passed by pointer (or by value for read-only display of `wr`) into module functions.
- **Subsystem Isolation**: The four modules operate as isolated data silos. While Medical Reports and Billing Records carry `patientID` fields, no cross-module referential integrity checks or foreign-key lookups are performed against the Patient Information list.
- **Layering Characteristics**:
  - *Medical Records*, *Billing Records*, and *Waiting Room* separate data-structure primitives (`create*`, `add*`/`insert*`, `delete*`, `remove*`, `print*`/`display*`) from CLI prompt loops inside `main()`.
  - *Patient Information* mixes presentation and data logic inside `addnewpatient()`, `searchpatient()`, and `deletepatient()`, with `addnewpatient()` embedding its own nested sub-menu loop.

### System Control Flow

```mermaid
flowchart TD
    Start(["Start main()"]) --> Seed["Seed 5 Patients via allpatients(&phead, ...)"]
    Seed --> Init["Initialize MedicalReport* head = NULL\nBillingRecord* invoices = NULL\ninit_waiting_room(&wr)"]
    Init --> MainMenu{"Main Menu Loop\n(userchoice != 5)"}

    MainMenu -->|1| PMenu{"Patient Menu\n(pchoice != 5)"}
    MainMenu -->|2| MMenu{"Medical Records Menu\n(mchoice != 4)"}
    MainMenu -->|3| BMenu{"Billing Records Menu\n(bchoice != 5)"}
    MainMenu -->|4| WMenu{"Waiting Room Menu\n(choice != 4)"}
    MainMenu -->|5| Exit(["Exit main()"])

    PMenu -->|1| PShow["patientinfo(phead)"]
    PMenu -->|2| PAdd["addnewpatient(&phead) -> allpatients()"]
    PMenu -->|3| PSearch["searchpatient(phead)"]
    PMenu -->|4| PDel["deletepatient(&phead)"]

    MMenu -->|1| MAdd["createReport() -> addReport(&head)"]
    MMenu -->|2| MSearch["searchByPatientName(head, name)"]
    MMenu -->|3| MDisp["displayReports(head)"]

    BMenu -->|1| BAdd["createRecord() -> insertRecord(&invoices)"]
    BMenu -->|2| BDel["deleteRecord(&invoices, id)"]
    BMenu -->|3| BPrint["printRecords(invoices)"]
    BMenu -->|4| BSort["sortRecordsByPatientID(&invoices)"]

    WMenu -->|1| WAdd["add_patient(&wr, name)"]
    WMenu -->|2| WRem["remove_patient(&wr) + free()"]
    WMenu -->|3| WPrint["print_waiting_list(wr)"]
```

---

## 4. Data Architecture & Module Breakdown

### 4.1 Entity-Relationship Overview

```mermaid
classDiagram
    class node {
        +int id
        +char[500] name
        +int age
        +char[100] birthdate
        +char[10] gender
        +char[100] contact
        +char[500] address
        +char[20] bloodgroup
        +node* next
    }

    class MedicalReport {
        +int patientID
        +char[500] patientName
        +char[100] reportDate
        +char[700] reportType
        +char[1000] reportDetails
        +MedicalReport* next
    }

    class BillingRecord {
        +int patientID
        +char[11] date
        +float amount
        +BillingRecord* next
    }

    class WaitingRoom {
        +char[200][200] patients
        +int front
        +int rear
    }

    node ..> MedicalReport : "unvalidated logical ID/name"
    node ..> BillingRecord : "unvalidated logical ID"
    node ..> WaitingRoom : "unvalidated name string"
```

### 4.2 Module 1: Patient Information (`node`)
- **Structure (`lines 6–17`)**: Singly linked list node storing `id`, `name[500]`, `age`, `birthdate[100]`, `gender[10]`, `contact[100]`, `address[500]`, `bloodgroup[20]`, and `next`.
- **Initialization (`lines 78–82`)**: Pre-populated with 5 hardcoded records (`203`, `205`, `201`, `204`, `203`) via tail insertion.
- **Functions**:
  - `patientinfo(node *phead)` (`lines 314–347`): Traverses and prints all patient records.
  - `allpatients(node **phead, ...)` (`lines 350–376`): Allocates a `node` on the heap and appends it to the tail of the list.
  - `addnewpatient(node **phead)` (`lines 379–432`): Prompts for patient fields, calls `allpatients()`, and runs a nested prompt to optionally display all patients.
  - `searchpatient(node *phead)` (`lines 435–464`): Linear search by `id`.
  - `deletepatient(node **phead)` (`lines 467–493`): Deletes a node matching `id`.

### 4.3 Module 2: Medical Records (`MedicalReport`)
- **Structure (`lines 26–34`)**: Singly linked list node storing `patientID`, `patientName[500]`, `reportDate[100]`, `reportType[700]`, `reportDetails[1000]`, and `next`.
- **Functions**:
  - `displayMenu()` (`lines 549–557`): Renders the Medical Records sub-menu.
  - `createReport(...)` (`lines 495–505`): Heap-allocates and initializes a `MedicalReport` node.
  - `addReport(MedicalReport **head, MedicalReport *newReport)` (`lines 507–511`): Head-inserts into the linked list.
  - `searchByPatientName(MedicalReport *head, char *patientName)` (`lines 513–531`): Exact-match traversal using `strcmp`.
  - `displayReports(MedicalReport *head)` (`lines 533–547`): Prints all stored medical reports.

### 4.4 Module 3: Billing Records (`struct BillingRecord`)
- **Structure (`lines 43–48`)**: Singly linked list node storing `patientID`, `date[11]` (`"YYYY-MM-DD"`), `amount` (`float`), and `next`.
- **Functions**:
  - `createRecord(int patientID, const char* date, float amount)` (`lines 560–567`): Heap-allocates a `BillingRecord` node.
  - `insertRecord(struct BillingRecord** head, struct BillingRecord* newRecord)` (`lines 570–573`): Head-inserts into `invoices`.
  - `deleteRecord(struct BillingRecord** head, int patientID)` (`lines 576–596`): Deletes the first record matching `patientID`.
  - `printRecords(struct BillingRecord* head)` (`lines 599–604`): Prints all invoices (`amount` formatted to 2 decimal places).
  - `sortRecordsByPatientID(struct BillingRecord** head)` (`lines 607–629`): Performs an in-place ascending insertion sort on the linked list by `patientID`.

### 4.5 Module 4: Waiting Room (`WaitingRoom`)
- **Structure (`lines 57–61`)**: Circular FIFO queue backed by a static 2D buffer `char patients[MAX_QUEUE_SIZE][200]` (`MAX_QUEUE_SIZE = 200`) and `front`/`rear` indices. Because one slot is reserved to distinguish full from empty states, maximum effective capacity is **199 patients**.
- **Functions**:
  - `init_waiting_room(WaitingRoom* wr)` (`lines 632–635`): Resets `front = 0`, `rear = 0`.
  - `is_full(WaitingRoom* wr)` / `is_empty(WaitingRoom* wr)` (`lines 638–645`): Circular index state checks.
  - `add_patient(WaitingRoom* wr, const char* name)` (`lines 648–655`): Enqueues a patient name if not full.
  - `remove_patient(WaitingRoom* wr)` (`lines 658–664`): Dequeues the front patient into a heap-allocated `char*` buffer (`50` bytes), which the caller in `main()` frees (`line 284`).
  - `print_waiting_list(WaitingRoom wr)` (`lines 667–673`): Iterates from `wr.front` to `wr.rear` modulo `MAX_QUEUE_SIZE`.

---

## 5. Algorithmic Complexity Summary

| Module | Operation | Time Complexity | Auxiliary Space | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Patient Info** | `allpatients` (append) | $O(n)$ | $O(1)$ | Traverses to tail on every insert. |
| **Patient Info** | `patientinfo` / `searchpatient` / `deletepatient` | $O(n)$ | $O(1)$ | Linear scan over linked list. |
| **Medical Records** | `addReport` | $O(1)$ | $O(1)$ | Head insertion. |
| **Medical Records** | `searchByPatientName` / `displayReports` | $O(n)$ | $O(1)$ | Linear scan with `strcmp`. |
| **Billing Records** | `insertRecord` | $O(1)$ | $O(1)$ | Head insertion. |
| **Billing Records** | `deleteRecord` / `printRecords` | $O(n)$ | $O(1)$ | Linear scan; deletes first match only. |
| **Billing Records** | `sortRecordsByPatientID` | $O(n^2)$ | $O(1)$ | In-place linked-list insertion sort. |
| **Waiting Room** | `add_patient` / `remove_patient` / `is_full` / `is_empty` | $O(1)$ | $O(1)$ | Fixed circular buffer (`remove_patient` allocates `50` bytes). |
| **Waiting Room** | `print_waiting_list` | $O(k)$ | $O(\text{sizeof}(\text{WaitingRoom}))$ | `k` = queued items; `wr` is passed by value (~`40 KB` stack copy). |

---

## 6. Key Architectural Findings, Bugs, and Risks

Code inspection of `hospital_management.c` identified several critical defects and reliability risks:

### 6.1 Critical Bugs
1. **Cross-Contaminated & Uninitialized Variables in Billing Menu (`lines 226–247`)**:
   - In Billing Case `1` (*Add Billing Record*), `scanf("%d", &bpatientID)` reads `bpatientID`, but the validation immediately following checks `if (patientID <= 0)` (the Medical Records variable, which is uninitialized unless Medical Records ran first).
   - In Billing Case `2` (*Delete Billing Record*), `scanf("%d", &patientID)` reads `patientID`, while the guard and `deleteRecord(&invoices, bpatientID)` use `bpatientID`.
2. **Use-After-Free in `deletepatient()` (`lines 475–490`)**:
   - When the head node matches `id`, `*phead = current->next; free(current);` executes without returning, and control immediately enters `while (current != NULL)` where `current` is dereferenced after being freed.
3. **Off-by-One & Null-Dereference in `searchpatient()` (`line 442`)**:
   - `while (current->next != NULL)` skips evaluating the final node in the patient list and causes a null-pointer dereference if `phead == NULL`.
4. **Uninitialized Loop Control Variables (`lines 118–119`, `409–410`)**:
   - `int pchoice;` (Patient sub-menu) and `int choice;` (`addnewpatient` sub-menu) are read before initialization in `while (pchoice != 5)` and `while (choice != 2)`.
5. **Duplicate Seeded Patient ID (`lines 78, 82`)**:
   - Both `"John Smith"` and `"Rafiq Hossain"` are seeded with `id = 203`.

### 6.2 Memory Safety & Buffer Mismatches
- **Mismatched Local vs. Struct Buffer Sizes**:
  - `addnewpatient()` (`lines 385–388`) declares `gender[100]`, `address[100]`, and `bloodgroup[100]`, whereas `struct node` defines `gender[10]`, `address[500]`, and `bloodgroup[20]`. Copying via `strcpy` can overflow `node->gender` and `node->bloodgroup`.
  - `remove_patient()` (`lines 660–661`) allocates `50` bytes (`malloc(50)`) and copies from `wr->patients[wr->front]` (`200` bytes). While `main()` currently reads into `char name[50]` (line 99), `add_patient()` accepts arbitrary `const char*` strings up to 200 bytes.
- **Unbounded `scanf` Reads**: Specifiers such as `%s` and ` %[^\n]` lack field-width limits across all text inputs (e.g., `date[11]`, `name[50]`).
- **Missing `malloc` NULL Checks**: `allpatients()`, `createReport()`, `createRecord()`, and `remove_patient()` dereference newly allocated pointers without checking for allocation failure.

### 6.3 Structural & Operational Limitations
- **No Teardown / Memory Cleanup**: Exiting via option `5` terminates `main()` without freeing the three dynamically allocated linked lists (`phead`, `head`, `invoices`).
- **No Input Validation on Numeric Menus**: Non-integer input leaves bad tokens in `stdin`, triggering infinite loops in the menu `while` loops.
- **Pass-by-Value Struct Overhead**: `print_waiting_list(WaitingRoom wr)` copies the entire `WaitingRoom` struct (`200 * 200 + 2 * sizeof(int)` ≈ `40,008` bytes) onto the call stack per invocation and displays `i + 1` (raw ring-buffer slot) rather than relative queue order.
- **No Persistence Layer**: All patient, report, billing, and queue mutations exist only for the duration of the process.

---

## 7. Build & Execution

Compile from source with GCC:

```bash
gcc hospital_management.c -o hospital_management
```

Run the application:

```bash
./hospital_management
```
