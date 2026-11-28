# THE LOCKER HEIST
**A Console-Based Detective Mystery Game Backed by Principles of Object-Oriented Programming**

* **Course:** CL1004 - Object Oriented Programming (Fall 2026)
* **University:** National University of Computer & Emerging Sciences (FAST-NUCES), Faisalabad-Chiniot Campus
* **Section:**SE-3-A 
* **Group #:** G#23

---

## Project Overview
**The Locker Heist** is a single-player, menu-driven C++ detective mystery game built completely without the C++ Standard Template Library (STL). During a party at the estate of a wealthy French business owner, Mr. Leonardo, a secret locker hidden behind a bookshelf in the Study Room is robbed. Hired by the owner's Personal Assistant, the player acts as a private detective who must search **7 cottage locations** (to collect letters for Word 1) and interview **8 individuals**—comprising the victim and 7 suspects—(to collect letters for Word 2), assemble both words on a jagged virtual Scrabble board, and accuse the true culprit before running out of turns or credibility.

---

## Team Members & Work Distribution

| Member Name | Roll Number | Assigned Modules | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **Ashna** | `25F-XXXX` | Modules 1–3, 6, 8–9, 13 | 3-file project structure (`heist.h`, `heist.cpp`, `main.cpp`), Structs & Enums, Game Initialization, Abstract `Character` hierarchy & Diamond Problem resolution (`PA`), `DynamicArray<T>` template, File I/O (`characters.txt`, `locations.txt`, `clue.txt`, `rules.txt`, `about.txt`), Console UI/Menus, and UML Class Diagram. |
| **Saba** | `25F-XXXX` | Modules 4–5, 7, 10–12, 14 | `Cottage`, jagged two-row `Scrabble` board, `TileRack` & `Clue` carrier system, custom `GameException` handling, OOP Class Relationships (Composition, Aggregation, Association), Operator Overloading (`==`, `+`, `<<`, `>>`) & `friend` mechanisms, Singleton `GameEngine`, `ScoreBoard` persistence, and Win/Lose completion logic. |

---

## Repository & File Structure
```text
OOP_Project_BCS_A_G#_25F-0000_25F-0000/
├── docs/
│   ├── OOP_Project_Report.docx       # Final project report with screenshots & source code
│   └── Class_Diagram.drawio          # UML Class Diagram (Draw.io & exported image)
├── src/
│   ├── heist.h                       # Class declarations, structs, enums, exceptions, and DynamicArray<T> template
│   ├── heist.cpp                     # Full implementation of all game classes, UI helpers, and Singleton GameEngine
│   └── main.cpp                      # Application entry point and centralized GameException try-catch handler
├── data/
│   ├── characters.txt                # Victim and 7 suspect profiles, nationalities, Word 2 positions, and clue letters
│   ├── locations.txt                 # 7 cottage rooms, Word 1 positions, and culprit-specific clue letters
│   ├── clue.txt                      # Mapping of each culprit role to their 7-letter Word 1 and 8-letter Word 2
│   ├── rules.txt                     # Configurable game parameters (Max_Turns, Starting_Credibility, penalties)
│   ├── about.txt                     # Team details and introductory case briefing displayed on startup
│   └── leader/
│       └── scoreBoard.txt            # Persistent match history (auto-created/updated after every game)
└── README.md                         # Project documentation, build instructions, and known limitations
