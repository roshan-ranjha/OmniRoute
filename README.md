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

```text
OmniRoute/
├── Airline.cpp
├── Airline.h
├── BusService.cpp
├── BusService.h
├── Railwayline.cpp
├── Railwayline.h
├── main.cpp
├── OmniRoute.cbp
├── Airline*.txt
└── README.md
```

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

```powershell
g++ -std=c++11 -Wall main.cpp Airline.cpp Railwayline.cpp BusService.cpp -o OmniRoute.exe
.\OmniRoute.exe
```

## Admin password placeholders

For public-repository safety, the previous hard-coded admin passwords have been replaced with placeholders:

- `Airline.cpp` — `CHANGE_ME_AIRLINE_PASSWORD`
- `Railwayline.cpp` — `CHANGE_ME_RAILWAY_PASSWORD`
- `BusService.cpp` — `CHANGE_ME_BUS_PASSWORD`

To test admin menus locally, replace these placeholders with private demo passwords. Do not commit your private passwords, API keys, or other credentials. Hard-coded passwords are for this educational demonstration only and are not suitable for production authentication.

## Sample data and privacy

The included passenger sample is fictional demo data. Never commit real passenger names, phone numbers, passport numbers, or other personal information to a public repository.

## Notes

- Run from the repository root because the application reads and writes relative data-file paths.
- Keep the required `.txt` data files alongside the executable.
- Build outputs and IDE-generated temporary files are excluded by `.gitignore`.

## Project

OmniRoute — C++ transportation reservation and management system.
