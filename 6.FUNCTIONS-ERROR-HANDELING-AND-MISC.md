# Error Handling and Misc

This section includes various utility functions and concepts: global `errno` for error codes, `strerror` for error messages, signals (`signal`, `kill`), and other system calls like `fcntl` for file descriptor flags, and `access`/`stat` for checking file existence and metadata. These are not directly about networking, but crucial for building a robust server (for example, checking file permissions, handling interrupts, setting non-blocking mode, etc.).

## errno

`errno` is not a function, but a macro that expands to an lvalue (essentially a location where the error code of the last failed system call or library function is stored). Whenever a syscall or library function (that’s documented to set errno) fails, it usually sets `errno` to a code that indicates what went wrong (e.g., `EACCES` for permission denied, `EMFILE` for too many open files, etc.).

* **What it is:** A global (thread-local in modern implementations) integer that holds error codes.
* **Usage:**

  * Include `<errno.h>`.
  * After a function returns an error (like returns -1 or NULL to indicate failure), you can check `errno` to determine the reason.
  * You typically do this when you want to handle or display the error.
* **Example:**

  ```c
  FILE *f = fopen("foo.txt", "r");
  if (!f) {
      if (errno == ENOENT) {
          printf("File not found\n");
      } else {
          printf("Failed to open file, errno = %d\n", errno);
      }
  }
  ```

  In this, if foo.txt doesn’t exist, fopen returns NULL and sets errno to ENOENT (No such file or directory).
* **Important:** Only check `errno` after a function indicates an error (and one that is documented to set errno). If the function succeeded, `errno` might still hold an old value from a previous error, so it’s not meaningful (it’s not automatically cleared on success).
* **Common errno values in Webserv context:**

  * `EACCES`: Permission denied (e.g., trying to open a file you don’t have rights to, or bind to a port <1024 without privilege, etc.).
  * `EADDRINUSE`: Address in use (bind on a port that’s busy, if you didn’t set SO\_REUSEADDR).
  * `EPIPE`: Broken pipe (writing to a closed socket without ignoring SIGPIPE).
  * `ECONNRESET`: Connection reset (peer unexpectedly reset the connection).
  * `ETIMEDOUT`: Operation timed out (e.g., connect timeout).
  * `ECONNREFUSED`: Connection refused (no one listening on that port).
  * `EMFILE`: Process reached its open file descriptor limit.
  * `ENFILE`: System-wide file table is full.
  * `EINTR`: Call was interrupted by a signal (you might retry the call).
  * `EAGAIN` or `EWOULDBLOCK`: Non-blocking operation had no data / would block (for non-blocking sockets, read or write when not ready).
* **Thread safety:** In a multithreaded program, `errno` is typically per-thread (as each thread has its own error state).
* **Webserv usage:** You’ll often use `errno` in conjunction with `strerror()` or `perror()` to log or display errors when system calls fail.

  * For example, after a failed `open()` you might log `strerror(errno)` to see why.
  * Or decide logic: If `open` returns -1 and errno == ENOENT, you send a 404 Not Found; if errno == EACCES, send a 403 Forbidden.
* **Mnemonic:** "errno" stands for "error number". It’s like an outparam for error info.

## strerror()

`strerror()` converts an error number (usually from `errno`) into a human-readable string (English description of the error). This is useful for logging or displaying errors.

* **Purpose:** Get a textual description of an error code.
* **Usage:**

  ```c
  #include <string.h>
  char *msg = strerror(int errnum);
  ```

  * `errnum` is typically an `errno` value like ENOENT, EACCES, etc.
  * Returns a pointer to a static string describing the error. (Don’t modify it. If you need to preserve it for later, copy it, because subsequent calls may reuse the same buffer in some implementations).
* **Example:**

  ```c
  if(write(fd, data, len) == -1) {
      fprintf(stderr, "Write error: %s\n", strerror(errno));
  }
  ```

  If errno was EPIPE, this might print "Write error: Broken pipe".
* **Common output:** strerror(ENOENT) -> "No such file or directory", strerror(EACCES) -> "Permission denied", etc.
* **Note:** The messages might vary slightly by system, but generally standard.
* **Alternate:** `perror(const char *msg)` from `<stdio.h>` is a convenience that does `fprintf(stderr, "%s: %s\n", msg, strerror(errno));`. So:

  ```c
  if(connect(...) == -1) {
      perror("connect failed");
  }
  ```

  might print "connect failed: Connection refused".
