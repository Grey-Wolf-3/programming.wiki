Files
-----

In order to read and write files, Java insists to catch IO exceptions.
Without having a try - catch statement there will be compiler error.

==========
FileReader:
==========
Class for reading character files;

Constructors:
- FileReader(String fileName)
- FileReader(File file)
- FileReader(FileDescriptor fd)

Methods:


FileWriter:

===============
BufferedReader:
===============
BufferedReader(Reader in): creates buffering character input stream with defaul-sized input buffer.
BufferedReader(Reader in, int sz) : creates buffering character input stream with sz-sized input buffer.

Methods:
String readLine(): reads a line of text
int read(): reads a single character
void close(): closes the stream

FileInputStream:
