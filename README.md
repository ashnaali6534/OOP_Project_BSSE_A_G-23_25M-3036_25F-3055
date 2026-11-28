# THE LOCKER HEIST
**A Console-Based Detective Mystery Game Backed by Principles of Object-Oriented Programming**

* **Course:** CL1004 - Object Oriented Programming (Fall 2026)
* **University:** National University of Computer & Emerging Sciences (FAST-NUCES), Faisalabad-Chiniot Campus
* **Section:** SE-3-A 
* **Group #:** G#23

---

## Project Overview
**The Locker Heist** is a single-player, menu-driven C++ detective mystery game built completely without the C++ Standard Template Library (STL). During a party at the estate of a wealthy French business owner, Mr. Leonardo, a secret locker hidden behind a bookshelf in the Study Room is robbed. Hired by the owner's Personal Assistant, the player acts as a private detective who must search **7 cottage locations** (to collect letters for Word 1) and interview **8 individuals**—comprising the victim and 7 suspects—(to collect letters for Word 2), assemble both words on a jagged virtual Scrabble board, and accuse the true culprit before running out of turns or credibility.

---

## Team Members & Work Distribution

| Member Name | Roll Number | Assigned Modules | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **Ashna** | `25M-3036` | Modules 1–3, 6, 8–9, 13 | 3-file project structure (`heist.h`, `heist.cpp`, `main.cpp`), Structs & Enums, Game Initialization, Abstract `Character` hierarchy & Diamond Problem resolution (`PA`), `DynamicArray<T>` template, File I/O (`characters.txt`, `locations.txt`, `clue.txt`, `rules.txt`, `about.txt`), Console UI/Menus, and UML Class Diagram. |
| **Saba** | `25F-3055` | Modules 4–5, 7, 10–12, 14 | `Cottage`, jagged two-row `Scrabble` board, `TileRack` & `Clue` carrier system, custom `GameException` handling, OOP Class Relationships (Composition, Aggregation, Association), Operator Overloading (`==`, `+`, `<<`, `>>`) & `friend` mechanisms, Singleton `GameEngine`, `ScoreBoard` persistence, and Win/Lose completion logic. |

---

## Repository & File Structure
```text
OOP_Project_BSE_A_G#23_25F-3055_25M-3036/
├── docs/
│   ├── OOP_Project_Report.docx       
│   └── Class_Diagram.drawio          
├── src/
│   ├── heist.h                      
│   ├── heist.cpp                     
│   └── main.cpp                     
├── data/
│   ├── characters.txt              
│   ├── locations.txt                 
│   ├── clue.txt                     
│   ├── rules.txt                  
│   ├── about.txt                   
│   └── leader/
│       └── scoreBoard.txt           
└── README.md                        
