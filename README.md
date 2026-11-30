# OS Assignment 2
## Description
CSE233 Lab 5: process creation, linking and loading in C.
## Project Files- `process_creation.c`: fork() example.- `file1.c`: Defines the hello() function.- `file2.c`: Calls hello().- `simple_program.c`: Loader example.- `Makefile`: Builds the three executables.- `answers.txt`: Program and theory explanations.
## Installation
Ubuntu or Linux with GCC and Make is required.
```bash
sudo apt update
sudo apt install build-essential
```
## Usage
Open the project directory in the terminal and run:
```bash
make
./process_creation
./output_program
./simple_program
ldd simple_program
```
Run `make clean` to remove the executables.
## License
This project uses the MIT License. See the LICENSE file.
