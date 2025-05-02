# Process and Execution

This section covers functions related to creating new processes and executing programs, as well as managing inter-process communication (IPC) using pipes and duplicating file descriptors. These are crucial for features like CGI in a web server, where the server must spawn a child process to execute a script or program. We’ll explain them with simple analogies and examples as if you’re a beginner at 42.

## fork()

`fork()` creates a **new process** by duplicating the current process. The result is two processes running concurrently: the original (parent) and the new one (child). They are almost identical copies at the moment of `fork()`, except for one key difference: the return value of `fork()` tells each process whether it’s the parent or the child.

* **Purpose:** Create a new process. After `fork()`, you have two processes executing the same program code.
* **Analogy:** Think of a single chef working in a kitchen (a process). When the chef needs help, they **“fork”** – magically cloning themselves. Now there are two chefs (processes) working in parallel. They start at the same point in the recipe (code) but can take on different tasks from that moment. The original chef is the parent, the clone is the child.
* **Return value:** `fork()` returns **0 in the child process**, and returns the **child’s PID (process ID) in the parent process**. If `fork()` fails, it returns -1 in the parent (no child is created).
* **Usage:** Typically, you call `pid_t pid = fork();` and then use an `if` statement to branch logic:

  * If `pid == 0`, you are in the child process. The child can execute different code (e.g., call `execve()` to run a new program).
  * If `pid > 0`, you are in the parent. The return value is the child’s process ID, which you might use in `waitpid()` or for logging.
  * If `pid < 0`, the fork failed (maybe due to system limits) – handle the error (check `errno`).
* **Memory:** The child process gets a **copy** of the parent’s memory (using a mechanism called copy-on-write to be efficient). File descriptors are duplicated: the child inherits copies of the parent’s open file descriptors (they refer to the same open files/pipes, etc.). This is why after a fork, both parent and child can, for example, write to the same open file or socket if they both have the descriptor.

**Example:**

```c
#include <unistd.h>   // for fork()
#include <stdio.h>    // for printf()

pid_t pid = fork();
if (pid < 0) {
    perror("fork failed");
    exit(1);
}
else if (pid == 0) {
    // Child process
    printf("Hello from the child process! My PID is %d\n", getpid());
    // The child could do something independent here, then _exit or exit.
}
else {
    // Parent process
    printf("Hello from the parent process! My child’s PID is %d\n", pid);
    // The parent can continue doing other work or wait for the child.
}
```

* **Mnemonic:** *Fork in the road*: one process splits into two paths. Remember that after a fork, **two processes** are running the code after the `fork()` call.
* **Gotcha:** Both processes continue from the point *after* the fork call. So if you’re not careful, code may run twice (once in each process). That’s why we usually immediately distinguish parent vs child with the return value.
* **Usage in Webserv:** `fork()` is often used to launch a CGI script or program. The server (parent) forks, the child process then `execve()`s an external program (like a PHP interpreter or a Python script) to handle dynamic content, while the parent continues handling other clients. The parent might use `waitpid()` to clean up the child later.

## execve()

`execve()` replaces the current process’s code and memory with a new program. It is one of the family of `exec` functions (`execl`, `execp`, etc.); `execve` is the most low-level form. When you call `execve()`, the current process becomes the new program – it does **not create a new process**. This is why `execve()` is often used right after `fork()`: the child process swaps its program image to run the desired new program, while the parent stays running the original code.

* **Purpose:** Execute a new program within the current process, replacing the old program.
* **Analogy:** It’s like a **costume change or a role swap** for the process. Imagine the child process from the fork analogy: initially it’s a clone of the parent (same outfit, same role). Calling `execve()` is like the child taking off that outfit and putting on a completely new one, becoming a different character. It’s the same actor (same process ID), but now performing a different script (program).
* **Mnemonic:** *execve: execute (exec) with vector and environment*. The “v” in `execv` stands for **vector** (an array of arguments), and “e” stands for **environment** (an array of environment variables). This reminds you that `execve` takes `argv` and `envp` arrays.
* **Usage:** `int execve(const char *path, char *const argv[], char *const envp[]);`

  * `path`: the path to the executable file you want to run (e.g., `/usr/bin/python` or a script with a shebang, etc.).
  * `argv`: an array of argument strings for the new program. By convention, `argv[0]` is the program name, and the array must be terminated by a NULL pointer.
  * `envp`: an array of strings for the environment variables (also NULL-terminated). You can typically pass the current process’s environment or modify it. If you have a `char **environ` global, you could pass that. In many cases, you can also use `execv` or `execvp` which automatically inherit the environment; but since `execve` is allowed, you might need to provide `envp`. You can pass `envp = NULL` on some systems to inherit the environment, but POSIX says `envp` should not be NULL. Safer is to pass the existing environment.
