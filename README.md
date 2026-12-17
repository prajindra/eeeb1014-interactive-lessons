# EEEB1014 Programming for Engineers: Interactive Lessons

**Interactive self-study lessons for a first-year engineering programming course, from a first C program to pointers, files, hardware, Python and MATLAB, with a lecturer dashboard for Moodle.**

Designed and developed by **Ir. Ts. Dr. Prajindra Sankar Krishnan**, Institute of Sustainable Energy, Universiti Tenaga Nasional (UNITEN).

**Live site:** https://YOUR-USERNAME.github.io/eeeb1014-interactive-lessons/

[![Licence: CC BY-NC-SA 4.0](https://img.shields.io/badge/licence-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
![SCORM 1.2](https://img.shields.io/badge/Moodle-SCORM%201.2-146E57.svg)
![No build step](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JavaScript-2F6FEB.svg)

![The course home page](assets/screenshots/home.png)

## At a glance

| 8 topics | 63 subtopics | 339 practice questions | 103 programs explained line by line | 42 step-through programs | 45 interactive simulators |
|---|---|---|---|---|---|

- **Every line explained:** students click any line of a program to see what it does and why.
- **Step-by-step execution:** programs run one line at a time, with a live table of variables, memory addresses, files or function calls, and the output as it appears.
- **Hands-on simulators:** a virtual Arduino with a light-sensing circuit, a working MATLAB Command Window, a file-position lab, pointer and array visualisers, format and `range()` explorers, and bug hunts.
- **Instant-feedback quizzes** with hints and explanations, and a final challenge per topic. Answers are saved, so students can stop and continue later.
- **An adaptive version of Topic 4** with a pre-test, prerequisite gating, mastery checks and practice sets.
- **Moodle-ready:** each lesson is also a SCORM 1.2 package that reports scores, completion and every answer to Moodle.
- **A lecturer dashboard** that turns Moodle's Interactions reports into a class-wide picture, processed entirely in the browser.

## Topics

| Topic | Lesson | Subtopics | Questions | Simulators | SCORM |
|---|---|---|---|---|---|
| 1 | [Introduction to C](lessons/t1/index.html) | Your first C program, Variables and data types, printf(): placeholders and formatting, Escape sequences: new lines and tabs, scanf(): reading input, Arithmetic operators, Assignment and compound operators, Comments | 36 | 6 | [zip](downloads/scorm/T1-Intro-to-C-SCORM.zip) |
| 2 | [Functions](lessons/t2/index.html) | What is a function?, Prototype, definition and call, Program flow: how a call jumps, Four kinds of functions, Function variables and memory, Arguments, header files and common errors | 26 | 3 | [zip](downloads/scorm/T2-Functions-SCORM.zip) |
| 3 | [Structured Programming](lessons/t3/index.html) | Boolean expressions, if and if-else, Multiple alternatives: else if, switch, Loops and the while loop, The for loop, do...while, User-set counts and sentinel loops, Logical operators: && || !, Common errors, and loops with functions | 44 | 8 | [zip](downloads/scorm/T3-Structured-Programming-SCORM.zip) |
| 4 | [Data in C (standard and adaptive)](lessons/t4/index.html) · [adaptive](lessons/t4-adaptive/index.html) | Memory and sizeof(), Pointers: & and *, Call by value vs call by reference, Arrays, Arrays and pointers, Arrays in functions, and 2D arrays, Searching and sorting, Characters and <ctype.h>, Strings and '\0', String functions, struct, Type cast and data type modifiers, Dynamic memory, globals and memory layout | 62 | 11 | [zip](downloads/scorm/T4-Data-in-C-SCORM.zip) · [adaptive](downloads/scorm/T4-Data-in-C-ADAPTIVE-SCORM.zip) |
| 5 | [File Handling](lessons/t5/index.html) | Files and streams, Opening and closing files, Characters: fgetc, fputc and EOF, fprintf, fscanf and fgets, Writing to and reading from a file, rewind() and reading a whole file, Reading a CSV file into structs, Common file-handling mistakes | 39 | 5 | [zip](downloads/scorm/T5-File-Handling-SCORM.zip) |
| 6 | [Hardware Interfacing](lessons/t6/index.html) | Microcontrollers, microprocessors and development boards, Header pins and the four kinds of I/O, The light-sensing circuit, Programming the board: setup() and loop() | 18 | 3 | [zip](downloads/scorm/T6-Hardware-Interfacing-SCORM.zip) |
| 7 | [Python](lessons/t7/index.html) | From C to Python, print(), input() and f-strings, Variables, types and operators, Indentation, if/elif/else and loops, Functions with def, Modules and packages, String methods and file handling | 32 | 4 | [zip](downloads/scorm/T7-Python-SCORM.zip) |
| 8 | [MATLAB](lessons/t8/index.html) | MATLAB and its environment, Variables, vectors and matrices, Matrix vs element-wise operators, Functions and comments, if, for and while, input, disp, fprintf and strings, Files, tables and plotting | 30 | 5 | [zip](downloads/scorm/T8-MATLAB-SCORM.zip) |

## Inside a lesson

| Step-through execution | Virtual Arduino |
|---|---|
| ![Stepping through a pointer program with a live memory table](assets/screenshots/step-through.png) | ![A virtual Arduino light-sensing circuit with a Serial Monitor](assets/screenshots/virtual-arduino.png) |
| **MATLAB Command Window** | **Adaptive learning map** |
| ![A MATLAB Command Window running inside the lesson](assets/screenshots/matlab-command-window.png) | ![The adaptive Topic 4 learning map](assets/screenshots/adaptive-map.png) |

## Lecturer dashboard

![The lecturer dashboard](assets/screenshots/dashboard.png)

Open [`dashboard/index.html`](dashboard/index.html) and drop in a Moodle **Interactions report** (Excel or CSV). The dashboard recognises the topic and shows a subtopic heatmap for every student, the mark distribution, the hardest questions, and who needs attention. A subtopic filter narrows everything to the parts taught so far. The report is read in the browser: nothing is uploaded.

To try it, use the [demo report](dashboard/demo/T3_demo_interactions_report.csv) (fictional students). More in [docs/lecturer-dashboard.md](docs/lecturer-dashboard.md).

## Learning design

The lessons use two delivery models, both tracked in Moodle: a **standard** linear lesson, and an **adaptive** lesson that routes each student by what they already know. See [docs/learning-design.md](docs/learning-design.md).

| Standard lesson | Adaptive lesson | Topic 4 prerequisite map |
|---|---|---|
| ![Standard SCORM flow](assets/figures/Fig_a_standard_SCORM_flow.png) | ![Adaptive SCORM flow](assets/figures/Fig_b_adaptive_SCORM_flow.png) | ![Prerequisite map](assets/figures/Fig_c_prerequisite_map.png) |

## Using the lessons

- **On the web:** open the live site. Every lesson runs in any modern browser, on a laptop or a phone, and saves progress on the device.
- **In Moodle:** add each `downloads/scorm/*.zip` as a SCORM package activity. See [docs/moodle-setup.md](docs/moodle-setup.md).
- **Offline or locally:** download the repository and open `index.html`, or run `python -m http.server` in the folder and visit http://localhost:8000.

## Repository structure

```
index.html                 course home page
lessons/t1 … t8/           the eight lessons (plus lessons/t4-adaptive/)
dashboard/                 lecturer dashboard, with a demo report
downloads/scorm/           SCORM 1.2 packages for Moodle
assets/                    screenshots and learning-design figures
docs/                      Moodle setup, dashboard guide, learning design
```

Each lesson is a single self-contained HTML file: plain HTML, CSS and JavaScript, with no framework, no build step and no server. The only outside request is for web fonts (Atkinson Hyperlegible and JetBrains Mono); without internet the lessons fall back to system fonts.

## How to cite

> Krishnan, P. S. (2026). *EEEB1014 Programming for Engineers: Interactive lessons* [Educational resource]. Institute of Sustainable Energy, Universiti Tenaga Nasional (UNITEN). https://github.com/YOUR-USERNAME/eeeb1014-interactive-lessons

GitHub shows a **Cite this repository** button from [`CITATION.cff`](CITATION.cff).

## Licence

© 2026 Ir. Ts. Dr. Prajindra Sankar Krishnan. Licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): you may use and adapt the lessons for non-commercial teaching, with attribution, and share adaptations under the same licence. See [LICENSE](LICENSE).

## Acknowledgements

Developed for the students of EEEB1014 Programming for Engineers at UNITEN. Built with the assistance of Claude (Anthropic), an AI assistant, under the author's direction.
