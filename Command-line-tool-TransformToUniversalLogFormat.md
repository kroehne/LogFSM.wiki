The command line tool 'TransformToUniversalLogFormat' provides access to the routines implemented in LogFSM for converting log data outside the R environment. It is part of the [Releases](https://github.com/kroehne/LogFSM/releases) of LogFSM and can be downloaded as ZIP archive *TransformToUniversalLogFormat_Command_Line_Tools_Multi_OS_{Version}.zip*, containing the compiled binary for the platforms Windows, MacOS and Linux. 

Usage: 

1) First, save the raw data to a directory (input). 
2) Then create a directory where the converted log data will be stored. 
3) Now call the command target tool, and specify the following parameters: 

   - i / input: the absolute path to the input folder.
   - r / rawformat: specify the raw format (either 'ibsdraw01a', 'nepsrawv01a', 'irtlibv01a', 'ibfirebase01a', 'taopci01a', 'pisabqzip01a', 'pisabqzip01b', 'pisabqzip01c' or 'eeibraprawv01a')
