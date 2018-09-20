This page lists the commands and configuration for the Channel Dump plugin.


# Commands
- Dump:
  - Syntax: `Dump (latest message ID) (earliest message ID) [filename]`
  - Permissions: `MANAGE_MESSAGES`
  - Runs anywhere
  - Description:  
Collects all the messages between the given latest and earliest messages inclusively and generates a text file with all their text contents.  
If no filename is given, the file will be named after utcnow() timestamp.  
The dumped text file is formatted to include timestamps, usernames and the contents of the message as follows:
```
author#1234 @ 2018-01-01 12:00:00
The text of the message including any markdown symbols.
```  