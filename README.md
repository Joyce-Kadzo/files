# ⭐ Text File Decorator ⭐

A Python script that reads text from a file, decorates each line with stars, and saves the modified content to a new file.

## Overview

This program transforms text files by adding star emojis (⭐) to each non-empty line of the input file. It provides a simple yet practical example of file I/O operations in Python with proper error handling.

## Features

- Reads content from any text file
- Adds decorative stars to each line of text
- Creates a new modified file with "modified_" prefix
- Handles common file errors gracefully
- Interactive command-line interface

## How It Works

1. **File Reading**: Opens and reads the content of a user-specified file
2. **Content Modification**: Decorates each non-empty line with star emojis (⭐)
3. **File Writing**: Saves the transformed content to a new file
4. **Error Handling**: Manages common file operation errors

## Usage

1. Run the script:
   ```bash
   python text_decorator.py
   ```

2. When prompted, enter the filename you want to process:
   ```
   Enter the filename to read: example.txt
   ```

3. The program will create a new file with the modified content:
   ```
   Success! Modified file saved as 'modified_example.txt'
   ```

## Example

**Input File (example.txt):**
```
Hello World
This is a test file
Python is awesome
```

**Output File (modified_example.txt):**
```
⭐ Hello World ⭐
⭐ This is a test file ⭐
⭐ Python is awesome ⭐
```

## Code Structure

The program consists of three main functions:

1. `read_file(filename)`: Reads content from a file
2. `modify_content(content)`: Adds stars to each line of text
3. `write_file(new_filename, content)`: Writes content to a new file

## Error Handling

The program handles common file operation errors:
- `FileNotFoundError`: When the specified file doesn't exist
- `OSError`: When there are permission issues or other OS-related errors

## Customization

You can easily modify the `modify_content()` function to implement different transformations:

```python
# Alternative modification examples:

# Add different decorations
def modify_content(content):
    lines = content.split("\n")
    modified = "\n".join([f"🎉 {line} 🎉" for line in lines if line.strip()])
    return modified

# Number each line
def modify_content(content):
    lines = content.split("\n")
    modified = "\n".join([f"{i+1}. {line}" for i, line in enumerate(lines) if line.strip()])
    return modified

# Convert to uppercase
def modify_content(content):
    lines = content.split("\n")
    modified = "\n".join([f"⭐ {line.upper()} ⭐" for line in lines if line.strip()])
    return modified
```

## Requirements

- Python 3.x
- Read access to input files
- Write permission in the current directory

## Limitations

- Only processes text files (not binary files)
- Doesn't handle extremely large files (memory constraints)
- Modifications are limited to adding decorations around lines

## Potential Enhancements

1. Add support for command-line arguments
2. Implement multiple decoration styles
3. Add options for processing multiple files
4. Create a GUI version
5. Add support for different file encodings
6. Implement batch processing of multiple files

## File Structure

```
project/
├── text_decorator.py    # Main Python script
├── example.txt          # Sample input file (create your own)
└── modified_example.txt # Generated output file
```

## Author

This utility was created to demonstrate file manipulation in Python with clean code practices and proper error handling.