* **Return value:** On success, `execve` **does not return**. The current process image is gone, replaced by the new program – so you won’t get back to continue your old code. If `execve` returns at all, it means it failed (returns -1 and sets `errno`). Common reasons for failure: the file doesn’t exist (ENOENT), it’s not executable or you lack permission (EACCES), or the arguments/env are too large (E2BIG).
* **Typical pattern:**

  1. `pid = fork()`
  2. In child (pid == 0): prepare arguments, call `execve(...)`. If execve fails, use `_exit()` to exit the child.
  3. In parent: perhaps close unused file descriptors, maybe use `waitpid()` to wait for child’s completion, etc.

**Example (fork + execve to run `ls -l`):**

```c
#include <unistd.h>  // for fork(), execve()
#include <stdio.h>   // for perror()
#include <stdlib.h>  // for exit()

pid_t pid = fork();
if (pid < 0) {
    perror("fork failed");
    exit(1);
}
if (pid == 0) {  // Child process
    char *args[] = { (char*)"ls", (char*)"-l", NULL };        // argv for ls
    char *envp[] = { NULL };  // inherit no special environment (or use extern char** environ)
    execve("/bin/ls", args, envp);
    // If execve returns, it failed
    perror("execve failed");
    _exit(1);  // exit child with failure
} else {
    // Parent process: optionally wait for child or do other work
    printf("Parent forked child %d to execute ls\n", pid);
    waitpid(pid, NULL, 0);
}
```

In this snippet, the child replaces itself with the `ls -l` program. The parent waits for the child to finish (using `waitpid` which we’ll discuss next).

* **Webserv context:** In a web server, if you need to execute a CGI script (say a PHP script or a Python script), you might fork and then in the child call `execve()` to run the interpreter or the script. Before calling `execve`, you’d set up the environment variables (like CGI-specific variables, request metadata) and possibly redirect stdin/stdout (using `dup2()` and pipes) so that the CGI can read the request body and write the response which the parent will capture.
* **Important:** Because `execve` never returns on success, any code after it in the child won’t run (unless execve fails). That’s why we often put a `perror` and `_exit()` immediately after the execve call for the error case.

## waitpid()

When a process (like a parent) spawns child processes (via `fork()`), it will want to clean up after them when they finish. `waitpid()` is used to wait for a specific child process to terminate, and collect its exit status. This prevents “zombie” processes (terminated children that still linger because their parent hasn’t acknowledged their death).

* **Purpose:** Wait for a child process to finish/exit, and retrieve information about how it ended (exit status, or if it was killed by a signal, etc.).
* **Analogy:** Imagine a parent (process) waiting for their child to come home from school. The parent might check the child’s report card (exit status) when they arrive. Similarly, `waitpid()` lets the parent process pause until the child is done, and then check the “report” of how it exited.
* **Usage:** `pid_t wpid = waitpid(pid, &status, options);`

  * `pid` can be a specific child’s PID, or -1 to wait for any child (equivalent to the simpler `wait()` call which waits for any one child).
  * `status` is an int variable (often given by pointer) where `waitpid` will store status codes. You use macros to interpret this (more below).
  * `options` can be `0` for a normal wait (block until the child exits), or flags like `WNOHANG` to return immediately if no child has exited yet (non-blocking check), or `WUNTRACED` / `WCONTINUED` to also catch stops/continues.
* **Return value:** Returns the PID of the child that ended (which should match the `pid` you requested, unless you used -1 or waited for any). If `WNOHANG` was used and no child exited yet, it returns 0 immediately. Returns -1 on error (e.g., if no such child, or if you already waited on that child).
* **Interpreting `status`:** Use macros defined in `<sys/wait.h>`:

  * `WIFEXITED(status)` – true if the child exited normally (called exit or returned from main).
  * `WEXITSTATUS(status)` – gives the exit code of the child (what child passed to `exit()` or returned from `main`).
  * `WIFSIGNALED(status)` – true if the child was terminated by a signal (did not catch it).
  * `WTERMSIG(status)` – which signal terminated the child (e.g., SIGKILL vs SIGSEGV).
  * There are others (e.g., `WIFSTOPPED`, `WIFCONTINUED`) for job control, but those are less common in simple webserv usage.