* **Webserv usage:** Could use `strerror(errno)` to send internal error messages or log them. For instance, if a file open fails, and you want to log why.

  * Or use it to build an HTTP response body explaining an error (for debugging or as part of an error page).
* **Be mindful:** strerror itself is not guaranteed to be thread-safe in older standards (it might return a pointer to static data). There is `strerror_r` for thread-safe usage. But in a single-threaded server (or cooperative threads), regular strerror is fine.
* **Internationalization:** The messages might be localized depending on locale, but often they’re in English unless locale is changed.

## kill()

Despite its name, `kill()` is not only for killing processes; it’s for sending signals to a process or a group of processes. It can be used to send any signal, though sending SIGKILL certainly kills the target (if you have permission).

* **Purpose:** Send a signal to a process (or processes).
* **Usage:**

  ```c
  #include <signal.h>
  int kill(pid_t pid, int sig);
  ```

  * `pid` can be:

    * > 0: the process ID of the single process you want to signal.
    * 0: all processes in the calling process’s process group (usually all your own processes in the same group, often the shell and its children share a group).
    * -1: all processes you have permission to signal (dangerous, rarely used; often used by root to broadcast a signal).
    * <-1: the absolute value of pid is treated as a process group ID, and the signal is sent to all in that group.
  * `sig`: the signal number to send. e.g., `SIGINT`, `SIGTERM`, `SIGKILL`, `SIGUSR1`, etc.
* **Return value:** 0 on success (at least one target was signaled), -1 on error (errno e.g., ESRCH if no such process, EPERM if not allowed).
* **Common signals:**

  * `SIGINT` (2): Interrupt (like Ctrl+C).
  * `SIGTERM` (15): Termination request (graceful shutdown).
  * `SIGKILL` (9): Kill (forceful, cannot be caught or ignored).
  * `SIGUSR1` and `SIGUSR2`: User-defined signals for custom usage.
  * `SIGQUIT` (3): Quit (like Ctrl+\ which often produces a core dump).
  * `SIGCHLD`: Sent to parent when child terminates (we use `signal()` or better `sigaction` to catch this, but one can also send it via kill for testing).
  * `SIGPIPE`: Broken pipe (sent to a process if it writes to a pipe with no reader; normally the kernel sends this, but you can also send it manually with kill if you want).
  * There are many more (HUP, ALRM, etc.).
* **Using kill in Webserv:**

  * If your server spawns child processes (like CGI processes), you might use `kill(child_pid, SIGTERM)` or `SIGKILL` to terminate a runaway child or on shutdown to clean up.
  * You might use `kill(getpid(), SIGINT)` as a way to programmatically interrupt yourself (though you could just call raise(SIGINT) which is similar).
  * Generally, within a single-process server, you won’t use `kill()` much except to manage children or to self-signal.
  * Also, `kill` is used to implement commands like the shell’s kill, or in code if you want to stop some process.
* **Example:**

  ```c
  // Suppose child_pid is a process you spawned
  kill(child_pid, SIGTERM);  // ask it to terminate politely
  ```

  If the child has no handler for SIGTERM, it will terminate (exit) by default.
* **Important:** `kill` doesn’t necessarily kill unless you send a terminating signal. For instance, `kill(pid, SIGUSR1)` just sends a user-defined signal that the target might catch or ignore.
* **Permissions:** You can only send signals to processes you have the rights to (same user, or superuser can send to anyone). If you try to kill a process of another user, you get EPERM.
* **Dangerous signals:** `SIGKILL` and `SIGSTOP` cannot be caught or ignored by the target process. They will always terminate (or stop) the process immediately (SIGSTOP stops it). Use SIGKILL as last resort because it doesn't allow the program to clean up.
* **Analogy:** `kill` is like sending a specific type of interrupt or message to another program. Think of signals as different alarm bells; kill() rings that bell in the target process.

## signal()

The `signal()` function sets up a simple handler for a signal. It allows you to catch or ignore signals in your program. This is important so that your server can handle events like Ctrl+C (SIGINT) gracefully, or ignore SIGPIPE to prevent crashes when a client disconnects.

* **Purpose:** Specify how your process should handle a given signal (either catch it with a handler function, ignore it, or use default behavior).

