# CS212-project_Fitness_Class_Enrollment_system
# Fitness Class Enrollment System

CS212 - Data Structures - Course Project (Project 19)
Misr University for Science & Technology - College of Information Technology
Registered practical section: 7170 - 7175

A console program in C++ for managing gym members and fitness class enrollment.
All data structures are written by us (no std::stack, std::queue, std::list or std::map).

## Team

| Name | University ID | Part |
|---|---|---|
| Youssef Ahmed Khalaf Allah | 200080341 | Linked List (members) |
| Ahmed Mohamed Monner | 200069189 | BST (member search) |
| Ahmed Abdeltawab Ahmed | 200086621 | Queue and class enrollment |
| Aasem Ehab Atia | 200087667 | Stack (history and undo) |
| Ahmed Mohamed Yousef | 200082401 | Main menu and integration |

## Data structures

| Data structure | Used for |
|---|---|
| Linked List | stores the member records |
| BST | finds a member by ID |
| Queue | waiting list of a class when it is full |
| Stack | history of enroll and withdraw operations (used for undo) |

We also use bubble sort to show the members sorted by name.

## How to compile and run

You need a C++ compiler such as g++ (C++11 or newer).

Linux / macOS:
```
g++ -std=c++11 Source_Code/main.cpp -o gym
./gym
```

Windows (MinGW):
```
g++ -std=c++11 Source_Code/main.cpp -o gym.exe
gym.exe
```

You can also open `Source_Code/main.cpp` in Code::Blocks or Visual Studio and run it.

## How to use

1. Run the program. A numbered menu appears.
2. Choose **15** first to load 6 sample members.
3. Type the number of an option and press Enter.
4. Choose **0** to exit.

| Option | What it does |
|---|---|
| 1 - 4 | add, delete, search (BST) and update a member |
| 5 | show all members (linked list) |
| 6 | show members sorted by ID (BST inorder) |
| 7 | show the BST preorder (full member records, root first) |
| 8 | show members sorted by name (bubble sort) |
| 9 | show the classes, seats and enrolled members |
| 10 | enroll a member in a class |
| 11 | withdraw a member from a class |
| 12 | show the waiting list of a class |
| 13 | show the history (stack) |
| 14 | undo the last operation |
| 15 | load sample data |

Example: load the sample data, enroll members 101, 102 and 103 in class 1 (Yoga, 3 seats),
then enroll 104. The class is full, so 104 goes to the waiting list. Withdraw 101 and
member 104 gets the seat automatically. Then use option 13 and 14 to see the history and undo.

To run the sample input file: `./gym < Tests/sample_input.txt`

## Folder structure

```
CS212_Fitness_Class_Enrollment/
    README.md
    Source_Code/main.cpp
    Report/            project report
    Screenshots/       screenshots of the program
    Tests/             test_cases.txt and sample_input.txt
```

## Limits

- 100 members, 4 classes, 10 members in each waiting list, 50 operations in the history.
- The data is not saved to a file, so it is lost when the program closes.
- Members can be searched by ID only.
