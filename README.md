# KenKen

A desktop KenKen game in Java, built by a team of four for the Programming Project course (PROP) at the FIB, Universitat Politècnica de Catalunya, in spring 2024. Final grade: 7.55/10.

KenKen is a logic puzzle: fill an N×N grid so that every row and column holds each number once, and every outlined cage reaches its target with its operation.

![A 4×4 game in progress with notes, timer, hint and solution buttons](docs/screenshot.png)

## What it does

- **Play** any saved puzzle with a timer, pencil notes (with auto-notes), hints, pause, the full solution and save-and-continue later.
- **Create puzzles**, either generated automatically by size or drawn by hand cage by cage, or import them from a text file.
- **Operations:** addition, subtraction, multiplication, division, modulo, square root and single-cell cages.
- **Accounts** with sign-up and login, per-user statistics and a ranking.

## How it works

- **Three layers**, as the course requires: domain (`capaDomini`), persistence (`capaPersistencia`, plain files per user) and a Swing presentation layer (`capaPresentacio`), each behind its own controller.
- **Generator** ([`KenkenGenerator.java`](FONTS/capaDomini/kenkens/KenkenGenerator.java)): builds a random Latin square, then splits the grid into cages whose sizes follow a probability distribution, and picks an operation that fits each cage.
- **Solver** ([`Kenken.java`](FONTS/capaDomini/kenkens/Kenken.java)): backtracking cage by cage, pruning values already used in the row or column.

## Run it

Needs Java 11 or later.

```bash
java -jar EXE/KenKen.jar
```

To build from source, `FONTS/Makefile` compiles the classes and packages the JAR (`make all`, then `make run`).

The [user manual](DOCS/Manual%20d'usuari.pdf) and the [test plans](DOCS/Jocs%20d'assaig.pdf) are in `DOCS/` (in Catalan).

## Team

Group 14.3: Carlos José Rosales, Huiwen Lin, Jordi Adell Moreno and Pol Alcoverro. Who wrote each class is listed in [`DOCS/Repartició de feina.pdf`](DOCS/Repartici%C3%B3%20de%20feina.pdf). My part: users and accounts, the ranking, storage for users and (with Jordi) statistics, their views, and the user manual and test plans together with the team.
