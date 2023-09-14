# FilzaArduino Library Wiki

## Introduction

The FilzaArduino library is a powerful and flexible library for working with files and directories on an SD card using an Arduino. It provides a high-level, easy-to-use API for creating, reading, writing, moving, and deleting files, as well as creating, listing, and removing directories.

## Features

The FilzaArduino library includes the following features:

- **File Operations**: Open, close, read, write, move, rename, and delete files.
- **Directory Operations**: Create, list, and remove directories.
- **File Information**: Get the size of a file and calculate its checksum.
- **Timestamps**: Get and set the creation, access, and modification timestamps of files.
- **Debugging**: Print debug messages to the serial monitor.

## Dependencies

The FilzaArduino library depends on the following libraries:

1. **SD Library**: This is a standard library included with the Arduino IDE. It provides functions for reading from and writing to SD cards.
2. **SdFat Library**: This is a more advanced library for working with SD cards. It provides additional features not found in the standard SD library, such as support for long filenames and the ability to get and set file timestamps.

## Installation

To install the FilzaArduino library:

1. Download the latest version of the library from the GitHub repository.
2. Open the Arduino IDE.
3. Go to Sketch > Include Library > Add .ZIP Library...
4. Navigate to the downloaded .zip file and click Open.

The FilzaArduino library should now be installed and ready to use.

## Usage

Here's an example of how to use the FilzaArduino library:

```cpp
#include "FilzaArduino.h"

// Create a new FilzaArduino object
FilzaArduino filza("/path/to/directory", "filename.txt");

// Open the file in write mode
if (filza.open(FILE_WRITE)) {
  // Write some data to the file
  filza.writeLine("Hello, world!");
  
  // Close the file
  filza.close();
}

// Open the file in read mode
if (filza.open(FILE_READ)) {
  // Read a line from the file
  String line = filza.readLine();
  
  // Print the line to the serial monitor
  Serial.println(line);
  
  // Close the file
  filza.close();
}

// Get the creation timestamp of a file
uint32_t timestamp = filza.getTimestamp("filename.txt");

// Print the timestamp to the serial monitor
Serial.println(timestamp);

// Set the creation timestamp of a file
filza.setTimestamp("filename.txt", timestamp);
```

This example demonstrates how to create a new `FilzaArduino` object, open a file in write mode, write some data to the file, close the file, open the file in read mode, read a line from the file, print the line to the serial monitor, close the file again, get the creation timestamp of a file, print the timestamp to the serial monitor, and set the creation timestamp of a file.

## API Reference

Here's a brief overview of some of the methods provided by the FilzaArduino class:

- `FilzaArduino(const char *path, const char *filename)`: Constructor that creates a new `FilzaArduino` object for a specified path and filename.
- `~FilzaArduino()`: Destructor that closes any open files when a `FilzaArduino` object is destroyed.
- `bool exists()`: Checks if a file exists.
- `bool remove()`: Removes a file.
- `bool open(uint8_t mode)`: Opens a file in a specified mode (e.g., `FILE_READ` or `FILE_WRITE`).
- `void close()`: Closes an open file.
- `void save(float value)`: Saves a float value to an open file.
- `void save(const String &value)`: Saves a string value to an open file.
- `float readFloat()`: Reads a float value from an open file.
- `String readString()`: Reads a string from an open file.
- `void writeLine(const String &line)`: Writes a line to an open file.
- `String readLine()`: Reads a line from an open file.
- `void writeBytes(const uint8_t *buffer, size_t size)`: Writes bytes to an open file.
- `size_t readBytes(uint8_t *buffer, size_t size)`: Reads bytes from an open file.
- `void appendLine(const String &line)`: Appends a line to an open file.
- `void move(const char *newPath)`: Moves a file to a new path.
- `void rename(const char *newName)`: Renames a file.
- `bool createDirectory(const char *path)`: Creates a directory at a specified path.
- `bool removeDirectory(const char *path)`: Removes a directory at a specified path.
- `void listDirectory(const char *dirname, int numTabs = 0)`: Lists the contents of a directory.
- `void changeDirectory(const char *path)`: Changes the current directory to a specified path.
- `size_t getFileSize(const char *filename)`: Gets the size of a file.
- `uint32_t getTimestamp(const char *filename)`: Gets the creation timestamp of a file.
- `void setTimestamp(const char *filename, uint32_t timestamp)`: Sets the creation timestamp of a file.

## Conclusion

The FilzaArduino library is a powerful tool for working with files on an SD card using an Arduino. Whether you're building a data logger, a music player, or any other project that involves reading or writing files on an SD card, this library can make your life much easier. Give it a try today! 

## Future Work

As for new features, here are some suggestions:

1. **File Compression**: You could add methods to compress and decompress files. This could be useful for saving storage space on the SD card.
2. **File Streaming**: You could add methods to stream data from a file. This could be useful for applications that need to process large amounts of data that can't be loaded into memory all at once.
3. **Directory Copying**: You could add a method to copy directories (including all subdirectories and files). Currently, your library supports moving files, but not entire directories.
4. **File Locking**: You could add methods to lock and unlock files. This could be useful in multi-threaded applications to prevent race conditions.
5. **File Versioning**: You could add a feature to keep track of different versions of a file. This could be useful for applications where it's important to keep track of changes over time.

Remember, when adding new features, it's important to consider how they will be used, how they will affect the performance and memory usage of your library, and how they will interact with existing features. Always thoroughly test new features to ensure they work correctly and don't introduce new bugs into your code.