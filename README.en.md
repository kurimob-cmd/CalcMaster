[English](README.en.md) | [日本語](README.md)

# CalcMaster

An arithmetic practice game for elementary school kids. It runs entirely in the browser — no server needed. Your records (stars and best scores) are saved in the browser (localStorage).

**Play it here: https://kurimob-cmd.github.io/CalcMaster/** (source: [index.html](index.html))

You can switch between Japanese and English with the button at the top right of the screen (your choice is saved in the browser).

## How to play

Just open `index.html` in a browser. If you enable GitHub Pages, you can also open it from a URL (records are saved per browser).

1. Choose a grade (Preschool, Grades 1–6)
2. Choose "Calculation" or "Word problems" (Preschool is calculation only)
3. Press Start and 10 questions appear — tap the correct answer out of four choices. Word problems show the formula after you answer
4. Correct answers earn stars, and consecutive correct answers build a combo. Your best score (correct count and time) is kept for each grade and mode
5. "📊 View records" shows your past results (date, grade, mode, correct count, time), newest first, paged to fit the screen without scrolling

## What's in each grade

- **Preschool**: Count the pictures (e.g. 3 strawberries 🍓 → choose "3"). From 1 to 10 objects
- **Grade 1**: Addition and subtraction up to 10, plus carrying (e.g. 9 + 4) and borrowing (e.g. 13 − 8)
- **Grade 2**: Two-digit addition and subtraction, multiplication tables
- **Grade 3**: Multiplication (1 digit × 2 digits), division (the reverse of the multiplication tables), three-digit addition and subtraction
- **Grade 4**: Division (2 digits ÷ 1 digit), addition and subtraction with large numbers, multiplication
- **Grade 5**: Decimal addition, subtraction, multiplication and division
- **Grade 6**: Fraction multiplication and division, addition and subtraction with the same denominator

Sound effects play for correct and incorrect answers (please turn your browser's sound on).

## Word problem mode (Grades 1-6)

Generated word problems with randomized numbers, names, and situations — a fresh set every time.

- **Grade 1**: altogether / left over / difference
- **Grade 2**: multiplication, length (m/cm) and capacity (L/dL) units
- **Grade 3**: division, division with remainder, weight (kg/g) and time
- **Grade 4**: large numbers, rectangle area, rounding, two-digit division
- **Grade 5**: decimals and fractions, intro to percentages, intro to speed, averages
- **Grade 6**: ratios, proportion, speed, applied percentages (discounts and increases)
