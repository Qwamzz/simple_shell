# Simple Shell

A UNIX command interpreter written in C, modelled on `sh`. I built it as the
final project of the low-level programming and algorithms track at the ALX
Software Engineering programme. It reads commands from the terminal or from a
file, finds them in the `PATH` and runs them in a child process.

## Features

- **Interactive and non-interactive modes:** type commands at a prompt, or pipe
  them in (`echo "ls -l" | ./hsh`)
- **PATH resolution:** finds executables in the directories listed in `PATH`
- **Command separators and logic:** `;` to chain commands, `&&` and `||` to run
  a command only if the previous one succeeded or failed
- **Variables:** `$?` for the last exit status, `$$` for the shell's process ID,
  and expansion of environment variables
- **Comments:** anything after `#` is ignored
- **History:** commands are saved to `~/.simple_shell_history`
- **Error messages** in the same format as `sh`, with matching exit codes

## Built-in commands

| Command | Description |
|---|---|
| `exit [status]` | Exit the shell with an optional status |
| `env` | Print the environment |
| `setenv VAR VALUE` | Create or change an environment variable |
| `unsetenv VAR` | Remove an environment variable |
| `cd [dir]` | Change directory; `cd -` goes back to the previous one |
| `alias [name[='value']]` | Define or list aliases |
| `history` | Show the command history |
| `help` | Show help for the built-ins |

## Compiling and running

```bash
git clone https://github.com/Qwamzz/simple_shell.git
cd simple_shell
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 *.c -o hsh
./hsh
```

Examples:

```
$ ./hsh
$ ls -l /tmp
$ echo $?
0
$ cd /usr && pwd
/usr
$ exit
```

```bash
echo "pwd; ls" | ./hsh
```

## How it works

1. **Read:** `getline`-style input from the terminal or a file
2. **Parse:** split the line into commands on `;`, `&&` and `||`, then into
   arguments, replacing aliases and variables
3. **Execute:** run a built-in directly, or `fork()` and `execve()` the program
   found in `PATH`, then `wait()` for it
4. **Repeat** until `exit` or end of input

## Project structure

| File | Role |
|---|---|
| `main.c`, `shell_loop.c` | Entry point and the read, parse and execute loop |
| `getLine.c`, `tokenizer.c`, `parser.c` | Input reading, tokenising and finding commands in `PATH` |
| `builtin.c`, `builtin1.c` | Built-in commands |
| `environ.c`, `getenv.c`, `vars.c` | Environment and variable handling |
| `history.c` | Command history |
| `lists.c`, `lists1.c` | Linked lists for the environment, history and aliases |
| `string.c`, `string1.c`, `_atoi.c`, `memory.c`, `realloc.c` | String and memory helpers |
| `errors.c`, `errors1.c`, `exits.c` | Error reporting |
| `shell.h` | Shared types and prototypes |

## Author

Nii Yartey Gidiglo. See [AUTHORS](AUTHORS).
