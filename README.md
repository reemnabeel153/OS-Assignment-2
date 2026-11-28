Process Management and C Programming

About the Project
This project is part of the Operating Systems course (CSE233).
 It focuses on process management, process creation, and the role of the linker and loader in C programming.
The examples are based on Lab 5 and demonstrate basic Linux commands and C programs.

Project Contents
- process_creation.c: Creates a child process using fork() and displays the process IDs.
- file1.c: Contains the hello() function, which prints a message.
- file2.c: Contains the main() function and calls hello() from file1.c.
- simple_program.c: A simple program that prints a message and is used to check shared libraries.
- Makefile: Contains the commands used to compile and build the programs.
- Code Explanation.txt: Explains the C files, exercises, and Makefile
.
Requirements
To run this project, you need:
- Linux operating system (Ubuntu).
- GCC compiler.
- Make utility
.
How to Compile
Open the terminal in the project directory and run:
make
This command uses the Makefile to compile the programs.
How to Run
Run each program using:
./process_creation
./output_program
./simple_program

Exercises
The project covers the following topics:
1. Creating processes using fork().
2. Running processes in the background.
3. Finding and stopping processes.
4. Pausing and resuming processes.
5. Understanding the role of the linker.
6. Understanding the role of the loader and shared libraries.

Useful Commands
- jobs: Lists background jobs.
- ps aux: Displays running processes.
- kill: Stops a process.
- kill -STOP: Pauses a process.
- kill -CONT: Resumes a process.
- ldd: Displays shared library dependencies.

Clean Generated Files
To remove the generated executable files, run:
make clean

License
This project is licensed under the MIT License.

Author
Operating Systems – CSE233
Alamein International University
