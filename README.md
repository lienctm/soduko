# Sudoku Game Using Prolog

This project is a web-based Sudoku game developed using SWI-Prolog, HTML, CSS, and JavaScript.

The application allows users to:

- Enter a nickname
- Choose Easy, Medium, or Hard difficulty
- Fill in Sudoku puzzles
- Check their answers
- Reveal the solution
- Clear the board
- Earn points and view rankings

The Sudoku-solving logic is implemented in Prolog using Constraint Logic Programming over Finite Domains (CLP(FD)).

## Files

- `sudoku.pl` - Prolog HTTP server and Sudoku solver
- `sudoku.html` - Web page structure
- `style.css` - User interface design
- `script.js` - Game logic, scoring, ranking, and frontend interactions

## How to Run

1. Install SWI-Prolog.
For Linux/macOS
```bash
sudo apt-get update
sudo apt-get install swi-prolog
```
For Windows(winget)
```bash
winget install SWI-Prolog.SWI-Prolog
```

2. Download or clone this repository.
```bash
git clone https://github.com/lienctm/soduko.git
```

3. Open a terminal in the project folder.

4. Run:
```bash
swipl sudoku.pl
```

5. Open the following address in a web browser:

```text
http://localhost:8080/
```

## Technologies
- SWI-Prolog
- CLP(FD)
- HTML
- CSS
- JavaScript

## Authors
Lien Cao  
Yamaguchi Mari

San Jose State University  
CS 152 - Fall 2026
