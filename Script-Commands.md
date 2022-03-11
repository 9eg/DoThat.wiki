# Script Commands / Script Programming
DoThat uses its own scripting language to perform actions. Think of it like AutoHotKey but different. DoThat uses a custom parser with the name 'DoThat.exe'.

# Common Script Commands
| Command Name | Usage | Added |
| ----------- | ------ | ----- |
| PLAYSOUND | Plays a sound from a list of supported sounds. Supported sounds are 'ASTERISK', 'BEEP', 'EXCLAMATION', 'HAND', and 'QUESTION'.| 0.0.0.1-Debug | WAIT | Waits a certain amount of milliseconds before moving on to the next action. | 0.0.0.1-Debug |
| START | Starts a program using a Process handler. | 0.0.0.1-Debug |
| MESSAGE | Sends the user a message using a message-box. | 0.0.0.1-Debug |
| SENDKEYS | Allows you to send a key to the machine. | 0.0.0.1-Debug |
| BROWSER | Allows you to google search something. | 0.0.0.1-Debug |
| SHELL | Spawns and executes a new command-line shell. Also allows you to perform commands in the said shell. | 0.0.0.1-Debug |

# SENDKEYS Special Constants
| Key Name | Key Code |
| -------- | -------- |
| BACKSPACE | {BACKSPACE} |
| BREAK | {BREAK} |
| CAPS LOCK | {CAPSLOCK} |
| DELETE | {DELETE} |
| DOWN ARROW | {DOWN} |
| END | {END} |
| ENTER | {ENTER} |
| ESCAPE | {ESC} |
| HELP | {HELP} |
| HOME | {HOME} |
| INSERT | {INSERT} |
| LEFT ARROW | {LEFT} |
| NUMBER LOCK | {NUMLOCK} |
| PAGE DOWN | {PGDN} |
| PAGE UP | {PGUP} |
| PRINT SCREEN | {PRTSC} |
| RIGHT ARROW | {RIGHT} |
| SCROLL LOCK | {SCROLLLOCK} |
| TAB | {TAB} |
| UP ARROW | {UP} |
| F1 | {F1} |
| F2 | {F2} |
| F3 | {F3} |
| F4 | {F4} |
| F5 | {F5} |
| F6 | {F6} |
| F7 | {F7} |
| F8 | {F8} |
| F9 | {F9} |
| F10 | {F10} |
| F11 | {F11} |
| F12 | {F12} |
| F13 | {F13} |
| F14 | {F14} |
| F15 | {F15} |
| F16 | {F16} |
| KEYPAD ADD | {ADD} |
| KEYPAD SUBTRACT | {SUBTRACT} |
| KEYPAD MULTIPLY | {MULTIPLY} |
| KEYPAD DIVIDE | {DIVIDE} |
| SHIFT + ? | + |
| CTRL + ? | ^ |
| ALT + ? | % |