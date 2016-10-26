## What is a pipe?

1. ​A POSIX pipe is just like a "real pipe" - you can push bytes into one end and they will appear at the other end in the same order.
2. ​However, unlike real pipes, the flow of flow is always in the same direction (while for real pipe, water can flow in both directions!).
3. One file descriptor is used for reading and the other for writing. The system call `pipe` is used to create a pipe.

```c
//classic pattern, always a pair of int, and then pipe() it
int filedes[2];
pipe (filedes);

//You must read from fd[0] and write from fd[1]
printf("read from %d, write to %d\n", filedes[0], filedes[1]);
```

These file descriptors can be used with `read` -

```c
// To read...
char buffer[80];
int bytesread = read(filedes[0], buffer, sizeof(buffer));
```
And `write` - 
```C
write(filedes[1], "Go!", 4);
```

## How can I use pipe to communicate with a child process?
A common method of using pipes is to create the pipe before forking your parent process.

```c
int filedes[2];
pipe (filedes);

pid_t child = fork();
if (child > 0) { /* I am the parent */
    char buffer[80];
    int bytesread = read(filedes[0], buffer, sizeof(buffer));
    // do something with the bytes read    
}
//The child can then send a message back to the parent:
if (child == 0) {
   write(filedes[1], "done", 4);
}
```

## Can I use pipes inside a single process?
Yes, but it is meaningless!

Here's an example program that sends a message to itself:

```c
#include <unistd.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    int fh[2];
    pipe(fh);
    FILE *reader = fdopen(fh[0], "r");
    FILE *writer = fdopen(fh[1], "w");
    // Hurrah now I can use printf rather than using low-level read() write()
    printf("Writing...\n");
    fprintf(writer,"%d %d %d\n", 10, 20, 30);
    fflush(writer);
    
    printf("Reading...\n");
    int results[3];
    int ok = fscanf(reader,"%d %d %d", results, results + 1, results + 2);
    printf("%d values parsed: %d %d %d\n", ok, results[0], results[1], results[2]);
    
    return 0;
}
```

Problem: Block  
Problem with using a pipe in this fashion:  
Since the pipe only has a limited buffering capacity (say real pipe has finite length!), if the pipe is full, then the writing process will block!  
The max size of the buffer is system-dependent; typical values from  4KB upto 128KB.  

Example:

```c
int main() {
    int fh[2];
    pipe(fh);
    int b = 0;
    #define MESG "..............................."
    while(1) {
        printf("%d\n",b);
        write(fh[1], MESG, sizeof(MESG))
        b+=sizeof(MESG);
    }
    return 0;
}
```

See [[Pipes, Part 2: Pipe programming secrets]]
