# js-study: JavaScript Studies (Estudos de JavaScript)

[Português](README.pt-BR.md)

Group repository for studying **JavaScript and the DOM** together.
ETEC Vasco Antonio Venchiarutti, class 1C2, Systems Development.

## Contributors

- Gabriel Fernandes Barbarini
- Kevin Will
- Felipe Barbosa Santos

## Repository structure

```
.
├── 1-learning/          # everyone learning together
│   ├── 01-command/
│   ├── 02-command/
│   └── 03-command/
├── A-exercices/         # part A exercises (each person does their own)
│   ├── gabriel/
│   ├── kevin/
│   └── felipe/
├── docs/                # support PDFs
└── README.md
```

### `1-learning`: learning together

Loose commands and tests the group does **together** to understand how JavaScript works. Each folder is a small page with `index.html`, `style.css` and `script.js`. To try one, open its `index.html` in a browser.

| Folder | What is inside | Commands |
|---|---|---|
| `01-command` | A button that changes the text of a paragraph when clicked | `getElementById`, `addEventListener`, `textContent` |
| `02-command` | Dark mode: the button toggles a class on `<body>` | `classList.toggle`, `document.body` |
| `03-command` | _(still empty)_ | |

### `A-exercices`: individual exercises

Exercises from **part A** of the workbook. Each person solves **their own** inside their folder (`gabriel/`, `kevin/`, `felipe/`), so the solutions can be compared later.

Part A runs **in the console** (F12, then Console, or `node file.js`), with no HTML page.

| Exercise | Topic |
|---|---|
| A1 | Console and variables |
| A2 | Types and conversion |
| A3 | Decisions with `if` |
| A4 | Loops with `for` |
| A5 | Functions |
| A6 | Lists (arrays) |
| A7 | Objects and lists of objects |

Suggested file names: `a1.js`, `a2.js`, ... `a7.js`.

> **Part B** (B1 to B8, DOM and page) is also in the PDF and can get a `B-exercices` folder when the group gets there.

## Support material

The PDFs are in the `docs/` folder (both in Portuguese):

- **Exercícios de JavaScript e DOM**: 15 solved examples and 15 exercises (parts A and B).
- **Como funciona um site**: an overview of front end and back end, request and response, HTML/CSS/JS, the DOM, events, the terminal and acronyms. Good to read before starting.

## How to use

1. Read the solved example in the PDF and type it out (no copy and paste).
2. Run it and check that the output matches the workbook.
3. Do the exercise in your own folder.
4. Look at the answers only after trying.

## How to submit your exercise

```bash
git pull                                   # get what the others sent
git add A-exercices/your-name/a1.js        # add your file
git commit -m "A1 solved - your-name"      # describe what you did
git push                                   # send to GitHub
```

Touch only **your** folder inside `A-exercices`, to avoid conflicts with the others' code.
