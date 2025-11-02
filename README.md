# Password Generator

A simple and secure password generator built with Python and Tkinter that allows you to create customized passwords with specific requirements.

## Features

- Generate passwords with customizable length (8-32 characters)
- Control the number of digits in your password
- Add special characters (1-6)
- Choose letter case (Mixed, Lowercase, or Uppercase)
- Include custom strings in your password
- One-click copy to clipboard
- Password strength checker
- User-friendly GUI interface

## Requirements

- Python 3.x
- tkinter
- Pillow (PIL)
- pyperclip

## Installation

1. Clone this repository or download the files
2. Install required packages:
`pip install pillow pyperclip`

3. Ensure you have a `logo.jpg` file in the same directory as the script

## Usage

1. Run the program:
`python password_generator.py`


2. Fill in the required fields (marked with *):
   - Password Length (8-32 characters)
   - Number of Numbers
   - Special Character length (1-6)
   - Select Case preference (Mixed/Lower/Upper)

3. Optionally add a custom string

4. Click "Generate Password" to create your password

5. Use "Copy" button to copy the password to clipboard

6. Use "Strength" checker to verify password strength

## Password Strength Criteria

- **Strong**: 14+ characters with lowercase, uppercase, digits, and special characters
- **Moderate**: 8+ characters with letters and special characters
- **Weak**: Does not meet above criteria

## Interface

The application features:
- Clean, centered window (550x500)
- Logo display
- Input fields for all parameters
- Radio buttons for case selection
- Interactive buttons with hover effects
- Error handling for invalid inputs

## Error Handling

The program validates:
- Numeric inputs for length fields
- Password length range (8-32)
- Special character range (1-6)
- Total length compatibility
- Required field selection

## License

This project is open source and available for personal use.
