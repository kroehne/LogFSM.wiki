The command line tool 'TransformToUniversalLogFormat' provides access to the routines implemented in LogFSM for converting log data outside the R environment. It is part of the [Releases](https://github.com/kroehne/LogFSM/releases) of LogFSM and can be downloaded as ZIP archive *TransformToUniversalLogFormat_Command_Line_Tools_Multi_OS_{Version}.zip*, containing the compiled binary for the platforms Windows, MacOS and Linux. 

## Usage

1) First, save the raw data to a directory (input). 
2) Then create a directory where the converted log data will be stored. 
3) Call the command target tool, and specify the following parameters: 

   - <code>i / input</code>: the absolute path to the input folder.
   - <code>r / rawformat</code>: specify the raw format (either 'ibsdraw01a', 'nepsrawv01a', 'irtlibv01a', 'ibfirebase01a', 'taopci01a', 'pisabqzip01a', 'pisabqzip01b', 'pisabqzip01c' or 'eeibraprawv01a')

In addition, at least one output format must be specified.  The output format is selected by specifying a file name for the data in the corresponding format:

   - <code>z / zcsv</code>: Output file name for the generated universal log format, type zip-compressed CSV (i.e., absolute path to the zip file containing log data as CSV files, one file for each event type).
   - <code>x / xes</code>: Output file name for the generated log file, type XES (i.e., absolute path to the XES file containing log data as .gzip file, if flag SERIALIZERAWXML is not provided, or as .xml file otherwise).
   - <code>s / stata</code>: Output file name for the generated universal log format, type Stata (i.e., absolute path to the zip file containing log data as Stata files, one file for each event type). 
   - <code>q / spss</code>: Output file name for the generated universal log format, type SPSS / PSPP (i.e., absolute path to the zip file containing log data as SPSS / PSPP files, one file for each event type).
   - <code>o / xlsx</code>: Output file name for the generated universal log format, type  open office XLSX (i.e., absolute path to XLSX file containing log data, one sheet for each event type).

Finally, further parameters can be specified (optional):
  
  - <code>m / mask</code>: File filter mask. Only files that match the specified mask will be used (e.g., *.jsonl).
  - <code>v / verbose</code>: Request verbose output messages.
  - <code>e / excludedelements</code>: Element names (i.e., items, units or tasks), that should be ignored.
  - <code>f / flags</code>: Optional flags to be used for the specific transformation (described in section 'Flags & Arguments' below). Multiple flags can be combined using `-` as the separator. 

Example Call:

<pre>
TransformToUniversalLogFormat -i D:/demo/in/ -z D:/demo/out/zcsv.zip -x D:demo/out/xes.zip -r taopci01a -f SERIALIZERAWXMLZIP -v
</pre>

## Input Formats

### ItemBuilder Static Delivery (IBSD)

<code>/r ibsdraw01a</code>: Data stored as jsonl files as provided by the online deployment software IBSD.

Optional Parameters: 

 - <code>w / web</code>: URL for download data. 
 - <code>u / user</code>: User name for web access.
 - <code>p / password</code>: Password for web access. 

If the parameter <code>w / web</code> is specified, the tool ties to download data from the IBSD webserver using  <code>u / user</code> and  <code>p / password</code>. Downloaded data are stored in the specified input folder before applying the requested data format transformation. 

### IRTlib Player

<code>/r irtlibv01a</code>: Data stored as zip archives as provided by the deployment software IRTlib.

If the parameter <code>w / web</code> is specified, the tool ties to download data from the IRTlib webserver using  <code>k / key</code> as API key. Downloaded data are stored in the specified input folder before applying the requested data format transformation. 

Optional Parameters: 
 - <code>w / web</code>: URL for download data. 
 - <code>k / key</code>: API-Key for web access. 
 - Time offset via <code>a / arguments</code>: It is possible to define <code>?utcoffset=1</code> to specify a time offset. 

### IBFirebase (Experimental)

<code>/r ibfirebase01a</code>: Data stored in a firebase database by an experimental firebase hosting for CBA ItemBuilder items. 

Optional Parameters: 

 - <code>w / web</code>: URL for download data. 
 - <code>u / user</code>: User name for web access.
 - <code>p / password</code>: Password for web access. 
 - <code>k / key</code>: API-Key for web access. 

If the parameter <code>w / web</code> is specified, the tool ties to download data from the IBSD webserver using  <code>u / user</code> and  <code>p / password</code>. Downloaded data are stored in the specified input folder before applying the requested data format transformation. 

### TAO-PCI (Under Development)

<code>/r taopci01a</code>: CSV files exported from TAO using https://github.com/DIPFtba/fastib2pci