* **Usage:**

  ```c
  #include <signal.h>
  void (*signal(int signum, void (*handler)(int)))(int);
  ```

  * `signum`: the signal number to handle (e.g., SIGINT, SIGPIPE, SIGCHLD).
  * `handler`: pointer to a function that takes an int (the signal number) and returns void. This function will be called when the signal occurs. Alternatively, you can pass `SIG_IGN` to ignore the signal, or `SIG_DFL` to revert to default handling.
  * Returns the previous handler (which you can ignore or save).

* **Simplified:** Usually you do:

  ```c
  void handle_int(int sig) {
      printf("Caught SIGINT, shutting down...\n");
      // e.g., set a flag to break out of main loop
  }
  ...
  signal(SIGINT, handle_int);
  ```

  Now when you press Ctrl+C, instead of the program immediately terminating (default for SIGINT), it will call `handle_int()`.

* **Things to be careful about:** In a signal handler, only certain operations are safe (like setting flags, calling async-signal-safe functions). For simplicity, many just set a global flag or write to an existing file descriptor (pipe) to notify the main loop.

* **Common usage in Webserv:**

  * **Ignoring SIGPIPE:** as mentioned, to prevent writes to closed sockets from killing the program. E.g.:

    ```c
    signal(SIGPIPE, SIG_IGN);
    ```

    This tells the OS to ignore SIGPIPE signals. Then if you write to a closed socket, `write`/`send` returns -1 with EPIPE but your program continues execution.
  * **Handling SIGINT/SIGTERM:** for graceful shutdown. You can catch SIGINT (Ctrl+C) so that instead of abruptly stopping, you maybe close listening sockets, finish up logging, etc., then exit. In a simple server, you might set a global `stop` flag in the handler and then check it in the main loop to break out.
  * **Handling SIGCHLD:** if you fork child processes (CGI), when they exit a SIGCHLD is sent to parent. By default, SIGCHLD is ignored or just causes wait to not block? Actually default is ignore on some systems, or just be a mere notification. You can use `signal(SIGCHLD, handler)` to catch it and then `waitpid` inside to reap children. Alternatively, you can `signal(SIGCHLD, SIG_IGN)` which on some systems auto-reaps child processes (though POSIX marks that as undefined behavior, but many Unix do that as an extension).

    * Better is to call waitpid with WNOHANG in main loop or use `sigaction` with SA\_RESTART and handle it.
  * For 42 projects, often simply ignoring SIGCHLD or doing a waitpid in a loop is fine for reaping.

* **Return of signal():** It returns the old handler, which might be useful if you want to restore it later. But often you ignore that.

* **Difference with sigaction():** `signal` is simpler but less robust/portable in some ways. `sigaction` allows more control (like preventing certain system calls from being interrupted, using SA\_RESTART, etc.) and is the modern POSIX way. But `signal` is easier to use for basic things and likely allowed (which it is in the list).

* **Signal handler restrictions:** Don’t do heavy work or non-reentrant stuff in a handler. E.g., don’t call `printf` (which is not async-signal-safe) as it may deadlock. Use write to a pipe or set a volatile sig\_atomic\_t variable.

* **Example (ignoring SIGPIPE):**

  ```c
  signal(SIGPIPE, SIG_IGN);
  ```

  That’s it. Now your writes won’t terminate the program on a broken pipe.

* **Analogy:** `signal()` is like registering your phone number on a “do not disturb” or custom response list for certain callers. E.g., for the "SIGINT call", you can say "when SIGINT calls me, instead of doing the default (hanging up), run this custom function."

## fcntl()

`fcntl()` is a versatile system call for various operations on file descriptors. Its name comes from "file control". You can use it to duplicate file descriptors (F\_DUPFD), get/set file descriptor flags (like O\_NONBLOCK, FD\_CLOEXEC), file locks (F\_SETLK), etc. For Webserv, the most relevant use of `fcntl` is setting a socket to non-blocking mode (so that `accept`, `recv`, etc. don’t block the entire program) and possibly setting close-on-exec flags.

* **Purpose:** Perform operations on a file descriptor that are not covered by other functions.
* **Usage:**

  ```c
  #include <fcntl.h>
  int fcntl(int fd, int cmd, ... /* arg depending on cmd */ );
  ```

  * `fd`: the file descriptor.
  * `cmd`: the command to perform.
  * Additional argument if required by that command.
