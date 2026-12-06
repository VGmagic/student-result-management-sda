# Student Result Management System (Scenario 5)

SDA Assignment 5 - BS(CS) 3B, FAST-NUCES Peshawar, Fall 2026.

A Java Swing desktop application to record, view, update and delete student course results.
Grades and GPA points are calculated automatically from sessional (40) + final (60) marks.

## Run
Requires JDK 11 or newer.

```bash
# Windows / Linux / macOS (from the project folder)
javac -d out $(find src -name "*.java")      # on Windows PowerShell: javac -d out (Get-ChildItem -Recurse src -Filter *.java).FullName
java -cp out srms.Main
```
Optional: copy `sample_results.csv` to `results.csv` first to start with demo data.
Data is saved automatically to `results.csv` in the folder you run from.

Sanity checks: `javac -cp out -d out test/ServiceCheck.java && java -cp out ServiceCheck`

## Structure
```
src/srms/
  Main.java                          wires the objects together
  model/StudentResult.java           entity (immutable)
  validation/ResultValidator.java    all input rules
  validation/ValidationException.java
  repository/ResultRepository.java   storage interface
  repository/FileResultRepository.java   CSV implementation
  service/ResultService.java         CRUD + business logic
  service/GradingPolicy.java         strategy interface
  service/StandardGradingPolicy.java grading scheme
  ui/MainFrame.java                  Swing GUI
```
Design principles: Single Responsibility, Open/Closed (GradingPolicy), Dependency Inversion (ResultRepository), layered architecture.