### PIAAC R1 (only data from PIAAC Round 1)

<code>/r piaacr1txt01a</code>: TXT files with preprocessed raw log data from https://piaac-logdata.tba-hosting.de

### NEPS-RAP (Outdated)

<code>/r nepsrawv01a</code>: Raw files provided by the assessment platform used in NEPS with RAP ItemBuilder

### CBA ItemBuilder RAP Execution Environment (Outdated)

<code>/r eeibraprawv01a</code>: Data provided by CBA ItemBuilder Execution Environment for RAP ItemBuilder

## Output Formats

### Zipped CSV 

<code>z / zcsv</code>: If a filename provided to this argument, log data are provided as zip archive with csv files. A table listing all log events (<code>Log.csv/code>) and one table for each event type will be provided (<code>Log.{Event Type}.csv</code>). CSV files are created using ";" as the separator. 

Optional Flags:

- <code>INCLUDEFLAT</code>: Include also the *Flat and Sparse* log data table (<code>FlatAndSparseLogDataTable.csv</code>). 
- <code>SKIPRESULTS</code>: If not specified, a *Results* table will be created if possible (<code>Results.csv</code>).  

Optional Parameters: 

- <code>outputtimestampformatstring</code>: Format string used to format timestamps (default is "dd.MM.yyyy HH:mm:ss.fff")
- <code>outputrelativetimeformatstring</code>: Format string used to format relative timestamps (if not specified, the relative time will be reported in total milliseconds)

### Zipped Stata
 
<code>s / stata</code>: If a filename is provided to this argument, log data are provided as zip archive with stata files. A table listing all log events (<code>Log.dta/code>) and one table for each event type will be provided (<code>Log.{Event Type}.dta</code>). Stata files are provided in Stata Version 13 file format. 

Optional Flags:

- <code>INCLUDEFLAT</code>: Include also the *Flat and Sparse* log data table (<code>FlatAndSparseLogDataTable.dta</code>). 
- <code>SKIPRESULTS</code>: If not specified, a *Results* table will be created if possible (<code>Results.dta</code>).  

Optional Parameters: 

- <code>outputtimestampformatstring</code>: Format string used to format timestamps (default is "dd.MM.yyyy HH:mm:ss.fff")
- <code>outputrelativetimeformatstring</code>: Format string used to format relative timestamps (if not specified, the relative time will be reported in total milliseconds)
 
### Zipped SPSS

<code>q / spss</code>: If a filename is provided to this argument, log data are provided as zip archive with SPSS files. A table listing all log events (<code>Log.sav/code>) and one table for each event type will be provided (<code>Log.{Event Type}.sav</code>).  

Optional Flags:

- <code>INCLUDEFLAT</code>: Include also the *Flat and Sparse* log data table (<code>FlatAndSparseLogDataTable.sav</code>). 
- <code>SKIPRESULTS</code>: If not specified, a *Results* table will be created if possible (<code>Results.sav</code>).  

Optional Parameters: 

- <code>outputtimestampformatstring</code>: Format string used to format timestamps (default is "dd.MM.yyyy HH:mm:ss.fff")
- <code>outputrelativetimeformatstring</code>: Format string used to format relative timestamps (if not specified, the relative time will be reported in total milliseconds)
 

### Open-Office XLSX

<code>o / xlsx</code>: If a filename is provided to this argument, log data are provided as open-office XLSX file. A table listing all log events (sheet <code>Log</code>) and one table for each event type will be provided (sheet <code>Log.{Event Type}</code>).  

Optional Flags:

- <code>INCLUDEFLAT</code>: Include also the *Flat and Sparse* log data table (<code>FlatAndSparseLogDataTable.sav</code>). 
- <code>SKIPRESULTS</code>: If not specified, a *Results* table will be created if possible (<code>Results.sav</code>).  
 
### eXtensible Event Stream (XES)

<code>x / xes</code>: If a filename is provided to this argument, log data are provided in the [XES](https://xes-standard.org/) format. No result data are included. By default, the XES file will be a gzip.

Optional Flags:

- <code>SERIALIZERAWXML</code>: Create raw XML file.
- <code>SERIALIZERAWXMLZIP</code>: Create raw XML file and compress as ZIP. 

## Flags & Arguments

Flags: 

 - <code>NUMERICPERSONIDENTIFIER</code>: Possible optimization, if person identifiers are only numbers.
 - <code>SKIPRELATIVETIMEUPDATE</code>: Skip the update of relative times after reading the data. 

Arguments:

 - <code>personidentifier</code>: Name of the column used for the person identifier