* **Common commands:**

  * `F_GETFL`: Get file status flags (file access mode and file status flags). This returns the flags set on the descriptor, like O\_RDONLY, O\_NONBLOCK, O\_APPEND, etc.
  * `F_SETFL`: Set file status flags (the ones that are changeable like O\_NONBLOCK, O\_APPEND, etc. You cannot change O\_RDONLY <-> O\_WRONLY with this, that’s access mode).

    * For example, to make a socket non-blocking:

      ```c
      int flags = fcntl(sockfd, F_GETFL, 0);
      if (flags == -1) { /* handle error */ }
      fcntl(sockfd, F_SETFL, flags | O_NONBLOCK);
      ```

      After this, `sockfd` is non-blocking. Now calls like accept, recv, send will return -1 with errno EWOULDBLOCK/EAGAIN instead of blocking, when they would otherwise block.
  * `F_GETFD`: Get flag FD\_CLOEXEC (close-on-exec flag).
  * `F_SETFD`: Set flag FD\_CLOEXEC.

    * `FD_CLOEXEC` is a flag on a fd that says "automatically close this fd when execve is called". Useful to prevent child processes (CGI) from inheriting server sockets, etc.
    * Example: `fcntl(sockfd, F_SETFD, FD_CLOEXEC);` would ensure that if you exec a CGI, the listening socket is not open in the child (which could accidentally allow the child to accept connections or just keep it open preventing server restart).
    * Often you can combine creating the fd with O\_CLOEXEC (like epoll\_create1 or accept4 support it), but if not, fcntl F\_SETFD is used.
  * `F_DUPFD`: Duplicate fd to a given minimal new fd number (like dup but you can specify the lower bound of new fd).

    * There's also `F_DUPFD_CLOEXEC` (dup and set close-on-exec in one go, on newer systems).
  * There are `F_SETLK`, `F_SETLKW` for file locking (advisory locks), not needed for Webserv typically.
* **Return value:** Depends on cmd. For F\_GETFL and F\_GETFD, returns the flags. For F\_SETFL/F\_SETFD, returns 0 on success. For F\_DUPFD, returns the new fd.
* **Webserv usage:**

  * Setting non-blocking mode on server and client sockets so that the main loop can use select/poll/epoll without stalling on one socket. In a single-threaded server, non-blocking is typically necessary with poll/epoll approach. (Alternatively, you could use blocking with select but then careful to only read when data is ready. Non-blocking is cleaner with epoll, as epoll usually requires non-blocking to avoid edge-triggered issues.)
  * Setting FD\_CLOEXEC on listening sockets, log files, etc., so that when you fork/exec a CGI, those fds don’t leak into the child. If a CGI inherits the listen socket, and if it doesn’t close it, it could keep it open. Then when you stop the server, the socket might still be held open by the CGI (meaning the port is still bound).

    * Many 42 students forget this and find that after CGI forks, they can’t restart server because port is still in use by CGI. Setting FD\_CLOEXEC or manually closing in child after fork prevents that.
  * Duplicating fds if needed: In CGI, you might dup2 pipe fds to STDIN/STDOUT. `dup2` is simpler for that specific case. `fcntl(F_DUPFD)` could do something similar but not as directly.
* **Example (set non-blocking):**

```c
int flags = fcntl(client_fd, F_GETFL, 0);
if (flags != -1) {
    fcntl(client_fd, F_SETFL, flags | O_NONBLOCK);
}
```

* **Example (set close-on-exec):**

```c
fcntl(listen_fd, F_SETFD, FD_CLOEXEC);
```

* **Analogies:**

  * Non-blocking: like setting a phone to not wait indefinitely for dial tone—if it’s not ready, you get immediate feedback.
  * Close-on-exec: like telling your assistant “if I switch tasks (exec another program), make sure to close this confidential file.”
* **fcntl vs ioctl:** Both are ways to control aspects of fds or devices. `fcntl` is more for generic fd flags and locks; `ioctl` (input/output control) deals with device-specific commands usually (like terminal settings or network interfaces). We mainly stick to fcntl for our needs.

## access()

`access()` checks the accessibility of a file (or existence). It’s basically a way to ask "can I read/write/execute this file?" given the real user ID of the process (not effective ID if you have setuid stuff, but that’s not likely relevant here). It’s often used to decide if a file should be accessible before trying to open/execute it.

