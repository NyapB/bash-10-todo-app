# Day 10: To-do App

A terminal-based task manager written in Bash. It stores tasks in a pipe-delimited text file (id|status|priority|title) and lets you add, list, complete, and delete tasks from the command line.

## Features

* **Priority sorting**: Displays tasks sorted from high to low priority.
* **Safe file updates**: Uses a .tmp file and mv when updating or deleting tasks.
* **Input validation**: Rejects empty titles, titles containing |, unknown task IDs, and invalid -p priority values.
* **Custom storage path**: Uses ~/.local/share/todo/todo.txt by default, or $TODO_FILE when set.

## Setup

Make the script executable:

bash

chmod +x todo.sh

Use code with caution.

Copy code text to clipboard.

(Optional) Create an alias in your shell config so you can run todo from anywhere:

bash

alias todo="/path/to/todo.sh"

Use code with caution.

Copy code text to clipboard.

## Subcommands & Usage

## 1. help

Displays the usage instructions and available subcommands.

* Syntax: ./todo.sh help (or --help, -h)
* Example:

bash

$ ./todo.sh help
todo.sh - A terminal-based task manager

Usage:
  ./todo.sh add [-p low|medium|high] TITLE
  ./todo.sh list
  ./todo.sh done ID
  ./todo.sh delete ID
  ./todo.sh help

Use code with caution.

Copy code text to clipboard.

## 2. add

Creates a new task with a status of todo and increments the ID from the highest existing task ID (max + 1). Priority defaults to medium if -p is omitted.

* Syntax: ./todo.sh add [-p low|medium|high] TITLE
* Examples:

bash

$ ./todo.sh add Read the awk chapter
Added task 1

$ ./todo.sh add -p high Submit Day 9 fixes
Added task 2

Use code with caution.

Copy code text to clipboard.

## 3. list

Prints all tasks in aligned columns sorted by priority (high, medium, low). Prints No tasks found. when the file is empty.

* Syntax: ./todo.sh list (or ./todo.sh with no arguments)
* Example:

bash

$ ./todo.sh list
ID   STATUS   PRIORITY  TITLE
2    todo     high      Submit Day 9 fixes
1    todo     medium    Read the awk chapter

Use code with caution.

Copy code text to clipboard.

## 4. done

Marks the task with the matching ID as done.

* Syntax: ./todo.sh done ID
* Example:

bash

$ ./todo.sh done 1
Task 1 done

Use code with caution.

Copy code text to clipboard.

## 5. delete

Deletes the task with the matching ID from the storage file.

* Syntax: ./todo.sh delete ID
* Example:

bash

$ ./todo.sh delete 1
Task 1 deleted

Use code with caution.

Copy code text to clipboard.

## Custom Storage Path

By default, tasks are stored at ~/.local/share/todo/todo.txt. To use a different file (for example, while testing), set TODO_FILE:

bash

export TODO_FILE="/tmp/my_test_todos.txt"
./todo.sh add "Check backups"

Use code with caution.

Copy code text to clipboard.
