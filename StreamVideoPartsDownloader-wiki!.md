# Welcome to the StreamVideoPartsDownloader wiki!
## 1 Usage
### 1.1 Grab "*ts" file links
  Use "Grab any media" browser extension to find video source ("*.ts" files) on stream videos. There can be many links with "*.ts" . But you need only one to generate the links to the other *ts files.
### 1.2 Generate link
  Copy Paste the link to the program link textfield. The links usually looks like https://www.xzc.ddd.com/.../yourvidfile-part4.ts. Put  "**" to place of "4". The program will generate the links to a "output.txt" file. You have to give a start number(usually 1 or 0 ) and an ending number. Those numbers will be write in the links.
### 1.3 Download
 Click on the "Download" button to start the Download session. The files will be downloaded to the main program's directory.
### 1.4 Merge
 Merge the *.ts files to one file. (For example: In windows you can merge it into one file int the Command Line: copy /b *.ts joined_files.ts ) Be careful it will merge alphabetical order. It will merge "part10" after "part1" not part2.