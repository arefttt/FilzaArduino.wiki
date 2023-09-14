# FilzaArduino Library Wiki

Welcome to the FilzaArduino Library Wiki! This wiki provides comprehensive documentation for the FilzaArduino library, a robust and user-friendly library designed to simplify file operations on an SD card when using an Arduino.

## Table of Contents
1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Usage](#usage)
4. [API Reference](#api-reference)
5. [Examples](#examples)
6. [Future Enhancements](#future-enhancements)
7. [Contributing](#contributing)

## Introduction
FilzaArduino provides a high-level, intuitive interface for creating, reading, and writing files, making it significantly easier to work with files on an SD card.

## Installation
To install the FilzaArduino library, download the latest release from the GitHub repository and add it to your Arduino IDE.

## Usage
To use the FilzaArduino library, include the `FilzaArduino.h` header file in your sketch and create a `FilzaArduino` object for the file you want to work with.

## API Reference
- `FilzaArduino(const char *path, const char *filename)`: Constructor that creates a `FilzaArduino` object for a file located at the specified path.
- `~FilzaArduino()`: Destructor that closes the file if it's open.
- `bool exists()`: Checks if the file exists.
- `bool remove()`: Removes the file.
- `bool open(uint8_t mode)`: Opens the file in the specified mode.
- `void close()`: Closes the file.
- `void save(float value)`: Saves a float value to the file.
- `float read()`: Reads a float value from the file.
- `void writeLine(const String &line)`: Writes a line to the file.
- `String readLine()`: Reads a line from the file.
- `void writeBytes(const uint8_t *buffer, size_t size)`: Writes bytes to the file.
- `size_t readBytes(uint8_t *buffer, size_t size)`: Reads bytes from the file.

## Examples
Here's an example of how to use the FilzaArduino library:

```cpp
#include "FilzaArduino.h"

void setup() {
  Serial.begin(9600);

  // Create a FilzaArduino object for a file named "data.aff" in the "records" directory
  FilzaArduino handler("/records", "data.aff");

  // Check if the file exists
  if (!handler.exists()) {
    Serial.println("File does not exist.");
    return;
  }

  // Write some lines to the file
  handler.writeLine("Temperature,Humidity");
  handler.writeLine("25.6,40");
  handler.writeLine("26.1,38");
  
  Serial.println("Data written to file.");
}

void loop() {
  // Nothing to do here
}
```

## Future Enhancements
We're constantly working on improving FilzaArduino and adding new features. Here are some enhancements we're considering for future updates:
- Support for additional data types for reading and writing.
- Append mode for adding data to an existing file without overwriting it.
- Methods for moving and renaming files.
- More advanced error handling and reporting.

## Contributing
We value feedback from our users. If you have any suggestions or feature requests, please feel free to share them with us!