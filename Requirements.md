# Requirements

## Description:
Lists the functional requirements for running the program

## System
- Can be run on any system in which the g++ compiler is functional. Requires the `g++` compiler respectively.

- Enough memory to store the database, compiled code and temporary files (at least 10 mb).

- Requires that the `sqlite3` c library be installed on the device and present in its `PATH` variable.

- Requires that `make` be installed on the device and present in its `PATH` variable

- Requires `C++` of at least version `17` to both run the code and interact with the sqlite3.h library.

## Interaction
- Interaction with the app is done through any `console` capable of executing apps, with text input serving as the main way to control it. Each input is submitted with the `Enter` key in the console.

- All users must `authenticate` before using the database.

- The database cannot be used by multiple users simultaneously, all changes to the database must be saved immediately after work is done.

- The system must establish a connection to the database on startup, otherwise it will not function.

- All errors are handled with error messages and immediate program exit.


