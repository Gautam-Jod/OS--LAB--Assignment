Linux Process Management Experiment

Python scripts showcasing Linux process creation and control using the os module.

Contents

Child process creation

Executing commands with exec()

Simulating zombie and orphan processes

Reading process information from /proc

Adjusting priorities with nice()

Files

task1_process_creation.py – child process handling

task2_exec_command.py – run Linux commands

task3_zombie_orphan.py – zombie & orphan process demo

task4_inspect_proc.py – explore /proc details

task5_priority.py – process priority & scheduling

Requirements

Python 3

Linux environment (Ubuntu, WSL, etc.)

Usage

Run any script from the terminal, for example:

python3 task1_process_creation.py

Notes

For Task 3, track zombie processes using:

ps -el | grep defunct


(run this in another terminal).

These scripts are Linux-specific and won’t work in Windows CMD.

Use Ctrl+C to stop long-running processes.