* **Zombie processes:** When a child exits, it becomes a zombie until the parent calls wait (or waitpid) to reap it. The zombie doesn’t consume much other than an entry in the process table, but if you forget to wait on many children, you could run out of process table entries. So always ensure that for every fork in a long-running program, the parent either waits for the child at some point or the child is detached (using double fork or by the child spawning a new process group and exiting, but that’s advanced).

**Example (waiting for a specific child):**

```c
#include <sys/wait.h>  // for waitpid
...
int status;
pid_t result = waitpid(pid, &status, 0);
if (result == -1) {
    perror("waitpid failed");
} else {
    if (WIFEXITED(status)) {
        int exit_code = WEXITSTATUS(status);
        printf("Child %d exited with code %d\n", pid, exit_code);
    } else if (WIFSIGNALED(status)) {
        int sig = WTERMSIG(status);
        printf("Child %d was killed by signal %d\n", pid, sig);
    }
}
```

In this snippet, `pid` was the specific child we forked and possibly exec’ed earlier.

* **Options:** If you use `waitpid(-1, &status, 0)`, it will wait for any child to terminate (equivalent to just `wait(&status)`). `waitpid(-1, &status, WNOHANG)` would check any child status without blocking.
* **Webserv usage:** If your webserver forks children for CGI, you might not want to block immediately waiting for them (you might want to handle other connections). In an event-driven server, you could either periodically call `waitpid(-1, &status, WNOHANG)` to reap any finished children without blocking the server loop, or use signals (like `SIGCHLD` handler) to know when a child finished, then call waitpid inside the handler or set a flag to wait later. The allowed functions list includes `waitpid` but not `wait`, so `waitpid` is likely the intended way to clean up children.

## pipe()

`pipe()` creates a unidirectional data channel that can be used for inter-process communication (IPC). It gives you two file descriptors: one for reading from the pipe, and one for writing to the pipe. Data written to the write end can be read from the read end. Pipes are used commonly in combination with `fork()` to let the parent and child process talk to each other (e.g., the parent sends input to the child or reads output from the child).

* **Purpose:** Establish a simple communication channel (FIFO queue) between processes (or within a single process, though typically between related processes after a fork).
* **Analogy:** A pipe is literally like a **plumbing pipe** between two programs – one can put water (data) in one end and the other can get water out from the other end. It’s one-way: water flows from the write end to the read end.
* **Usage:** `int fds[2]; if(pipe(fds) == 0) { /* success */ }`

  * After calling `pipe(fds)`, `fds[0]` is the read-end file descriptor, and `fds[1]` is the write-end file descriptor.
  * You can then `write(fds[1], ...)` and `read(fds[0], ...)` to send data through the pipe.
* **Behavior:** If the pipe’s write end is closed and you attempt to read, `read()` returns 0 (EOF). If the read end is closed and you attempt to write, the process gets a `SIGPIPE` signal (which by default can terminate the process) and `write()` fails with -1 (errno=EPIPE). This is why in IPC it’s important to close the ends you don’t use (especially after forking, to avoid deadlocks or unwanted signals).
* **Return value:** `pipe()` returns 0 on success, and -1 on error (e.g., if the system is low on resources to create a pipe). On success, the file descriptors are set in the array.

**Example (basic pipe usage in one process):**

```c
int fds[2];
if(pipe(fds) < 0) {
    perror("pipe failed");
    exit(1);
}
write(fds[1], "Hello", 5);              // write to pipe
char buf[10];
int n = read(fds[0], buf, sizeof(buf)); // read from pipe
buf[n] = '\0';
printf("Read from pipe: %s\n", buf);    // should print "Hello"
```

In this simple example, the same process writes and then reads. Typically, though, pipes are used like:

1. Create pipe.
2. `fork()` to get parent and child.
3. Close the unused end of the pipe in each process (e.g., parent will close the write end if only reading, child will close the read end if only writing).
4. Use the pipe for communication, then close when done.

**Example (pipe with fork for communication):** Suppose we want to fork a child to execute `ls -l` and capture its output in the parent (similar to how a shell works). We can use a pipe:

```c
int pipefd[2];
pipe(pipefd);
pid_t pid = fork();
if(pid == 0) {
    // Child: will run ls -l, sending output to pipe
    close(pipefd[0]);               // Close unused read end
    dup2(pipefd[1], STDOUT_FILENO); // Redirect stdout to pipe write end
    // Now when child writes to stdout, it goes into the pipe
    char *args[] = { "ls", "-l", NULL };
    char *envp[] = { NULL };
    execve("/bin/ls", args, envp);
    perror("execve failed");
    _exit(1);
} else {
    // Parent: will read from pipe
    close(pipefd[1]);               // Close unused write end
    char buffer[256];
    ssize_t count;
    while ((count = read(pipefd[0], buffer, sizeof(buffer))) > 0) {
        write(STDOUT_FILENO, buffer, count); // output child's data to our stdout
    }
    close(pipefd[0]);
    waitpid(pid, NULL, 0); // reap child
}
```

This combined example demonstrates `pipe()`, `fork()`, `dup2()`, `execve()`, and `waitpid()` working together:

* The child inherits the pipe fds. We close the unused end in each process.

* In child: we use `dup2` to make `stdout` go to the pipe’s write end, then exec `ls`.

* The parent reads from the pipe, which gives it the output of `ls`, and prints it out (or could process it otherwise).

* **Webserv context:** In a CGI scenario, you might create a pipe for the CGI output (child writes response to pipe, parent reads it and sends to client), and possibly another pipe for input (parent writes request body into pipe, child reads from its stdin). The above pattern is exactly how you could capture an external program’s output.

* **Remember:** Always close unnecessary pipe fds. For example, if the parent forgets to close `pipefd[1]` (write end), the read in the parent won’t get EOF even after the child exits, because from the OS perspective the pipe is still open in the parent. That would lead to the parent’s read loop blocking forever. So closing unused ends is crucial.

## dup()

`dup()` duplicates an existing file descriptor, returning a new descriptor that refers to the same open file/socket/pipe. The new descriptor will be the **lowest-numbered unused** descriptor. It’s like making a copy of a reference to an open file. This can be useful if you want two independent handles to the same file (they share the file position and flags, but have separate descriptor numbers).

* **Purpose:** Create a copy of a file descriptor. Both the old and new descriptors refer to the same underlying open file or socket.
* **Analogy:** If a file descriptor is like a bookmark in a book, `dup()` is like **making a photocopy of that bookmark**. Now you have two bookmarks pointing to the same page in the same book. Moving one bookmark (changing file offset via read/write) will affect what the other sees since it’s the same book and page.
* **Usage:** `int newfd = dup(oldfd);`

  * No other arguments. It just finds the next available descriptor number (the smallest number >= 0 that is free) and makes it refer to the same file as `oldfd`.
* **Return value:** The new file descriptor on success, or -1 on error (e.g., if `oldfd` is not valid or process already hit limit of open fds).
* **Common use cases:**

  * To save `STDOUT_FILENO` or other standard fds before redirecting them. For example, in a shell or CGI you might do `int saved_stdout = dup(STDOUT_FILENO);` so you can restore stdout later.
  * Sometimes to duplicate a socket or file if you need two distinct fd numbers for the same thing (rare in simple cases, more often `dup2` is used for specific redirections).
  * If you just need to get a specific fd number, use `dup2`. But `dup` is handy when you just need an unused fd.
* **Interaction with close:** The old and new descriptors are independent in the sense that you can close one and the other remains open. But they share offset/flags. For instance, if you `read()` from oldfd, the file pointer moves forward; a subsequent `read()` from newfd will continue from that new position, because it’s the same underlying file.

**Example:**

```c
int fd = open("log.txt", O_RDWR);
int fd_copy = dup(fd);
write(fd, "Hello", 5);
write(fd_copy, " World", 6);
close(fd);
close(fd_copy);
```

In this example, we open a file and duplicate the descriptor. Writing "Hello" using `fd` then " World" using `fd_copy` will result in "Hello World" in the file (both writes append sequentially because they share the file position). We then close both descriptors (closing the same file twice – the second close actually closes it, the first just decremented the reference count).

* **Mnemonic:** `dup` has one parameter, duplicates to the next available descriptor. Think “duplicate this fd to a new one.”
* **Note:** `dup` is essentially equivalent to `fcntl(oldfd, F_DUPFD, 0)` (with 0 meaning minimum new fd is 0, so truly lowest available).

## dup2()

`dup2()` is like `dup` but gives you control over the new descriptor number. It duplicates one fd **into a specific descriptor number** that you choose. If that target descriptor is already open, `dup2` will close it first. This is extremely useful for I/O redirection, such as making file descriptor 1 (stdout) point to a file or pipe.