* **Purpose:** Test a file’s existence or permissions without actually opening it.
* **Usage:**

  ```c
  #include <unistd.h>
  int access(const char *pathname, int mode);
  ```

  * `pathname`: the path to the file.
  * `mode`: one or more of:

    * `F_OK` (check existence),
    * `R_OK` (check read permission),
    * `W_OK` (check write permission),
    * `X_OK` (check execute permission).
      These can be ORed together (except F\_OK stands alone).
  * It checks using the real UID/GID of the process.
* **Return value:** 0 if the check passes (file exists and/or has the requested permissions), -1 if not (errno will be `ENOENT` if file doesn’t exist, or `EACCES` if exists but not permitted, etc.).
* **Example:**

  ```c
  if(access("index.html", F_OK) != 0) {
      // file doesn't exist
  } else if(access("index.html", R_OK) != 0) {
      // exists but not readable
  } else {
      // exists and readable
  }
  ```
* **Webserv usage:** Possibly used when handling requests:

  * To check if a requested file exists (instead of just trying open and seeing if that fails).
  * To differentiate between "not found" and "forbidden":

    * If `access(path, F_OK) == -1` and errno == ENOENT, you know it’s 404 Not Found.
    * If `access(path, F_OK) == 0` (so it exists) but `access(path, R_OK) == -1` and errno == EACCES, then it’s 403 Forbidden (file exists but not readable by server).
  * That being said, you could also just attempt `open` for reading and then decide based on errno (ENOENT vs EACCES), so using access is optional. Some prefer access to pre-check and then open, but note a race condition: the file’s permissions could change between the access and open call (TOCTTOU - Time Of Check To Time Of Use). However, for a server returning an error page, a small race is usually acceptable (if security is not at stake).
  * `access(path, X_OK)` could be used before attempting to exec a CGI script, to ensure it’s executable.
  * `access` is also a quick way to just check existence (F\_OK) if you want to know if a path refers to something, but using stat() is another way if you also need info about what it is.
* **Caution:** If the server is running as root (unlikely in 42 context), access can give different results than what actual open might do if effective IDs differ. But likely your server runs as normal user.
* **Analogy:** Asking a security guard "am I allowed to enter this room?" without actually opening the door. The guard checks the rules (permissions) and tells you yes or no.
* **Performance:** It’s one extra syscall; not a big deal unless done excessively. Typically fine if just one per request when needed.
* **Example for CGI:**

  ```c
  if(access("script.cgi", X_OK) == -1) {
      // return 403 if EACCES, or 404 if ENOENT
  } else {
      // proceed to execve
  }
  ```
* **Output differences:** When it returns -1, use errno to see why:

  * ENOENT or ENOTDIR: path doesn’t exist (or part of it doesn’t).
  * EACCES: you don’t have the permission requested.
  * EROFS if asking for W\_OK on a read-only filesystem, etc.
  * ENAMETOOLONG, etc., if path issues.

## stat()

`stat()` (and its siblings lstat, fstat) are used to get information about a file: size, permissions, modification times, and whether it’s a file, directory, link, etc. This is useful in a web server to:

* Check if a path is a directory or a file (for deciding directory listing vs file serve).

* Get file size (for Content-Length header).

* Possibly check last-modified time (for future use of caching headers like If-Modified-Since, though maybe not required).

* Check file permissions or link status.

* **Purpose:** Obtain metadata about a file.

* **Usage:**

  ```c
  #include <sys/stat.h>
  #include <unistd.h>
  int stat(const char *pathname, struct stat *buf);
  ```

  * `pathname`: path to the file (string).
  * `buf`: pointer to a `struct stat` that will be filled with data.
  * Returns 0 on success, -1 on error (errno e.g., ENOENT if file not found, EACCES if no permission to even stat).

* **struct stat:** Defined in `<sys/stat.h>`; fields include:

  * `st_mode`: this has file type and permissions (bitmask). You use macros to interpret:

    * File type macros: `S_ISREG(st_mode)` true if regular file, `S_ISDIR(st_mode)` for directory, `S_ISLNK` for symlink, etc.
    * Permission bits: you can mask `st_mode & 0777` to get file permission bits (owner/group/other).
  * `st_size`: size of file in bytes (for regular files).
  * `st_uid`, `st_gid`: owner and group IDs.
  * `st_mtime`: last modification time (as `time_t`).
  * `st_nlink`: number of hard links.
  * And more (access time, inode number, etc).

