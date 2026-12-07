# Cgpa-calculator# CGPA Calculator

A simple web app that calculates a student's semester GPA and cumulative CGPA using the Nigerian 5.0 grading system.

## Developer

- **Name:** OKEOWO DAMILOLA
- **Matric No:** 240404010064
- **Group:** VPE Group 6
- **Environment:** GitHub (Codespaces and GitHub Pages)

## Live Demo

https://chiomanyim2109.github.io/cgpa-calculator/

## Features

- Add courses with a course code, credit units and exam score
- Grades are worked out automatically from the score
- Shows semester GPA, total units and the class of degree
- Optional previous CGPA and units for a cumulative CGPA
- Remove a single course or clear them all
- Checks the input (scores 0 to 100, units 1 to 10)
- Courses are saved in the browser, so they stay after a refresh

## Grading Scale

| Score | Grade | Points |
|-------|-------|--------|
| 70 to 100 | A | 5 |
| 60 to 69 | B | 4 |
| 50 to 59 | C | 3 |
| 45 to 49 | D | 2 |
| 40 to 44 | E | 1 |
| 0 to 39 | F | 0 |

## How It Works

- **Points for a course** = credit units x grade point
- **Semester GPA** = total points / total units
- **CGPA** = (previous CGPA x previous units + this semester's points) / (previous units + this semester's units)

## Class of Degree

| CGPA | Class |
|------|-------|
| 4.50 to 5.00 | First Class |
| 3.50 to 4.49 | Second Class Upper |
| 2.40 to 3.49 | Second Class Lower |
| 1.50 to 2.39 | Third Class |
| 1.00 to 1.49 | Pass |
| Below 1.00 | Fail |

## Project Files

- `index.html` - the page structure
- `style.css` - the design
- `script.js` - the calculation and behaviour
- `README.md` - this file

## Technologies Used

HTML, CSS and JavaScript, built in GitHub Codespaces and published with GitHub Pages.

## How to Run

1. Download the project with **Code, then Download ZIP**, and extract it.
2. Open `index.html` in a web browser.
3. No installation or internet connection is needed.