* **Purpose:** Duplicate a file descriptor to a specified descriptor number.
* **Analogy:** If `dup()` was handing you the next free bookmark, `dup2(oldfd, newfd)` is like **taking an existing bookmark (newfd)** and moving it to point to the same page as `oldfd`. If there was a bookmark already at newfd, it’s removed (closed) and replaced with the oldfd’s position.
* **Usage:** `int dup2(int oldfd, int newfd);`

  * If `newfd` is open, it will be closed.
  * Then `newfd` becomes a duplicate of `oldfd`. After that, both `oldfd` and `newfd` refer to the same file.
  * If `newfd` equals `oldfd`, `dup2` does nothing and just returns `newfd` (still have one descriptor referring to the file).
* **Return value:** `newfd` on success, or -1 on error (e.g., if `oldfd` is invalid or cannot close `newfd`).
* **Common use case:** Redirecting standard input/output. For example, to make the current process’s stdout go to a file, you could do `fd = open("out.txt", ...); dup2(fd, STDOUT_FILENO); close(fd);`. Now file descriptor 1 (stdout) is the same as `fd` was, so `printf`/`write(1, ...)` will actually write to "out.txt".
* **In CGI/servers:** If you fork a child to handle CGI, you might want the child’s STDIN to come from some pipe (for CGI input) and STDOUT to go to another pipe (for CGI output back to server). `dup2` is how you accomplish that redirection in the child process.

**Example (using dup2 for redirection):**

```c
int fd = open("output.log", O_CREAT | O_WRONLY | O_TRUNC, 0644);
dup2(fd, STDOUT_FILENO);  // Now stdout is redirected to output.log
close(fd);                // fd is no longer needed separately
printf("This will go to the file, not to console\n");
```

After this code, anything written to `STDOUT_FILENO` (descriptor 1) will actually write into "output.log". We close the original `fd` after dup2 because descriptor 1 is now the duplicate, and we don’t need the old one open twice.

* **Mnemonic:** The "2" in `dup2` reminds you that it takes **two descriptors**: one to copy from, one to copy to.
* **Error handling:** If `oldfd` is not a valid open descriptor, `dup2` fails (it won’t create a newfd out of thin air without a real source). Also, watch out: if `newfd` is a valid descriptor and happens to equal `oldfd`, no action is taken (so you might skip closing in that case; but usually we don’t dup2 a descriptor to itself explicitly).
* **Webserv usage:** In the earlier pipe example, we used `dup2(pipefd[1], STDOUT_FILENO)` in the child process. This means the child’s standard output now goes into the pipe’s write end. Similarly, if you had a pipe for input to the child, you might do `dup2(input_pipe_fd, STDIN_FILENO)` to make the child’s standard input come from a pipe. Using `dup2` in this way is key to connecting the CGI program’s I/O with the webserver.

---

**Cross-references and summary:**

* `fork()` is how you split into two processes. Immediately after, you often use `execve()` in the child to run a new program.
* Use `waitpid()` in the parent to clean up the child and get its result. Alternatively, you might handle the `SIGCHLD` signal (see **signal()** in Error Handling) for asynchronously cleaning children.
* `pipe()`, `dup()`, and `dup2()` help in setting up inter-process communication and I/O redirection:

  * Create pipes **before** fork so that parent and child share them.
  * In the child, use `dup2` to map pipe fds to stdin/stdout as needed, then `execve()` the new program.
  * In the parent, close the ends of pipes not needed and use the other ends to write/read.
* File descriptors are a common thread: after `fork`, child inherits all open fds. So sometimes, the parent might want to set the close-on-exec flag (`fcntl(fd, F_SETFD, FD_CLOEXEC)`) on certain fds before forking, so that `execve` automatically closes them in the child. Or the child can explicitly close some fds before exec if they shouldn’t be open in the new program.
* Related functions not in this list but useful: `execvp`, `execlp`, etc., which are wrappers around `execve` that search PATH or take variable arguments. Since Webserv’s allowed list is specifically `execve`, you’ll likely use `execve` directly or possibly implement a simple search for the executable in PATH manually if needed.
* Also, `waitpid` with `WNOHANG` is useful in a server to periodically check for finished children without blocking the server loop. If using `select/poll`, you might integrate that check or use `signal(SIGCHLD, ...)`.

By understanding these process control functions, you can extend your web server to handle external processes (CGI) and manage multiple tasks concurrently. Just remember the sequence: **fork, (in child: dup2 as needed, then execve), in parent: waitpid (or similar) and use the pipes** to communicate.

---