# Custom Command Shell in C

A Unix-style command-line shell written from scratch in C, similar to a simplified `bash`.

## Features

- **Built-in commands:**
  - `cd` changes directory
  - `dir` lists a directory's contents
  - `environ` shows environment variables
  - `echo` prints text
  - `clr` clears the screen
  - `help` opens the user manual
  - `pause` pauses the shell until Enter is pressed
  - `quit` exits
- **External commands:** runs any normal program (such as `ls` or `cat`) by creating a child process with `fork` and `execvp`
- **Error handling:** unknown commands show an error and a fresh prompt instead of crashing

## Running it

```bash
cd bin
make
./myshell
```

The full user manual is in [`manual/readme.md`](manual/readme.md).

## Tools

C · POSIX system calls (fork, execvp) · Make


## Author

Built by **Colin Ekedigwe**: [LinkedIn](https://linkedin.com/in/colin-ekedigwe) · [GitHub](https://github.com/ekecolin)
