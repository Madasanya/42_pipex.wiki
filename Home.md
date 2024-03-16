Welcome to the 42_pipex wiki!

# Link collection

## Basics
### Learning Vids
[Communicating between processes using signals](https://www.youtube.com/watch?v=PErrlOx3LYE&list=RDCMUC6qj_bPq6tQ6hLwOBpBQ42Q&index=8)  
[Communicating between processes (using pipes) in C](https://www.youtube.com/watch?v=Mqb2dVRe0uo)  
[fork() and exec() System Calls](https://www.youtube.com/watch?v=IFEFVXvjiHY)  
[Waiting for processes to finish (using the wait function) in C](https://www.youtube.com/watch?v=tcYo6hipaSA)  
[Simulating the pipe "|" operator in C](https://www.youtube.com/watch?v=6xbLgZpOBi8)  
[The fork() function in C](https://www.youtube.com/watch?v=cex9XrZCU14)  
[Making forked clones more useful with exec()!](https://www.youtube.com/watch?v=kDxjcyHu_Qs)

### Additional Sources
http://www.rozmichelle.com/pipes-forks-dups/  
If the link is not available: https://github.com/Madasanya/hidden/blob/main/PIPES_rozmichelle.pdf

https://csnotes.medium.com/pipex-tutorial-42-project-4469f5dd5901  
https://aljensencprogramming.wordpress.com/2014/05/16/implementing-pipes-in-c/  

Implementation example (good start, but to complicated with unnecesary multiple fd's: http://www.cs.loyola.edu/~jglenn/702/S2005/Examples/dup2.html  
Implementation example (very small, perfect as starting point): https://stackoverflow.com/questions/17630247/coding-multiple-pipe-in-c  

## Manual pages
### access
https://linux.die.net/man/2/access  
https://pubs.opengroup.org/onlinepubs/009695299/functions/access.html

### execve
https://man7.org/linux/man-pages/man2/execve.2.html

### dup2
https://linux.die.net/man/2/dup2

### waitpid
https://linux.die.net/man/2/waitpid

### wait
https://man7.org/linux/man-pages/man2/wait.2.html

## Further Basics
### About environmental variables
https://www.gnu.org/software/libc/manual/html_node/Standard-Environment.html

### PATH
http://www.linfo.org/path_env_var.html#:~:text=PATH%20Definition,commands%20issued%20by%20a%20user.

### FDs and Fork
https://unix.stackexchange.com/questions/91058/file-descriptor-and-fork
### Fork and wait
https://www.geeksforgeeks.org/wait-system-call-c/
### Number of processes
https://stackoverflow.com/questions/29244170/display-number-of-processes-in-loop-with-fork

### Overwrite existing files with O_TRUNC (simulation of >)
https://stackoverflow.com/questions/23092040/how-to-open-a-file-which-overwrite-existing-content/23092113


## Exiting and closing
_It is not possible to make a clean pipex without using signals, as after exec we are killing the child which leads to a return value of -1 in the waitpid (and that leads to errno = 10: No child process)_

https://stackoverflow.com/questions/59070992/why-does-a-process-create-a-zombie-if-execv-fails-but-not-if-execv-is-successfu
https://titanwolf.org/Network/Articles/Article?AID=fff1c258-e989-493a-917f-6a075610ccd0

https://stackoverflow.com/questions/34625123/how-to-correctly-wait-for-execve-to-finish

_It's not safe to call exit() after a failed exec() in a child process. One of the things exit() does is flush all buffered streams, and since the child process is a copy of the parent process and contains a copy of any data that the parent had buffered when fork() was called, the child process will then flush that data into the parent's files. You need to call the POSIX _exit() or standard C _Exit() function instead._

Aus <https://stackoverflow.com/questions/59070992/why-does-a-process-create-a-zombie-if-execv-fails-but-not-if-execv-is-successfu> 

**Not done as _exit() is not an allowed function due to subject**


## FD and Memory Management
### Open file desriptors with grep on VS Code
https://www.reddit.com/r/C_Programming/comments/a1w5ff/valgrind_detects_87_open_fds/
-> try to directly open Ubuntu Terminal and run following command:
"valgrind --leak-check=yes --leak-check=full --show-leak-kinds=all -s --trace-children=yes --track-fds=yes ./pipex infile "grep e" "sort" user2"

### Close fds (shown by valgrind) on exit:
https://stackoverflow.com/questions/13279749/valgrind-track-fds-yes-without-fds-0-1-2

### Standard fd (0, 1, 2) closing in child processes
https://stackoverflow.com/questions/28761631/valgrind-detect-fd-leak-of-its-own

### Ls memory leaks
```ls``` provides memory leaks that can't be avoided:  
https://cs50.stackexchange.com/questions/4163/memory-leaks-found-in-system-programs

### Sort memory leaks
```sort``` provides memory leaks that can't be avoided:  
https://stackoverflow.com/questions/67226661/simple-shell-in-c-valgrind-shows-memorry-leaks-for-sort-command

## General project implementation alignment
### Backtick notation
**Backtick notation was not considered for input parameter** due to following links:  
https://unix.stackexchange.com/questions/73989/why-do-unix-man-pages-use-double-backticks-in-place-of-double-quotes/73996  
https://42born2code.slack.com/archives/CMX2R5JSW/p1637811267040900  
https://unix.stackexchange.com/questions/204868/man-page-quotation-characters/204880#20488  

***********************************************************

Where are Pipes stored at? Stack or Heap? KERNEL!!!! :D






