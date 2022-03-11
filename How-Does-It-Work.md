# Usage And Details
DoThat works by reading a script file line-by-line and determining the information of the first part of the line and seeing if it's a valid start for a command. Once that is completed, it will split and replace the command to get the output. An example:

> START NOTEPAD -> "START " & "NOTEPAD" -> REMOVE FIRST PART -> LEFT WITH "NOTEPAD" -> Process.Start("notepad") -> CONTINUE? -> DONE -> EXIT

# Execute Security
It is recommended to never run any script you find online. If you are tempted, please check the source of the script. It should be viewable. If not, then it's not a valid script and may be malicious.