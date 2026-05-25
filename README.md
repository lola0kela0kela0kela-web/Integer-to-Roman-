* This README file was written by AI

# Integer to Roman Numeral Converter

A simple, lightweight Python command-line utility that takes a standard integer (e.g., `1994`) and converts it into its equivalent Roman Numeral string (e.g., `MCMXCIV`).

## Features
* **Greedy Conversion Algorithm:** Uses a highly efficient lookup array mapping key decimal anchors to their respective Roman symbols.
* **Subtractive Principle Support:** Correctly handles standard Roman numeral subtractive cases like `4` (`IV`), `9` (`IX`), `40` (`XL`), `90` (`XC`), `400` (`CD`), and `900` (`CM`).
* **Interactive CLI:** Prompts the user for real-time input and displays the result instantly in the console.

## How It Works
The script iterates through a static map of value-to-symbol pairs ordered from largest to smallest. For each pair, it repeatedly subtracts the value from the user's input number while appending the corresponding Roman symbol to the result string until the input number becomes smaller than the current anchor value.

## Prerequisites
* Python 3.x installed on your system.

## Usage

1. **Clone or Download** this repository to your local machine.
2. Open your terminal or command prompt and navigate to the project directory.
3. Run the script using Python:

   ```bash
   python converter.py