* **lstat():** Similar to stat but if the path is a symlink, lstat returns info about the link itself, whereas stat would follow the link to target. Could be relevant if you want to detect symlinks (maybe to treat them differently).

* **fstat():** Same but takes an open file descriptor instead of path (useful if you already have the file open and want info).

* **Webserv usage:**

  * After obtaining a path for a request, use `stat(path, &sb)`.

    * If stat fails:

      * ENOENT or ENOTDIR -> send 404 Not Found.
      * EACCES -> maybe 403 Forbidden (though stat failing due to EACCES means even directory traversal denied or file existence cannot be confirmed; often you'll find out at open or access anyway).
    * If succeeds:

      * If `S_ISDIR(sb.st_mode)` is true: the path is a directory.

        * If your server allows directory listing (autoindex) and no index file, you might generate a listing (using opendir/readdir).
        * Or if you intend to redirect (like add a "/" to URL or look for an index.html file inside, depending on design).
      * If `S_ISREG(sb.st_mode)` is true: it's a regular file, you can open and serve it (if allowed).
      * Could also handle other types: maybe ignore device files, FIFOs, etc (likely not present or out of scope).
      * Use `sb.st_size` to know content length for response header.
      * Maybe use `sb.st_mode & 0444` to see if others have read permission (if running as a certain user) though if we got here, access probably was fine. Actually, stat doesn’t guarantee you can read the file (just says it exists). You might still do an access() or attempt open to confirm readability.
      * Use `sb.st_mtime` if implementing Last-Modified header in response.
  * For CGI scripts, one could use stat to verify it’s a regular file (and maybe even check the execute permission via mode & S\_IXUSR, etc., but access(X\_OK) is easier).

* **Example:**

  ```c
  struct stat sb;
  if(stat("upload/file.txt", &sb) == 0) {
      printf("Size: %lld bytes\n", (long long) sb.st_size);
      if(S_ISDIR(sb.st_mode)) {
          printf("It's a directory.\n");
      }
      if(S_ISREG(sb.st_mode)) {
          printf("It's a regular file.\n");
      }
      printf("Permissions: %o (octal)\n", sb.st_mode & 0777);
  } else {
      perror("stat failed");
  }
  ```

* **Note:** The cast to long long for size because st\_size is off\_t which on some systems is 64-bit (and `%lld` is appropriate in printf).

* **Permissions usage:** If needed, `sb.st_mode & S_IRUSR` checks owner read, `S_IRGRP` group read, `S_IROTH` others read. For a server, if running as your user, "owner" refers to that user if they own the file, otherwise it might fall to group/other.

* **Time usage:** `sb.st_mtime` is a `time_t` (seconds since epoch). You might format it with gmtime/localtime and strftime for Last-Modified header format.

* **Analogy:** `stat()` is like getting the metadata or “table of contents card” for a file in a library – tells you how many pages (size), what kind of item it is (book vs folder), and who can access it.

---

**Final cross-references and best practices:**

* Combining these in workflow:

  * **Accept loop**: use `fcntl` to set sockets non-blocking for event-driven IO.
  * **Signal handling**: use `signal(SIGINT, ...)` to handle shutdown, `signal(SIGPIPE, SIG_IGN)` to avoid crashes on client disconnects.
  * **Process control**: use `fork` & `execve` for CGI, and `waitpid` or signal SIGCHLD to clean up.
  * **File serving**: use `stat` to check the file type and size, `open`/`read` to get content, handle `errno` for errors and use `strerror` for logging.
  * **Security**: use `access` if you want to double-check permissions explicitly before open, and possibly if you implement directory traversal prevention (though `open` will fail if path is inaccessible).

    * E.g., preventing accessing `../secret` could be handled by checking path but not directly via access; need to sanitize inputs.
  * Always free resources: `freeaddrinfo`, close fds, closedir, etc., to avoid leaks.

We've thus grouped and explained all these functions in a beginner-friendly way with analogies and examples. Each group (Networking, Process, File, Polling, Address utils, Error/Misc) shows how these pieces fit into the overall puzzle of building a web server.