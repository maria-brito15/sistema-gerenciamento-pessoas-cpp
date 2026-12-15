# People management system

[Português](README.md) · **English**

A C++ terminal system to register, search and list students and teachers, using inheritance, polymorphism and file storage. The interface is in Portuguese.

![C++ 17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)

## Features

- Registers students (with enrolment number) and teachers (with academic degree)
- Searches by part of the name or by CPF (Brazilian tax ID)
- Lists everyone or a single category
- Shows birthdays by month
- Validates CPFs and dates, including leap years
- Saves data to text files and loads them on startup

## Getting started

```bash
git clone https://github.com/maria-brito15/sistema-gerenciamento-pessoas-cpp.git
cd sistema-gerenciamento-pessoas-cpp
```

```bash
g++ -std=c++17 -o sistema main.cpp
./sistema
```

You need a compiler with C++17 support.

## Main menu

| Option | Action |
|---|---|
| 0 | Save the data |
| 1 | Register a person |
| 2 | List everyone |
| 3 | Search by name |
| 4 | Search by CPF (Brazilian tax ID) |
| 5 | Delete a person |
| 6 | Delete all records |
| 7 | See birthdays by month |
| 8 | Show the program status |
| 9 | Quit |

## Classes

| Class | Responsibility |
|---|---|
| `Pessoa` | Base class, with name, CPF and date of birth |
| `Aluno` and `Professor` | Inherit from `Pessoa` and add enrolment number or degree |
| `Data` | Date validation and formatting |
| `Sistema` | Registration, search, listing and deletion |
| `GerenciamentoDados` | Reads and writes the files |
| `Utils` | Input reading and screen helpers |

## Storage

Data is stored in `alunos.txt` (students) and `professores.txt` (teachers), in this format:

```
[number of records]
[name]
[cpf]
[day] [month] [year]
[enrolment number or degree]
```

## Limits

- Up to 100 students and 100 teachers
- Dates between the years 1900 and 2100

---

Developed by [Maria Brito](https://mariabdev.netlify.app/)
