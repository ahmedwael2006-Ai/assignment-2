# Lab 5 Programs

Small C programs and a Makefile from the CSE233 course.

## Description

This project has simple C programs about processes.

- `process_creation.c` makes a child process with `fork()`.
- `file1.c` and `file2.c` are two files that the linker joins into one program.
- `simple_program.c` is a small program. We use `ldd` to see its libraries.
- `answers.txt` explains each program.

## Installation

You need Linux with `gcc` and `make`.

```bash
sudo apt install gcc make
git clone https://github.com/ahmedwael2006-Ai/assignment-2.git
cd assignment-2
```

## Usage

Build the programs:

```bash
make
```

Run the programs:

```bash
make run
```

Example output of `./process_creation`:

```text
This is the parent process. PID: 4021
This is the child process. PID: 4022
```

The PIDs and the order of the lines can change.

## Support

If something does not work, open an issue on this repository.

## Roadmap

Add an example with `wait()` and an example with `exec()`.

## Contributing

This is a course assignment, so I am not accepting contributions.

## Authors and Acknowledgment

Ahmed Wael Magdy Zein Elabdeen, Alamein International University.
The examples come from the Lab 5 handout.

## License

This project uses the MIT License. See the `LICENSE` file.

## Project Status

Finished.
