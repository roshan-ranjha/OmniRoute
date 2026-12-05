<<<<<<< HEAD
# OmniRoute

**An integrated C++ transportation reservation and management system.**

OmniRoute brings three transportation services together in one menu-driven application: Airline, Railway, and Bus.

## Features

- **Airline:** flight and passenger management, bookings, cancellations, waiting-list handling, feedback, route management, and shortest-route search.
- **Railway:** train and passenger management, reservations, cancellations, waiting-list handling, and feedback.
- **Bus:** bus and passenger management, reservations, cancellations, waiting-list handling, and feedback.

The airline module includes graph-based route logic and Dijkstra's shortest-path algorithm.

## Technologies and concepts

- C++
- Object-Oriented Programming
- Data structures, including linked structures, queues/waiting lists, and graphs
- Dijkstra's shortest-path algorithm
- File handling

## Project structure
=======
# OmniRoute — Quantum Transit Network (QTN)

**An integrated C++ console application for airline, railway, and bus reservation management.**

OmniRoute (displayed in the application as **Quantum Transit Network / QTN**) brings three transportation services together in one menu-driven program.

## Modules

- **Airline reservation:** flight and passenger management, bookings, cancellations, waiting-list handling, feedback, route management, and shortest-route search.
- **Railway reservation:** train and passenger management, reservations, cancellations, waiting-list handling, and feedback.
- **Bus reservation:** bus and passenger management, reservations, cancellations, waiting-list handling, and feedback.

The source includes graph-based route logic and Dijkstra's shortest-path algorithm in the airline module.

## Technology

- C++
- Object-oriented programming
- Data structures (including linked structures, queues/waiting lists, and graphs)
- File handling for storing application records
- Code::Blocks project file (`QTN.cbp`)

## Repository layout
>>>>>>> 228e63858661fd07853861f18447f70b7a779133

```text
OmniRoute/
├── Airline.cpp
├── Airline.h
├── BusService.cpp
├── BusService.h
├── Railwayline.cpp
├── Railwayline.h
├── main.cpp
<<<<<<< HEAD
├── OmniRoute.cbp
=======
├── QTN.cbp
>>>>>>> 228e63858661fd07853861f18447f70b7a779133
├── Airline*.txt
└── README.md
```

<<<<<<< HEAD
The `.txt` files are runtime data files. Run the application from the project folder so its relative data-file paths resolve correctly.

## Run on Windows with Code::Blocks

1. Install Code::Blocks with a MinGW/GCC compiler.
2. Download or clone this repository.
3. Open `OmniRoute.cbp` in Code::Blocks.
4. Build and run the project.
5. Follow the on-screen menu to select Airline, Railway, or Bus.

The application uses Windows console APIs (`windows.h`), so this version is intended for Windows.

## Build from PowerShell with MinGW

Open PowerShell in the repository folder and run:
=======
The `.txt` files are runtime data files. The program may create additional data files when features are used. Run the application from the project directory so relative data-file paths resolve correctly.

## Run on Windows (Code::Blocks)

1. Install Code::Blocks with a MinGW/GCC compiler.
2. Download or clone this repository.
3. Open `QTN.cbp` in Code::Blocks.
4. Build and run the project.
5. Use the on-screen menu to select Airline, Railway, or Bus.

The code uses Windows console APIs (`windows.h`), so the current version is intended for Windows. A Linux/macOS port would need console-colour and platform-specific changes.

## Build with MinGW from PowerShell

From the repository folder, run:
>>>>>>> 228e63858661fd07853861f18447f70b7a779133

```powershell
g++ -std=c++11 -Wall main.cpp Airline.cpp Railwayline.cpp BusService.cpp -o OmniRoute.exe
.\OmniRoute.exe
```

<<<<<<< HEAD
## Admin password placeholders

For public-repository safety, the previous hard-coded admin passwords have been replaced with placeholders:
=======
If your compiler reports a missing Windows header, use a Windows MinGW toolchain rather than a non-Windows compiler.

## Important: configure demo admin passwords

For public-repository safety, the original hard-coded admin passwords have been replaced with placeholders in the source files:
>>>>>>> 228e63858661fd07853861f18447f70b7a779133

- `Airline.cpp` — `CHANGE_ME_AIRLINE_PASSWORD`
- `Railwayline.cpp` — `CHANGE_ME_RAILWAY_PASSWORD`
- `BusService.cpp` — `CHANGE_ME_BUS_PASSWORD`

<<<<<<< HEAD
To test admin menus locally, replace these placeholders with private demo passwords. Do not commit your private passwords, API keys, or other credentials. Hard-coded passwords are for this educational demonstration only and are not suitable for production authentication.

## Sample data and privacy

The included passenger sample is fictional demo data. Never commit real passenger names, phone numbers, passport numbers, or other personal information to a public repository.

## Notes

- Run from the repository root because the application reads and writes relative data-file paths.
- Keep the required `.txt` data files alongside the executable.
- Build outputs and IDE-generated temporary files are excluded by `.gitignore`.

## Project

OmniRoute — C++ transportation reservation and management system.
=======
Before using the admin menus locally, replace each placeholder with your own **unique, private demo password**. Do not commit real passwords, API keys, or other credentials. This project currently uses hard-coded credentials for demonstration; this is not suitable authentication for a production system.

## Sample data and privacy

The supplied passenger sample has been replaced with fictional demo data. Do not commit real passenger names, phone numbers, passport numbers, or other personal information. Keep real application data outside a public repository.

## Notes

- Run from the repository root because data files are opened using relative filenames.
- Keep the `.txt` data files alongside the executable when running from the project root.
- Build outputs and IDE-generated temporary files are excluded through `.gitignore`.

## Author

Developed as a C++ academic/software engineering project.
>>>>>>> 228e63858661fd07853861f18447f70b7a779133
