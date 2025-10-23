# Python Utility Functions - String Parsing & Data Conversion

A collection of utility functions for string parsing, number conversion, date handling, and endian conversion implemented without using Python's built-in conversion functions.

## Overview

This project implements three main utility functions from scratch:
- **conv_num**: String to number conversion (integers, floats, hexadecimal)
- **my_datetime**: Unix timestamp to formatted date conversion
- **conv_endian**: Integer to hexadecimal with endianness control

## Features

### 1. Number Conversion (`conv_num`)

Converts string representations to numeric types:

- **Integers**: `"12345"`, `"-6789"`
- **Floats**: `"123.45"`, `"-0.5"`, `".45"`, `"123."`
- **Hexadecimal**: `"0xFF"`, `"-0xAD4"`

**Returns**: `int`, `float`, or `None` for invalid input

**Examples**:
```python
conv_num("12345")      # Returns: 12345
conv_num("-123.45")    # Returns: -123.45
conv_num("0xFF")       # Returns: 255
conv_num("-0xAD4")     # Returns: -2772
conv_num("invalid")    # Returns: None
```

### 2. Date Conversion (`my_datetime`)

Converts Unix timestamp (seconds since January 1, 1970) to formatted date string.

**Format**: `"MM-DD-YYYY"`

**Features**:
- Leap year handling (including century rules)
- Accurate day/month/year calculation

**Examples**:
```python
my_datetime(0)          # Returns: "01-01-1970"
my_datetime(123456789)  # Returns: "11-29-1973"
my_datetime(9876543210) # Returns: "12-22-2282"
```

### 3. Endian Conversion (`conv_endian`)

Converts integers to hexadecimal strings in big or little endian format.

**Parameters**:
- `num` (int): The integer to convert
- `endian` (str): `'big'` or `'little'` (default: `'big'`)

**Returns**: Hex string with space-separated byte pairs

**Examples**:
```python
conv_endian(954786, 'big')      # Returns: "0E 91 A2"
conv_endian(954786, 'little')   # Returns: "A2 91 0E"
conv_endian(-954786, 'big')     # Returns: "-0E 91 A2"
conv_endian(12345, 'middle')    # Returns: None (invalid endian)
```

## Implementation Details

### Key Constraints
All functions are implemented **without** using:
- Built-in conversion functions (`int()`, `float()`, `hex()`)
- String formatting with built-in conversions
- External libraries for core logic

### Helper Functions

#### `parse_hex(num_str)`
Converts hexadecimal strings to decimal integers using manual digit processing.

#### `parse_float(num_str)`
Parses float strings by separately handling integer and fractional parts using mathematical operations.

#### `parse_integer(num_str)`
Converts decimal strings to integers using place value calculations.

#### `my_datetime_helper_function(year)`
Determines leap years using the Gregorian calendar rules:
- Divisible by 400 → leap year
- Divisible by 100 → not a leap year
- Divisible by 4 → leap year
- Otherwise → not a leap year

#### `convert_to_hex(num)`
Converts positive integers to hexadecimal strings through repeated division by 16.

## Installation

```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

No external dependencies required - uses only Python standard library.

## Usage

```python
from task import conv_num, my_datetime, conv_endian

# Number conversion
number = conv_num("0xFF")
print(f"Hex to decimal: {number}")  # Output: 255

# Date conversion
date = my_datetime(123456789)
print(f"Unix timestamp to date: {date}")  # Output: 11-29-1973

# Endian conversion
big_endian = conv_endian(954786, 'big')
little_endian = conv_endian(954786, 'little')
print(f"Big endian: {big_endian}")      # Output: 0E 91 A2
print(f"Little endian: {little_endian}")  # Output: A2 91 0E
```

## Testing

The project includes a comprehensive test suite using Python's `unittest` framework.

### Running Tests

```bash
python tests.py
```

### Test Coverage
- Valid and invalid input handling
- Edge cases (empty strings, special characters)
- Negative numbers
- Boundary conditions
- Leap year calculations
- Endianness conversions

## Continuous Integration

This project uses GitHub Actions for automated testing and linting.

### CI/CD Pipeline
- **Trigger**: On push and pull request
- **Python Version**: 3.10
- **Linting**: flake8 with strict error checking
- **Testing**: Automated unittest execution

### Workflow Configuration
The CI pipeline:
1. Sets up Python 3.10 environment
2. Installs dependencies (pip, flake8)
3. Runs flake8 linting with:
   - Syntax error detection (E9, F63, F7, F82)
   - Complexity checking (max complexity: 10)
   - Line length enforcement (max: 127 chars)
4. Executes all unit tests

## Project Structure

```
.
├── task.py              # Main implementation file
├── tests.py             # Unit tests
├── .github/
│   └── workflows/
│       └── python-app.yml  # CI/CD configuration
└── README.md            # This file
```

## Error Handling

All functions return `None` for invalid inputs:
- Non-string inputs to `conv_num`
- Invalid numeric formats
- Invalid endian values in `conv_endian`
- Empty or whitespace-only strings

## Contributors

- **Isac Polasak** ([@polasais](https://github.com/polasais))
- **Ammara** ([@mara218](https://github.com/mara218))
- **Israel Polasak** ([@SrulyP](https://github.com/SrulyP))

## License

Educational project - see repository for specific license information.

## Acknowledgments

Developed as part of a software engineering coursework focusing on:
- Low-level string parsing
- Manual type conversion algorithms
- Date/time calculations
- Binary/hexadecimal representations
- Test-driven development
- CI/CD best practices