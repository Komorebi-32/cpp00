*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 00

## Description

First module of the C++ series at 42. It moves from C to C++ through three small programs: a text converter, an interactive phone book, and a class rebuilt from its header and its log file.

**What it covers:** classes, member functions, static members, `std::string`, input and output streams.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `megaphone` | Prints its arguments in upper case. |
| `ex01` | `phonebook` | Interactive phone book that keeps up to 8 contacts, with the commands `ADD`, `SEARCH` and `EXIT`. |
| `ex02` | `account` | Recreates the missing `Account.cpp` of a bank account class, from its header, its tests and the expected log. |

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp00.git
cd cpp00/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./megaphone "shhhhh... I think the students are asleep..."
SHHHHH... I THINK THE STUDENTS ARE ASLEEP...
$ ./megaphone
* LOUD AND UNBEARABLE FEEDBACK NOISE *
```

## Resources

- [Learn C++](https://www.learncpp.com/)
- [ISO C++ FAQ: classes and objects](https://isocpp.org/wiki/faq/classes-and-objects)
- [cppreference: `std::basic_string`](https://en.cppreference.com/w/cpp/string/basic_string)

### How AI was used

This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->
