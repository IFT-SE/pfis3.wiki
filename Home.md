# Converting a pfig.log file into a sqlite3.db file
The PFIG plugin for PFIS was originally designed for a different database format that assumed that there was already a database running and available somewhere. For PFIS3 and other models derived from it, you must first convert the files to a sqlite3 format. To do so, follow these instructions:

1. Open the pfig.log file in a text editor
2. Delete the top 2 lines from the top of the file. The new first line should start with insert.
3. Append a semicolon (;) to the end of each line in the file. You can do a find on newline ('\n') and replace it with newline + semicolon ('\n;'). In vim this is done with the command :`s/\n/\n;/g` Double check and make sure that the last line also has a semicolon.
4. Add this line to the top of the file: `CREATE TABLE logger_log ( id INTEGER IDENTITY, user VARCHAR(50), timestamp TIMESTAMP, action VARCHAR(50), target VARCHAR, referrer VARCHAR, agent VARCHAR(50));`
5. Rename the file so that the extension in '.sql'
6. Open a terminal and `cd` into the directory containing your sql file. I'll assume this file is called data.sql
7. In the terminal type `sqlite3` and press enter. sqlite3 should open.
8. Type the following command `.read data.sql` and press enter.
9. Save the database by typing `.backup data.db` and press enter. This will create a file called data.db in the directory.