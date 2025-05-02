# File and Directory Handling

This section covers basic file I/O functions (`open, read, write, close`) and directory traversal (`opendir, readdir`). These are fundamental for serving files in a web server (reading static files, listing directory contents for auto-indexing, etc.). We will explain each in a beginner-friendly way with analogies and examples.

## open()

`open()` opens a file and returns a file descriptor (fd) referring to that file, which can then be used for reading or writing. It’s analogous to fopen in C stdio (but returns a low-level file descriptor int, not a FILE\*). You can use `open()` to access files on disk, device files, or even special files like `/dev/null`. In a web server, you’ll use it to open requested files to read their content (for GET requests) or to create files (for uploads).

* **Purpose:** Open a file path with specified access mode (read, write, etc.), possibly creating it if requested.
* **Analogy:** It’s like **opening a door** or a **book** – you get a handle (file descriptor) that lets you go in and interact with the contents. Until you `open()` a file, you can’t read or write it, just as you can’t read a book that’s closed on a shelf.
* **Usage:** `int fd = open(const char *pathname, int flags, mode_t mode);`

  * `pathname`: the path to the file (string).
  * `flags`: specifies how you want to open it (read/write/append, etc.). This is a bitmask of constants defined in `<fcntl.h>`.
  * `mode`: (optional) the file permissions to use if a new file is created. This parameter is used only when you include a creation flag like `O_CREAT`. It’s typically given as an octal number like 0644 (owner read/write, group and others read).
* **Return value:** On success, returns a non-negative file descriptor. On error, returns -1 and sets `errno` (e.g., `ENOENT` if file not found and you didn’t specify create, `EACCES` if permissions don’t allow, etc.).
* **Common flags:** (combine with bitwise OR `|` if multiple)

  * `O_RDONLY`: Open for reading only.
  * `O_WRONLY`: Open for writing only.
  * `O_RDWR`: Open for both reading and writing.
  * `O_CREAT`: Create the file if it doesn’t exist. Requires a `mode` argument (like 0644 for permissions).
  * `O_EXCL`: When used with `O_CREAT`, ensure the call fails if the file already exists (prevents overwriting an existing file).
  * `O_TRUNC`: If the file exists and you open for write, truncate it to length 0 (erase contents).
  * `O_APPEND`: Open in append mode (writes will always add to the end of file, regardless of current file position).
  * `O_NONBLOCK`: (less common for regular files, but used for pipes/special files) – open in non-blocking mode.
* **Webserv usage:**

  * Use `open()` to open static files to serve them. e.g., `open("index.html", O_RDONLY)`.
  * Use `open()` with `O_CREAT | O_WRONLY` to create a new file for uploads or for logging.
  * Use appropriate permissions: for example, 0644 gives owner read/write, others read – a safe default for a file.
  * Check for errors: If `open()` returns -1, you might send back an HTTP 404 (Not Found) or 403 (Forbidden) depending on `errno`.

**Example (opening a file for reading):**

```c
#include <fcntl.h>    // for open flags
#include <unistd.h>   // for close
...
int fd = open("config.cfg", O_RDONLY);
if (fd == -1) {
    perror("open failed");
    // handle error (maybe exit or send an HTTP 404 if file not found)
} else {
    printf("File opened, descriptor = %d\n", fd);
    // ... you can now read from fd
    close(fd);
}
```

**Example (opening/creating a file for writing):**

```c
int fd = open("log.txt", O_WRONLY | O_CREAT | O_APPEND, 0644);
if (fd == -1) {
    perror("open log.txt failed");
} else {
    const char *msg = "Server started\n";
    write(fd, msg, strlen(msg));
    close(fd);
}
```

In this example, we open (or create) "log.txt" for writing. We used `O_APPEND` so that we add to the file instead of overwriting it. The mode 0644 will apply only if the file needs to be created.

* **Note on modes:** The mode (3rd argument) is ignored unless you have `O_CREAT` in flags. Also, the actual permissions of the created file might be affected by the process’s **umask** – which masks out some permission bits. For instance, if you use 0644 and the umask is 0022, the resulting file permissions will be 0644 & \~0022 = 0644 & 0755 = 0644 (owner rw, group r, other r). That’s fine; just be aware umask can restrict permissions.
* **Closing:** Every `open()` should eventually have a corresponding `close()` when you’re done with the file (see **close()** below).
* **Error examples:**

  * `ENOENT` (No such file or directory) – path doesn’t exist (or a component of it doesn’t).
  * `EISDIR` – tried to open a directory with write flag or as a file.
  * `EACCES` – permission denied (file exists but you lack read/write rights, or search permission on a directory in the path).
  * `EMFILE` – process has too many files open.
  * `ENFILE` – system-wide too many files open.

## read()

`read()` reads data from a file descriptor into a buffer. It works on any file descriptor that supports reading: files, pipes, sockets, etc. It’s the fundamental call for input operations (unbuffered, unlike stdio’s fread which buffers).

* **Purpose:** Read up to a specified number of bytes from an open file descriptor into memory.
* **Analogy:** It’s like **reading letters from a mailbox into your hand**, or **reading pages from a book into your memory**. You specify how big your “hand” (buffer) is, and `read` will fill it with as much as available, up to that amount.
* **Usage:** `ssize_t nbytes = read(int fd, void *buffer, size_t count);`

  * `fd`: the file descriptor to read from (must be opened for reading).
  * `buffer`: a pointer to memory where data will be stored.
  * `count`: the maximum number of bytes to read into the buffer.
* **Return value:**

  * On success, returns the number of bytes actually read which could be less than `count` (if fewer bytes are available, e.g., reading near end-of-file, or if reading from a pipe or socket that currently has less data).
  * If it returns 0, that means **end-of-file** (for files) or the stream was closed (for pipes/sockets). In other words, no more data will come.
  * Returns -1 on error and sets `errno`. Possible errors: `EINTR` (interrupted by a signal, can retry), `EAGAIN` (if non-blocking and no data available yet), `EBADF` (fd not valid or not open for reading).
* **Behavior:** `read()` will block (wait) until at least one byte is available or until EOF is reached, unless the fd is non-blocking or a signal interrupts it. For regular disk files, reading at EOF returns 0 immediately.
* **Partial reads:** It’s normal that `read` might return fewer bytes than requested:

  * For disk files, if you ask for more bytes than remain until EOF, you’ll get only the remaining bytes.
  * For pipes/sockets, it may return anywhere from 1 to `count` bytes depending on what is in the kernel buffer at the moment.
  * Therefore, if you need exactly N bytes (like reading a fixed-size structure or message), you may need to call `read` in a loop until you’ve got N bytes or hit EOF.
* **Buffering:** `read` doesn’t append a null terminator. If reading text, you may want to add `buffer[nbytes] = '\0';` to treat it as a C-string (just ensure your buffer was allocated with size >= nbytes+1).

**Example (reading from a file descriptor):**

```c
char buf[1024];
ssize_t bytes_read = read(fd, buf, sizeof(buf));
if (bytes_read == -1) {
    perror("read failed");
} else if (bytes_read == 0) {
    printf("EOF or no data (if non-blocking)\n");
} else {
    printf("Read %zd bytes\n", bytes_read);
    // If we expect text:
    buf[bytes_read] = '\0';
    printf("Data: %s\n", buf);
}
```

If `fd` is from `open("file.txt", O_RDONLY)`, this will read up to 1023 bytes (keeping last for `'\0'` in case text). If the file is smaller, bytes\_read will be the file size and next read will return 0.

* **Webserv usage:** Use `read()` to:

  * Read data from a file (like the contents of an HTML file) to then send to a client.
  * Read data from a socket (though `recv` is an alternative that you might use for sockets; but `read` works as well on sockets).
  * Read from a CGI pipe for output, etc.
  * Always handle the case where `read` returns 0 (the client closed the connection or file ended).
* **Analogy extended:** If the file is a book, `open` opens it to the first page, and each `read` moves a bookmark along as you consume pages. When `read` returns 0, you hit the end of the book.

## write()

`write()` writes data from a buffer to a file descriptor. It’s the counterpart to `read()` for output. You use it to send data out to files, sockets, pipes, etc.

* **Purpose:** Write up to a specified number of bytes from your buffer to an open file descriptor.
* **Analogy:** Like **writing letters and dropping them into a mailbox** or **writing pages to a book**. You supply the data, and `write` delivers it into the file or communication channel.
* **Usage:** `ssize_t written = write(int fd, const void *buffer, size_t count);`

  * `fd`: the file descriptor to write to (must be opened for writing).
  * `buffer`: the data to write.
  * `count`: number of bytes to attempt to write from the buffer.
* **Return value:**

  * On success, returns the number of bytes actually written. It may be less than `count` (partial write) especially when writing to things like sockets or pipes if their buffers are full, or if a signal interrupts the call.
  * On error, returns -1 and sets `errno`. `EAGAIN` if non-blocking and can’t accept data now, `EPIPE` if writing to a pipe/socket whose read end is closed (and triggers SIGPIPE unless that’s ignored), `EBADF` if fd not open for writing, etc.
* **Partial writes:** While for regular disk files, a write will usually write all bytes (unless disk is full or so), for network sockets or pipes, `write` might accept only some bytes. You often need to loop until all data is written. For example, if you want to send a large response to a client, you might do:

  ```c
  size_t total = 0;
  while (total < data_length) {
      ssize_t w = write(client_fd, data + total, data_length - total);
      if (w <= 0) { /* handle error or EAGAIN */ break; }
      total += w;
  }
  ```

  This ensures you keep writing until done.
* **Blocking:** By default, `write` will block until at least some data is written (or error). For a socket in blocking mode, `write` can block if the TCP send buffer is full, which might happen if the network is slow or the peer is not reading. In a non-blocking mode, `write` will return -1 with `errno=EAGAIN` if it cannot send data immediately.
* **SIGPIPE:** Writing to a socket or pipe whose other end is closed will cause a SIGPIPE signal to be sent to your process. The default action of SIGPIPE is to terminate the process, which is undesirable in a server. To avoid that:

  * Ignore SIGPIPE (`signal(SIGPIPE, SIG_IGN)`) so the `write` just fails with EPIPE instead of killing the program.
  * Or on Linux, use `send(fd, buf, len, MSG_NOSIGNAL)` instead of write, which suppresses SIGPIPE for that call. Since Webserv is cross-platform, the typical approach is `signal(SIGPIPE, SIG_IGN)` at program startup.
* **Webserv usage:** After reading a file into a buffer, use `write(client_fd, buffer, n)` to send it to the client. Or use multiple writes if sending headers, then body, etc. If the server is using non-blocking sockets, integrate the logic with `select`/`poll` to know when you can write more.

**Example (writing to a file or socket):**

```c
const char response[] = "HTTP/1.1 200 OK\r\nContent-Length: 5\r\n\r\nHello";
size_t to_send = sizeof(response) - 1; // excluding null terminator
ssize_t sent = write(client_fd, response, to_send);
if (sent == -1) {
    perror("write failed");
} else {
    printf("Wrote %zd bytes out of %zu\n", sent, to_send);
    // If sent < to_send, you may attempt another write for the rest.
}
```

Here we tried to write an HTTP response. Usually, `write` would send it all in one go if the client buffer has space. If not, we’d send the remainder later (perhaps when the socket is writable again as indicated by poll/epoll).

* **Note:** `write` doesn’t add anything to your data (no null terminators or newlines automatically). You have to provide exactly what you want to send.
* **Closing and flushing:** Unlike higher-level I/O, there’s no flush function for low-level `write`. Data is handed off to the kernel, and for network it’s sent as soon as possible. For disk files, the kernel might cache it in memory before actually writing to disk (you can use `fsync` if you need to force it, but that’s advanced).
* **Large writes:** If you attempt to write an extremely large buffer, the kernel may limit how much is written in one syscall (for example, on some systems if you try to write hundreds of MB in one call, it might only write part and return that count). So always use the return value.

## close()

`close()` closes an open file descriptor, freeing it for reuse and releasing any resources associated with it. It’s important to close file descriptors when you’re done, to avoid resource leaks (like running out of file descriptors or keeping files locked/open unnecessarily).

* **Purpose:** Close a file, socket, or pipe descriptor, indicating you’re done using it.
* **Analogy:** Simply **closing a book or shutting a door** when you’re done. After you close it, you shouldn’t try to read or write through that handle; if you need it again, you’d have to open it anew.
* **Usage:** `int result = close(int fd);`
* **Return value:** 0 on success, -1 on error (errno will be set, though errors on close are rare. `EBADF` if fd was invalid or already closed. `EINTR` if interrupted by signal – in that case it's unclear if closed or not; usually, close is considered atomic or one can check if fd is closed by seeing if further ops error).
* **What it does:**

  * If this is the last reference to an open file (no other dup’d descriptors in this process or others), then the file is truly closed: the OS frees internal structures, and if it was a file on disk, other processes can now exclusively open it if they were waiting (e.g., if it was locked exclusively – beyond our scope).
  * For a socket: closing it will initiate connection teardown (for TCP, it sends a FIN to the other side). The other side’s `recv` may return 0 indicating EOF.
  * For a pipe: closing the write end will signal EOF to the read end (readers get 0). Closing the read end while a writer is still open will cause the writer to get SIGPIPE if they write.
* **Double close:** Be careful not to close a descriptor twice; the second close might inadvertently close a newly opened file that reused the same fd number (because once closed, the number can be reused).
* **Webserv usage:**

  * Close client sockets when done serving a request/connection (for persistent connections, maybe after a timeout or certain number of requests if not truly persistent).
  * Close the listening socket when shutting down the server.
  * Close files after sending their contents.
  * Close pipe fds in parent and child at appropriate times as discussed.
* **Tip:** After `close(fd)`, if you attempt `read(fd, ...)` or `write(fd, ...)`, you’ll get -1 with `errno = EBADF` (bad file descriptor). It’s good practice to perhaps set the variable to -1 after closing (to avoid accidental reuse in code logic).

**Example:**

```c
int fd = open("data.txt", O_RDONLY);
/* ... use the file ... */
if (close(fd) == -1) {
    perror("close failed");
}
```

Usually close doesn’t fail under normal conditions. If it does, you might not be able to do much (if a close is interrupted, the file might still close or not – historically it’s a bit tricky). In a simple program, just attempt to close and maybe log if it fails.

* **Note:** For network sockets, there’s also `shutdown()` (which allows you to half-close, e.g., stop writing while still reading or vice versa). But in many cases, `close()` is sufficient to terminate the connection fully. Webserv likely doesn’t need `shutdown()` unless implementing some graceful half-close for HTTP (usually not needed).
* **Close on exec:** If you fork/exec and don’t want a descriptor to remain open in the exec’d program, you can set the close-on-exec flag with `fcntl(fd, F_SETFD, FD_CLOEXEC)`. Alternatively, just close the fd in the child before calling `execve()`. Many server projects do this for security (to not leak server sockets into CGI processes). Check **fcntl()** in Error Handling for more on FD\_CLOEXEC.

## opendir()

While `open()` works for files (including directories as objects), to read the *contents* of a directory (i.e., list files in it), you use `opendir()` from the `<dirent.h>` library. `opendir()` opens a directory stream, giving you a pointer (of type `DIR*`) that can be used with `readdir()` to iterate over directory entries.

* **Purpose:** Open a directory for reading its entries (files/subdirectories within).
* **Usage:** `DIR *dirp = opendir(const char *pathname);`
* **Return value:** Returns a pointer to a `DIR` structure if successful, or `NULL` on failure (e.g., path doesn’t exist or is not a directory or you don’t have permission). `errno` will be set on failure.
* **Analogy:** It’s like **opening a filing cabinet drawer**. The `DIR*` is like a handle to that drawer, positioned at the first file entry inside. You’ll use `readdir` to get each file name, akin to taking files out one by one to look at them.
* **After opendir:** The `DIR*` is used with `readdir()` to actually get each entry. It maintains an internal position (which entry is next).
* **Don’t use open() for reading directory contents:** On many systems, you technically can use `open()` on a directory (if permissions allow) but you can’t read its contents with `read()` like a normal file (in some OS you could, but it’s not portable or in a raw format). `opendir`/`readdir` provide a portable way to get file names.

**Example (opening a directory):**

```c
#include <dirent.h>

DIR *dir = opendir("/path/to/directory");
if (!dir) {
    perror("opendir failed");
    return;
}
// Use readdir() in a loop...
struct dirent *entry;
while ((entry = readdir(dir)) != NULL) {
    printf("Found entry: %s\n", entry->d_name);
}
closedir(dir);
```

(This example also shows `readdir()` and `closedir` usage, which we’ll explain next.)

* **Webserv usage:** If your server supports directory listing (autoindex) when no index file is present, you’ll use `opendir()` to open the requested directory path and then use `readdir()` to get the list of files to include in the HTML response.
* **Error cases:** If the path is not a directory, `opendir` will fail (likely setting errno to ENOTDIR). If the directory doesn’t exist, errno might be ENOENT. If permission denied, EACCES.
* **Closing:** When done with the directory stream, call `closedir(dir)` to release resources (it closes the underlying file descriptor that was used to access the directory). `closedir` is analogous to `close` but for `DIR*` rather than an integer fd.

## readdir()

`readdir()` reads the next entry from an open directory stream (opened by `opendir`). Each call returns a pointer to a `struct dirent` which represents a directory entry (typically containing at least the file name).

* **Purpose:** Retrieve one file/directory name from the directory stream on each call, moving the internal position to the next entry.
* **Usage:** `struct dirent *entry = readdir(DIR *dirp);`
* **Return value:**

  * On success, returns a pointer to a `struct dirent` representing the next directory entry.
  * Returns `NULL` when no more entries are available **or** if an error occurred. To distinguish end-of-directory vs error, you can set `errno=0` before the call, and if `NULL` is returned and `errno` is still 0, it means end-of-directory (not an error). If `errno` changed, then it’s an error.
  * However, in most simple usage, you loop until `readdir` returns NULL, then break.
* **struct dirent:** Defined in `<dirent.h>`. Key field is `d_name` – the name of the entry (char array). There are other fields (like `d_type` on some systems which tells if entry is file/dir, or `d_ino` for inode number, etc.), but portable code might not rely on `d_type` (not available on all systems without `_DIRENT_HAVE_D_TYPE`).

  * `d_name` does not include the path, just the filename.
* **Typical loop:**

  ```c
  struct dirent *entry;
  while ((entry = readdir(dir)) != NULL) {
      const char *name = entry->d_name;
      // skip "." and ".." which are current and parent directory entries
      if (strcmp(name, ".") == 0 || strcmp(name, "..") == 0)
          continue;
      printf("Entry: %s\n", name);
  }
  ```

  This will print all entries except the special “.” and “..”.
* **Analogy:** Continuing the filing cabinet analogy, `readdir()` is like **pulling out the next file from the drawer**. Each call gives you the next filename.
* **Ordering:** `readdir` does not guarantee any sorted order. It returns entries in the order the file system provides (which might appear arbitrary). If you need sorted listing, you’d collect them and sort manually.
* **Multiple directory streams:** Each `DIR*` has its own position. If you `opendir` two directories, reading from one doesn’t affect the other.

**Example (listing files in a directory):**

```c
DIR *dir = opendir("/var/www/html");
if (!dir) {
    perror("opendir");
    return;
}
struct dirent *entry;
while ((entry = readdir(dir)) != NULL) {
    // Print all entries
    printf("Name: %s\n", entry->d_name);
}
closedir(dir);
```

* **Skipping “.” and “..”:** As mentioned, usually when listing contents to a user, you skip the pseudo-entries `"."` (current directory) and `".."` (parent directory). They will always appear in each directory.
* **Webserv usage:** For autoindex, you’d likely want to generate an HTML page with links to each entry. You’d gather entries via `readdir`, skip `.` and `..`, and possibly skip hidden files if desired (depending on specification). You might also stat each entry to know if it’s a directory (append a "/" to the name in listing perhaps) and maybe size or modification time if making a fancy listing.
* **Error handling:** If `readdir` returns NULL and `errno` isn’t 0, an error like a read error occurred. In practice, reading a directory rarely fails partway unless the directory was removed or something odd.

**closedir()**: When done, use `closedir(dir)` to close the directory stream (freeing internal memory and closing the underlying file descriptor). Always do this to avoid leaking fds.

---

**Cross-references:**

* `open`, `read`, `write`, `close` are low-level I/O akin to `fopen, fread, fwrite, fclose` in stdio (FILE\*). You can mix them (just ensure not to both use FILE\* and raw fd on the same file simultaneously without coordination, as they have separate buffers).
* Opening files may require checking existence/permissions; you can use `access()` (see **Error Handling and Misc**) to check if a file exists or is readable before open, though it’s not strictly necessary if you handle `open` errors.
* To get file information (size, type, etc.) you use `stat()` (see **Error Handling and Misc**). For example, after `open` you might use `fstat(fd, &st)` to get size for Content-Length.
* Directory entries from `readdir` give you names. If you need more info (like to check if an entry is a directory or file, or get its size), you would build a path (directory path + "/" + entry name) and use `stat()` on that path.
* Remember that file descriptors for regular files are separate from the network sockets. They all share the same descriptor table. So you might have fd=3 for a socket and fd=4 for a file, etc.
* Non-blocking I/O is usually not needed for disk files (the kernel will not block significantly on regular file reads under normal conditions, except maybe if reading from NFS or something remote). But for sockets, non-blocking is crucial for performance with select/poll.
* If implementing upload (HTTP PUT), you’d use `open(..., O_CREAT|O_WRONLY|O_TRUNC)` to create/truncate a file and then `write` to it as you receive data from client.

By mastering these file and directory functions, you enable your web server to serve static files from the filesystem and generate directory listings when needed.

---

# Polling and Event Handling

In a web server that handles multiple connections concurrently without multi-threading, we use **I/O multiplexing**: monitoring multiple file descriptors to see which ones are ready for I/O, so we can handle many clients in one or a few threads. The functions in this category (`select, poll, epoll, kqueue`) allow a single thread to **wait for events** (like “data is ready to read” or “socket is ready to write”) on many file descriptors at once.

We’ll cover each mechanism. At a high level:

* `select()` and `poll()` are more portable across Unix-like systems.
* `epoll` is Linux-specific, more efficient for large numbers of fds.
* `kqueue` is BSD/Mac-specific, also efficient and more general (can wait on file changes, signals, etc., not just sockets).

Think of these as an automated **telephone operator** or **door guard**: rather than you manually checking each phone line or door to see if someone is calling/knocking, you give a list to this mechanism and it will tell you which ones need attention.

## select()

`select()` is one of the oldest I/O multiplexing calls. It monitors sets of file descriptors for readiness to perform I/O: you tell it “here’s a set of fds for reading, writing, and exceptions” and it will block until one or more become ready or until a timeout expires.

* **Purpose:** Wait for any of a set of file descriptors to be ready for reading, writing, or have an exceptional condition.
* **Analogy:** You have multiple phone lines (file descriptors) and you hire an operator to **select** which line is ringing. You give the operator a list of lines to watch and the operator will come back and tell you which ones are ringing.
* **Usage:**

  ```c
  #include <sys/select.h>
  int select(int maxfd_plus_one, fd_set *readfds, fd_set *writefds, fd_set *exceptfds, struct timeval *timeout);
  ```

  * `maxfd_plus_one`: This is 1 more than the highest-numbered fd you are interested in. (Because `fd_set` is typically an array of bits indexed by fd number.)
  * `readfds`: a pointer to an `fd_set` of fds to check for readability (data available to read, or EOF, or connection pending in case of listening socket).
  * `writefds`: fds to check for writability (i.e., you can send without blocking; typically used if you delayed sending until socket was ready, or for connect completion).
  * `exceptfds`: fds to check for exception conditions (out-of-band data on TCP or errors).
  * `timeout`: how long to wait. Can be NULL (wait indefinitely until an event), or a timeval specifying seconds and microseconds to wait (can be 0 to poll and return immediately).
* **Return value:**

  * On success, returns the number of fds that are ready (i.e., the total number of bits set in the output fd\_sets).
  * The `fd_set`s you passed in will be modified on return: only those fds that are ready will be set in them (others are cleared).
  * Returns 0 if the timeout expired and no fds were ready (so it’s a way to do a timed poll).
  * Returns -1 on error (errno set). Common errors: `EINTR` (interrupted by signal, meaning you should perhaps retry or handle the interruption), or `EINVAL` (maybe maxfd\_plus\_one was negative or other invalid args).
* **fd\_set macros:**

  * `FD_ZERO(fd_set *set)` – initialize the set to be empty.
  * `FD_SET(int fd, fd_set *set)` – add an fd to the set.
  * `FD_CLR(int fd, fd_set *set)` – remove an fd from the set.
  * `FD_ISSET(int fd, fd_set *set)` – check if fd is set (ready) in the set (after select returns).
* **Limitations:**

  * There’s typically a limit on the maximum fd number `select` can handle, often fixed by `FD_SETSIZE` (usually 1024 by default on many systems). If your fd values go beyond that, select can’t handle them. You can change FD\_SETSIZE at compile time or use poll/epoll which don’t have that limit.
  * `select` uses bit masks, which become inefficient if you have a very large number of fds (scanning 0..max every time).
  * `select` can be slightly tricky because the fd\_sets are value-result: you need to re-set them each time before calling select again (they are overwritten by the result).
* **Webserv usage:**

  * In a simple scenario, you could use select to monitor the listening socket (for new connections) and all active client sockets (for incoming data, and maybe for ability to send data).
  * Example: FD\_SET(listen\_fd, \&readfds) and for each client\_fd FD\_SET(client\_fd, \&readfds). Then select.
  * When select returns, check FD\_ISSET(listen\_fd,\&readfds) – if true, you have a new connection to accept.
  * For each client, FD\_ISSET(client\_fd,\&readfds) – if true, that client has sent data (or closed).
  * You might also maintain a write set if you only want to send when socket is ready (often not needed for blocking sockets; but if non-blocking, you might want to wait for writable event if a previous write gave EAGAIN).
* **Timeout:** You can use timeout to implement periodic tasks or a server tick. For example, you could set a 5-second timeout to every select loop to occasionally check for cleaning up idle connections. If you set timeout to NULL, select will block indefinitely until an event happens (efficient, but you then need another mechanism to break out if you want to stop the server or do periodic tasks).
* **Example (using select):**

```c
fd_set readfds;
FD_ZERO(&readfds);
FD_SET(server_fd, &readfds);
FD_SET(STDIN_FILENO, &readfds);  // example: also watch standard input
int maxfd = (server_fd > STDIN_FILENO ? server_fd : STDIN_FILENO);
struct timeval tv;
tv.tv_sec = 5;
tv.tv_usec = 0;
int ready = select(maxfd + 1, &readfds, NULL, NULL, &tv);
if (ready == -1) {
    perror("select error");
} else if (ready == 0) {
    printf("No activity for 5 seconds, timeout.\n");
} else {
    if (FD_ISSET(STDIN_FILENO, &readfds)) {
        printf("Data available on STDIN\n");
    }
    if (FD_ISSET(server_fd, &readfds)) {
        printf("New connection ready to accept!\n");
    }
}
```

In this snippet, we monitor the server listening socket and standard input for 5 seconds. If a connection comes or someone types input, we detect it.

## poll()

`poll()` is a newer alternative to select. It does similar things but with a different interface that scales better with large descriptor values and allows more event types. Instead of bit sets, you provide an array of `struct pollfd`, each containing an fd and events of interest, and poll will update the array with which events occurred.

* **Purpose:** Wait for any of a set of fds to become ready for I/O (similar to select, but using a more dynamic data structure).
* **Usage:**

  ```c
  #include <poll.h>
  int poll(struct pollfd *fds, nfds_t nfds, int timeout);
  ```

  * `fds`: an array of `struct pollfd`. Each `struct pollfd` has:

    * `fd`: the file descriptor to monitor.
    * `events`: a bitmask of events you are interested in (e.g., `POLLIN` for readable, `POLLOUT` for writable, `POLLERR` for error, etc.).
    * `revents`: an output bitmask that poll sets to indicate which events actually occurred on that fd.
  * `nfds`: the number of entries in the fds array.
  * `timeout`: similar to select’s timeout, but in milliseconds. `timeout = -1` means wait indefinitely, `0` means return immediately (non-blocking poll).
* **Common event flags:**

  * Input flags (you set in `events` to request):

    * `POLLIN`: Data available to read (or connection request on listening socket).
    * `POLLOUT`: Writing now will not block (socket can accept more data).
    * `POLLERR`: Error condition (you don’t set this, it’s always monitored).
    * `POLLHUP`: Hang-up (the other end closed; also always monitored).
    * `POLLPRI`: There’s urgent data (out-of-band) to read.
  * Output flags (set by kernel in `revents`):

    * Same bits: e.g., if `revents & POLLIN` is set, that fd is ready for reading.
    * `POLLHUP` in revents means the fd has been closed/hung up (for sockets, means peer disconnected).
    * `POLLERR` means an error occurred on that fd.
* **Return value:**

  * `>0`: number of fds that have events (i.e., revents nonzero on that many entries).
  * `0`: timeout with no fds ready.
  * `-1`: error (errno set, e.g., EINTR if interrupted).
* **Behavior:** Unlike select’s fd\_set which is modified, the `fds` array `revents` fields are set, but the `events` field remains as given. You don’t need to repopulate the array structure each time from scratch (just update if fds change).
* **Advantages over select:**

  * No fixed limit like FD\_SETSIZE — you can have any number of fds.
  * Don’t need to calculate maxfd+1.
  * Easier to handle large sparse fds (no overhead scanning up to max).
  * `poll` also returns more info directly via revents (like HUP and ERR without separate except set).
* **Webserv usage:** You might use poll instead of select to handle multiple clients. You would:

  * Maintain an array of pollfd. Initially, one entry for the listening socket (with `events = POLLIN`).
  * When a new client connects (from accept), add a new pollfd entry for the client fd (monitoring `POLLIN` for incoming data, and possibly `POLLOUT` if you have pending data to send).
  * Loop: call poll(fds, nfds, timeout).
  * Iterate through the array to see which have `revents != 0`.

    * If it’s the listening socket and `POLLIN`, accept new connection.
    * If it’s a client socket and `POLLIN`, read request.
    * If `POLLHUP` or `POLLERR` on a client, that means disconnect or error, so close and remove that fd from the list.
    * If `POLLOUT` is set (and you asked for it because you had data to send), then you can try writing more data to that client.
  * Adjust the pollfd array as needed (removing closed connections, etc.)
* **Example (using poll):**

```c
struct pollfd pfds[2];
pfds[0].fd = server_fd;
pfds[0].events = POLLIN;            // watch for incoming connections
pfds[1].fd = client_fd;
pfds[1].events = POLLIN | POLLOUT;  // e.g., want to read and maybe write

int ret = poll(pfds, 2, 5000);  // 5 second timeout
if (ret == -1) {
    perror("poll error");
} else if (ret == 0) {
    printf("No activity within 5 seconds.\n");
} else {
    if (pfds[0].revents & POLLIN) {
        printf("server_fd is ready to accept a new connection\n");
    }
    if (pfds[1].revents & POLLIN) {
        printf("client_fd has data to read\n");
    }
    if (pfds[1].revents & POLLOUT) {
        printf("client_fd is ready for writing\n");
    }
    if (pfds[1].revents & (POLLHUP | POLLERR)) {
        printf("client_fd disconnected or error\n");
    }
}
```

This snippet sets up poll for a server socket and one client socket for demonstration. In a real loop, you’d dynamically manage the array and maybe use a larger array or dynamic allocation if many fds.

## epoll (epoll\_create, epoll\_ctl, epoll\_wait)

**epoll** is a Linux-specific high-performance event polling mechanism. Unlike select/poll which require re-specifying all fds on each call, epoll uses a persistent set of watched fds in the kernel, and you just ask for events. It’s better for scenarios with many fds where only a few are active at once. Webserv on Linux might use epoll to handle a large number of clients efficiently.

epoll involves multiple functions:

* `epoll_create` (or `epoll_create1`) to create an epoll instance.
* `epoll_ctl` to add or remove fds to the instance, and specify what events to watch.
* `epoll_wait` to wait for events on that set.

Think of epoll as maintaining an **event registry** in the kernel. You register interest in certain events on fds, and then you wait for the kernel to feed you events.

### epoll\_create()

* **Purpose:** Create a new epoll instance (an object in the kernel that will keep track of your interests).
* **Usage:** `int epoll_fd = epoll_create(int size);`

  * Historically, `size` was a hint for the number of fds you expected to track (the kernel ignores it now except it must be >0). Modern usage is often `epoll_create1(flags)` where flags can be 0 or `EPOLL_CLOEXEC` to set close-on-exec.
* **Return value:** Returns a file descriptor for the new epoll instance. This fd is used in `epoll_ctl` and `epoll_wait`. On error, returns -1 (errno set).
* **Important:** You should close this fd when done (using `close(epoll_fd)`) to free resources.
* **Example:**

```c
int epfd = epoll_create(1);  // 1 is just a non-zero hint
if (epfd == -1) {
    perror("epoll_create failed");
    exit(1);
}
```

* **Notes:** This fd doesn’t correspond to a normal file/socket; it’s an epoll handle. But it counts toward your process’s open fd limit.
* **Use EPOLL\_CLOEXEC if available:** In Linux, `epoll_create1(EPOLL_CLOEXEC)` can be used to avoid the epoll fd being inherited by child processes on exec (close-on-exec).

### epoll\_ctl()

* **Purpose:** Control which file descriptors are monitored by the epoll instance (add new, modify existing, remove).
* **Usage:** `int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);`

  * `epfd`: the epoll instance file descriptor (from `epoll_create`).
  * `op`: operation code:

    * `EPOLL_CTL_ADD`: add `fd` to be watched for events specified by `event`.
    * `EPOLL_CTL_MOD`: modify the events for an already-added `fd`.
    * `EPOLL_CTL_DEL`: remove `fd` from being watched.
  * `fd`: the file descriptor you want to manage (e.g., a socket).
  * `event`: a pointer to an `struct epoll_event` that specifies what to watch for:

    * `struct epoll_event { uint32_t events; epoll_data_t data; }`
    * `events`: a bit mask of events (similar to poll’s, e.g., `EPOLLIN`, `EPOLLOUT`, `EPOLLERR`, `EPOLLHUP`, plus some epoll-specific flags like `EPOLLET` for edge-triggered, `EPOLLONESHOT`, etc.).
    * `data`: a union (often used as `data.ptr` or `data.fd` or `data.u64`) that you can set to associate some data with this fd. When events come out via epoll\_wait, it returns this same `data`. For simplicity, many just store the fd itself in `data.fd`, or a pointer to a struct representing the connection.
* **Return value:** 0 on success, -1 on error (e.g., adding a duplicate fd yields EEXIST, modifying a non-existent yields ENOENT, etc.).
* **Example (adding a server socket to epoll interest list):**

```c
struct epoll_event ev;
ev.events = EPOLLIN;       // we want to know when fd is readable
ev.data.fd = server_fd;    // store fd (you could store index or pointer)
if (epoll_ctl(epfd, EPOLL_CTL_ADD, server_fd, &ev) == -1) {
    perror("epoll_ctl ADD server_fd failed");
    exit(1);
}
```

* **Modify example:** If you later want to also watch for `EPOLLOUT` on a client fd (say after partially sending data and waiting to send more), you can do:

```c
ev.events = EPOLLIN | EPOLLOUT;
ev.data.fd = client_fd;
epoll_ctl(epfd, EPOLL_CTL_MOD, client_fd, &ev);
```

* **Delete example:** When a client disconnects or you close a socket:

```c
epoll_ctl(epfd, EPOLL_CTL_DEL, client_fd, NULL);
```

(After that you can close(client\_fd)). Note: Some docs say event parameter is ignored for DEL, so you can pass NULL.

* **Edge vs Level triggered:** By default, epoll is level-triggered like select/poll (meaning it will keep returning an event as long as data is available or buffer space available). If you add `EPOLLET` to `ev.events`, it becomes edge-triggered (meaning it notifies you only when the state *transitions* from no data to data, etc.). Edge-triggered is more efficient but requires you to read/write until EAGAIN in one go. For simplicity, you can stick to level-triggered in Webserv unless you want an extra challenge.

### epoll\_wait()

* **Purpose:** Wait for events on the epoll instance (the fds you’ve added via epoll\_ctl). It returns a list of fds/events that are ready.
* **Usage:** `int n = epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);`

  * `epfd`: the epoll instance fd.
  * `events`: an array of `struct epoll_event` to be filled with the events that occurred.
  * `maxevents`: the maximum number of events we asked to retrieve (the length of the `events` array). This must be >0.
  * `timeout`: how long to wait (ms). -1 means block indefinitely until an event, 0 means return immediately (non-blocking poll of events).
* **Return value:**

  * Returns the number of events stored in the `events` array (i.e., number of fds ready).
  * 0 if timed out with no events.
  * -1 on error (errno set, e.g., EINTR if interrupted by signal).
* **Behavior:** If at least one fd is ready, epoll\_wait can return immediately (with those events). If none are ready, it waits up to the timeout.
* **After return:** You iterate over the `events[0..n-1]` returned. Each `events[i]` has:

  * `events[i].data` containing whatever you set in epoll\_ctl (often the fd or a pointer).
  * `events[i].events` containing a bitmask of what happened (EPOLLIN, EPOLLOUT, EPOLLHUP, etc.). Note: EPOLLERR and EPOLLHUP are usually always reported if they occur, you don’t need to have them in the requested events to get them.
* **Example (epoll\_wait usage):**

```c
struct epoll_event events[10];
int nfds = epoll_wait(epfd, events, 10, -1);
if (nfds == -1) {
    perror("epoll_wait failed");
    exit(1);
}
for (int i = 0; i < nfds; ++i) {
    int fd = events[i].data.fd;
    uint32_t evmask = events[i].events;
    if (evmask & EPOLLIN) {
        if (fd == server_fd) {
            // ready to accept new connection
        } else {
            // ready to read from client 'fd'
        }
    }
    if (evmask & EPOLLOUT) {
        // fd is ready to send more data (previously not fully writable)
    }
    if (evmask & (EPOLLHUP | EPOLLERR)) {
        // an error or hangup occurred on this fd
        // usually means you should close it
    }
}
```

* **Key differences from select/poll:**

  * After you add fds, you don’t pass them each time; you only call epoll\_wait with an empty array for output.
  * epoll tells you directly which fds are active (via the data you stored). You don’t have to loop over all possible fds checking.
  * Much more efficient when number of active fds is much smaller than total fds.
* **Webserv usage:** Using epoll, you’d typically:

  * Create epoll instance.
  * Add listening socket (watch EPOLLIN).
  * In loop: call epoll\_wait.
  * For each ready event:

    * If it’s server\_fd with EPOLLIN, accept new client and `epoll_ctl(ADD)` that new client fd with EPOLLIN (and maybe EPOLLET if using edge triggered).
    * If it’s a client\_fd with EPOLLIN, read request. If read 0 (client closed), close and `DEL` it.
    * If received a partial request and need to wait for more, nothing special, just continue.
    * After reading request, you will generate a response. You might immediately try `write`, or if not all sent, then modify that fd’s event to also include EPOLLOUT so that epoll will notify you when you can send more. Alternatively, always reading/writing as able whenever EPOLLIN/EPOLLOUT come.
    * If EPOLLOUT event occurs for a client, attempt to send remaining data.
    * If finished sending everything, you might clear EPOLLOUT interest (MOD back to just EPOLLIN if keeping connection open) or close the connection if done.
* **Edge-triggered note:** If EPOLLET is used, `epoll_wait` will give an event only once when the socket goes from not ready to ready. You then must read all available data (loop until `read` returns EAGAIN) or you won’t get another notification (because it’s edge triggered). With level-triggered (default), if you don’t read all data, epoll\_wait will keep returning that fd as ready until you do. Level-triggered is simpler, albeit might be slightly less efficient due to repeated notifications if you don’t drain promptly.

## kqueue() and kevent()

`kqueue`/`kevent` are the BSD/Mac equivalent of epoll (and more). They allow monitoring many kinds of events (file descriptors, signals, timers, etc.) via a central event queue. On macOS (which 42 students often use), you might use kqueue since epoll isn’t available. The usage is conceptually similar to epoll but with different function calls and data structures.

### kqueue()

* **Purpose:** Create a new kernel event queue.
* **Usage:** `int kq = kqueue();`
* **Return value:** Returns a file descriptor for the new kqueue, or -1 on error.
* **After creation:** Like epoll’s fd, you use this kq descriptor with `kevent()` calls to register events and to wait for events.
* **Close:** You should close(kq) when done.

### kevent()

`kevent` serves two roles: registering (or modifying/deleting) events, and waiting for events. There are a couple of ways to call it, but typically:

* **To register events:** You prepare an array of `struct kevent` that describe what you want to monitor, and call `kevent(kq, changelist, nchanges, NULL, 0, NULL)` to apply those changes.
* **To wait for events:** You call `kevent(kq, NULL, 0, eventlist, maxevents, timeout)` to retrieve events into an array.

One call can also do both (apply some changes and wait in one go), but often it’s separated for clarity.

* **struct kevent (BSD definition):** Contains fields like:

  * `ident` (the identifier, e.g., an fd or signal number),
  * `filter` (type of event, e.g., EVFILT\_READ, EVFILT\_WRITE, EVFILT\_SIGNAL, etc. For socket reading you use EVFILT\_READ, for writing EVFILT\_WRITE),
  * `flags` (operation flags like EV\_ADD, EV\_DELETE, EV\_ENABLE, EV\_DISABLE, EV\_ONESHOT, etc.),
  * `fflags` (filter-specific flags, e.g., for EVFILT\_SIGNAL, which signals; usually 0 for I/O),
  * `data` (for return, e.g., number of bytes available to read, or other info; when registering you might set to 0),
  * `udata` (user data, can store a pointer or integer to identify the event, similar to epoll’s data).

* **EV\_SET macro:** There’s a macro `EV_SET(&kev, ident, filter, flags, fflags, data, udata)` to initialize a kevent structure.

* **Register example:** To add a socket fd for readability:

  ```c
  struct kevent change;
  EV_SET(&change, sockfd, EVFILT_READ, EV_ADD | EV_ENABLE, 0, 0, NULL);
  kevent(kq, &change, 1, NULL, 0, NULL);
  ```

  This says: monitor `sockfd` for read events, add and enable it. `udata` we left NULL (we could put (void\*)(intptr\_t)sockfd to identify).

* **Wait example:**

  ```c
  struct kevent events[10];
  int nev = kevent(kq, NULL, 0, events, 10, NULL);
  for(int i=0; i<nev; ++i) {
      if(events[i].filter == EVFILT_READ) {
          int fd = events[i].ident;
          // ready to read on fd
      }
      if(events[i].filter == EVFILT_WRITE) {
          int fd = events[i].ident;
          // ready to write on fd
      }
      if(events[i].flags & EV_EOF) {
          // EV_EOF in data means connection closed (for sockets)
          // events[i].ident is the fd which might have closed or got EOF.
      }
  }
  ```

  Note: For sockets, when a socket is closed or disconnected, kqueue will set EV\_EOF flag in the event, and also put the socket’s fd as ready for read with data=0 (like EOF).

* **Differences from epoll:**

  * kqueue event registration can specify EV\_ONESHOT (similar to epoll oneshot), or EV\_CLEAR (which is like edge-triggered, meaning clear the event after delivering).
  * If not EV\_CLEAR, kqueue events are level-triggered by default (deliver events as long as condition persists, unless you disable).
  * kqueue can monitor many things: EVFILT\_SIGNAL for signals, EVFILT\_TIMER for timers, etc. But for Webserv, main interest is EVFILT\_READ/WRITE on sockets.

* **Webserv usage on Mac:**

  * Create kqueue.
  * Register server socket EVFILT\_READ.
  * On accept new client, EV\_SET for that client fd EVFILT\_READ (and EVFILT\_WRITE if needed).
  * Wait with kevent.
  * Process similar to epoll loop, but check event.filter and maybe events\[i].flags for EOF or error.
  * If a client disconnected (EV\_EOF set with filter EVFILT\_READ, data=0), then you remove that fd (EV\_DELETE) and close it.
  * If you want to temporarily disable events (like not get EVFILT\_WRITE until you have data to send), you can register it when needed or use EV\_DISABLE/EV\_ENABLE to turn it off/on.

* **Closing fds:** If you close a file descriptor that’s registered in kqueue, kqueue will automatically remove it (and you’ll likely get an EV\_EOF or error event). But it’s good practice to EV\_DELETE before closing if possible.

* **Analogy:** If epoll is a high-tech event notifier, kqueue is similarly an event bureau. Instead of telling it what to do each time, you set up subscriptions (EV\_ADD) and then you get messages (kevent returns events) when those subscriptions trigger.

**Summary of Polling Mechanisms:**

* All of these (select, poll, epoll, kqueue) serve the same goal: wait for I/O without busy waiting, allowing a single thread to manage many connections.
* **select:** simple but has fd\_set size limit and overhead of rewriting sets each time.
* **poll:** simpler interface without fd limit, but still O(n) scanning of fds.
* **epoll/kqueue:** scalable (O(active\_events) per wakeup, not O(total\_fds)). Require setup of an instance and control calls.
* For Webserv on Linux, epoll is a great choice. On Mac, kqueue is the go-to. Poll is a safe portable fallback (42 projects might encourage using poll for portability, or handling both via conditional compile).
* Edge vs level trigger: if using epoll with EPOLLET or kqueue with EV\_CLEAR, be sure to handle reading/writing until empty/full, otherwise you’ll miss events.
* Example cross-ref: the Medium article mentioned `poll` and `epoll` as better alternatives to `select`, and how `select` is more portable but limited. Indeed, that’s why modern servers often prefer epoll on Linux.

---

# Address and Protocol Utilities

This section covers miscellaneous network-related functions that help set up addresses, manage options, and get network protocol info. These are not directly for sending/receiving data, but they make using sockets easier and more robust.

## getaddrinfo()

`getaddrinfo()` is a modern function to resolve hostnames and service names to socket addresses. It replaces older functions like `gethostbyname()` and `getservbyname()`. It can handle both IPv4 and IPv6, and returns a linked list of results (struct addrinfo), which can be tried in turn for connecting or binding.

* **Purpose:** Convert human-friendly address info (like a hostname "[[www.example.com](http://www.example.com/)](http://www.example.com)" or a service name "http"/port "80") into a list of `sockaddr` structures that can be used with `socket()`, `bind()`, or `connect()`.
* **Analogy:** It’s like using a **phone book** or **directory assistance**. You give it a name and it gives you one or more possible numeric addresses.

  * For example, you might ask: "Give me the address for host 'localhost' and service '8080'." It might return an IPv6 address ::1 and an IPv4 address 127.0.0.1 for that combination.
* **Usage:**

  ```c
  #include <netdb.h>
  int getaddrinfo(const char *node, const char *service,
                  const struct addrinfo *hints,
                  struct addrinfo **res);
  ```

  * `node`: Host name to resolve (e.g., "[[www.42.fr](http://www.42.fr/)](http://www.42.fr)") or an IP string ("198.51.100.5"). Can be `NULL` if you want to get a result suitable for binding to the local address (see AI\_PASSIVE below).
  * `service`: Service name or port number as a string. E.g., "http" or "80". Could also be something like "8080" or "ftp". If `node` is NULL, you usually give a service (port) to get addresses to bind to. If both `node` and `service` are non-NULL, it will resolve a host and service (port).
  * `hints`: A pointer to an addrinfo struct you fill with criteria (optional, can be NULL). This can specify preferences like IPv4/IPv6, TCP/UDP, etc.
  * `res`: Pointer to an `addrinfo*` that will point to the linked list of results on success.
* **Return value:** 0 on success, or a non-zero **error code** on failure. These error codes can be fed to `gai_strerror(err)` to get a message (similar to strerror for getaddrinfo).
* **struct addrinfo:** It is defined in `<netdb.h>` and typically has fields:

  * `ai_family` (address family: AF\_INET, AF\_INET6, etc.)
  * `ai_socktype` (SOCK\_STREAM, SOCK\_DGRAM, etc.)
  * `ai_protocol` (usually IPPROTO\_TCP, IPPROTO\_UDP, etc., or 0 if default)
  * `ai_addrlen` (length of ai\_addr)
  * `ai_addr` (pointer to a struct sockaddr, cast to (struct sockaddr\*) when used, could be sockaddr\_in or sockaddr\_in6 underlying)
  * `ai_next` (pointer to next addrinfo in list)
  * There’s also `ai_flags` in hints input, and `ai_canonname` if requested.
* **Common hint settings:**

  * Set `hints.ai_family = AF_UNSPEC` to allow both IPv4 and IPv6 (you’ll get possibly both).
  * Set `hints.ai_socktype = SOCK_STREAM` for TCP (or SOCK\_DGRAM for UDP).
  * Set `hints.ai_flags = AI_PASSIVE` if you intend to use the result for binding a server socket. `AI_PASSIVE` means: if `node` is NULL, return wildcard addresses (like 0.0.0.0 or :: for all interfaces). If not set and node is NULL, some implementations might return none or something like loopback only.
  * `AI_NUMERICHOST` if you want to treat the node string purely as numeric (no DNS lookup).
  * `AI_CANONNAME` if you want `ai_canonname` filled with the official name of the host (only for first result).
* **Using results:** Typically you iterate the linked list:

  ```c
  struct addrinfo *res, *ai;
  int err = getaddrinfo(host, port, &hints, &res);
  if (err) {
      fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(err));
      return;
  }
  for(ai = res; ai != NULL; ai = ai->ai_next) {
      int fd = socket(ai->ai_family, ai->ai_socktype, ai->ai_protocol);
      if(fd < 0) continue;
      if(connect(fd, ai->ai_addr, ai->ai_addrlen) == 0) {
          // success!
          break;
      }
      close(fd);
  }
  if (ai == NULL) {
      fprintf(stderr, "Could not connect to any address\n");
  }
  freeaddrinfo(res);
  ```

  This example shows how a client might try each address until connect succeeds. For a server using `bind()`, you’d do similar: try each until bind success.
* **Memory management:** The `res` linked list is dynamically allocated. You must call `freeaddrinfo(res)` when done to avoid memory leak.
* **Webserv usage:** If your server is to be robust, you could use `getaddrinfo` to set up the listening socket(s):

  * For example, allow an option in config to specify a hostname or allow IPv6. You could do `getaddrinfo(NULL, "8080", hints with AI_PASSIVE)` to get addresses to bind to (which might return an IPv6 and an IPv4 wildcard). You could then create sockets for each and bind/listen.
  * If you want to listen on a specific interface or support domain names in config, `getaddrinfo` will handle the name resolution for you.
  * Many simple projects might avoid this and just use hardcoded IPv4 via `sockaddr_in`. But it’s good to know.
* **Analogy extended:** If you were mailing a letter and you have a name and city, you’d use a directory to find the street address. Similarly, `getaddrinfo` finds the binary IP and port given a name and service.

**Example (using getaddrinfo for a server bind):**

```c
struct addrinfo hints, *res;
memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;      // IPv4 or IPv6
hints.ai_socktype = SOCK_STREAM;  // TCP
hints.ai_flags = AI_PASSIVE;      // for binding: wildcard IP if host is NULL

int err = getaddrinfo(NULL, "8080", &hints, &res);
if (err != 0) {
    fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(err));
    exit(1);
}
int listen_fd;
struct addrinfo *ai;
for(ai = res; ai != NULL; ai = ai->ai_next) {
    listen_fd = socket(ai->ai_family, ai->ai_socktype, ai->ai_protocol);
    if (listen_fd < 0) continue;
    int yes=1;
    setsockopt(listen_fd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof(yes));
    if (bind(listen_fd, ai->ai_addr, ai->ai_addrlen) == 0) break;  // success
    close(listen_fd);
}
if (ai == NULL) {
    fprintf(stderr, "Could not bind to any address\n");
    exit(1);
}
freeaddrinfo(res);
listen(listen_fd, SOMAXCONN);
```

This tries each address returned (which could include `0.0.0.0:8080` and `[::]:8080` on a dual-stack system). It sets SO\_REUSEADDR (more on that next) for good measure, and binds to the first one that works. After binding, it listens. This way the code works for IPv4 or IPv6 seamlessly.

## freeaddrinfo()

* **Purpose:** Free the linked list of addrinfo that `getaddrinfo` allocated.
* **Usage:** `freeaddrinfo(struct addrinfo *res);` where `res` was obtained from `getaddrinfo`.
* **What it does:** Iterates and frees all nodes in the list, including any dynamically allocated addresses and canonical name strings inside.
* **Just remember:** Every successful `getaddrinfo` call should be paired with a `freeaddrinfo` when done.

There’s not much else to explain; just don’t forget to call it or you’ll leak memory.

## setsockopt()

`setsockopt()` allows you to set options on a socket (things like timeouts, buffer sizes, and various protocol-specific toggles). For Webserv, one of the most commonly used options is `SO_REUSEADDR`, and possibly `SO_REUSEPORT`, `SO_KEEPALIVE`, or setting socket to non-blocking via `fcntl` (though non-blocking is often done with `fcntl()` rather than `setsockopt`, except some protocols allow O\_NONBLOCK in open, etc.). We’ll focus on the common ones.

* **Purpose:** Configure options for the socket at the level of the socket or the underlying protocol.
* **Usage:**

  ```c
  #include <sys/socket.h>
  int setsockopt(int sockfd, int level, int optname,
                 const void *optval, socklen_t optlen);
  ```

  * `sockfd`: the socket file descriptor.
  * `level`: the level at which the option exists:

    * `SOL_SOCKET` for general socket options (like SO\_REUSEADDR).
    * `IPPROTO_TCP` for TCP-specific (like TCP\_NODELAY).
    * `IPPROTO_IP` for IPv4 options, `IPPROTO_IPV6` for IPv6 options, etc., if needed.
  * `optname`: the name of the option you want to set.
  * `optval`: pointer to the value (or struct) that you’re setting.
  * `optlen`: size of that value.
* **Return value:** 0 on success, -1 on error (errno set, e.g., ENOPROTOOPT if the option is not available at that level, EINVAL for bad optlen, etc.).
* **Common socket options (level = SOL\_SOCKET):**

  * `SO_REUSEADDR`: Allows reuse of a local address. For TCP, this lets you bind a socket to an address\:port even if a previous connection on that port is in TIME\_WAIT or similar. Without it, if you restart your server quickly, bind might fail with “Address already in use” until a timeout passes. Almost every server sets this:

    ```c
    int yes = 1;
    setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof(yes));
    ```
  * `SO_REUSEPORT`: (Not always available on all systems, but on modern Linux and BSD it is) Allows multiple sockets to bind to the same address/port combination, typically to set up multi-threaded or multi-process servers where each thread/process has its own socket but kernel load-balances incoming connections. If not doing such advanced usage, you don’t need this. (In a 42 project context, probably not needed unless they explicitly want to allow binding same port multiple processes.)
  * `SO_KEEPALIVE`: Enables periodic keepalive messages on the connection, to detect dead peers (for long-lived connections that might silently drop). Default is off. You could enable it with:

    ```c
    int yes = 1;
    setsockopt(sockfd, SOL_SOCKET, SO_KEEPALIVE, &yes, sizeof(yes));
    ```

    if you want the kernel to automatically send keepalive probes on idle connections (this might be beyond requirements).
  * `SO_RCVBUF` / `SO_SNDBUF`: Adjust receive/send buffer sizes (rarely needed to change for typical usage).
  * `SO_LINGER`: Controls behavior when closing a socket with unsent data (could block close or discard data).
  * `SO_BROADCAST`: Allows sending datagrams to broadcast addresses (for UDP).
* **TCP-level options (level = IPPROTO\_TCP):**

  * `TCP_NODELAY`: Disables Nagle’s algorithm. Nagle’s algorithm waits briefly to collect small packets into a single larger packet (to reduce network overhead). `TCP_NODELAY` = 1 turns that off, sending small packets immediately. For some applications like real-time or interactive, you set this. For HTTP, typically you want to keep Nagle off for interactive request/response (some frameworks turn it off to send data without delay, but many leave it on and it’s usually fine).

    ```c
    int yes = 1;
    setsockopt(sockfd, IPPROTO_TCP, TCP_NODELAY, &yes, sizeof(yes));
    ```

    (Only meaningful on a connected TCP socket, not on listening sockets.)
* **IP-level options (level = IPPROTO\_IP or IPPROTO\_IPV6):** e.g., `IP_TTL` to set TTL, `IPV6_V6ONLY` to restrict an IPv6 socket to IPv6 only (on some systems by default an AF\_INET6 socket can accept IPv4 mapped addresses ::ffff:127.0.0.1, if you want to ensure no IPv4, you setsockopt IPV6\_V6ONLY).

  * If Webserv wants to support both v4 and v6, you might actually disable V6ONLY on an IPv6 socket so it can accept v4 connections as mapped addresses, or you open separate sockets.
* **Webserv usage highlights:**

  * Always set `SO_REUSEADDR` on listening sockets before bind. This is almost mandatory to avoid "Address already in use" during restarts.
  * If running on Linux and wanting multi-process (not likely in 42 project), `SO_REUSEPORT` might be used but probably not needed here.
  * Possibly set `TCP_NODELAY` on client sockets if you want to send responses immediately without small packet delays (not strictly required, but something to consider).
  * `SO_KEEPALIVE` could be enabled if you want to detect dead connections (not essential for short HTTP transactions, more for long-lived websockets or such).
  * For non-blocking, you use `fcntl()` rather than setsockopt.
* **getsockopt()**: The counterpart to retrieve options. Not heavily used in Webserv except maybe to check something like socket error status or buffer sizes. But just know it exists (similar signature).

**Example (setsockopt SO\_REUSEADDR):**

```c
int yes = 1;
if (setsockopt(listen_fd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof(yes)) < 0) {
    perror("setsockopt SO_REUSEADDR failed");
}
```

Do this after socket() and before bind().

## getsockname()

`getsockname()` returns the current address to which a socket is bound. This is useful if you called `bind()` with port 0 (which means "choose an available port for me") and you want to know which port was chosen, or generally to verify what local address a socket is using.

* **Purpose:** Retrieve the local address (IP and port) of a socket.
* **Usage:**

  ```c
  #include <sys/socket.h>
  int getsockname(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
  ```

  * You pass in an `addrlen` initially set to the size of your sockaddr buffer. On return, `addr` is filled with the socket’s local address and `addrlen` is set to the actual size used.
* **Return value:** 0 on success, -1 on error.
* **When to use:**

  * After `bind()`, though usually you already know what you bound to (except the ephemeral port case).
  * After `connect()` on a client socket, to find out which local IP/port was used for the connection (particularly if you didn’t bind it manually).
  * On an `accept()`ed socket, to see which of the server’s local addresses accepted the connection (if server is multi-homed or bound to multiple addresses).
* **Analogy:** If someone calls you (connects), `getsockname` is like asking "what number am I (the server) being called at?" Usually you know your own number, but if you have multiple lines or random assignment, you might need to ask.
* **Structure:** It will fill either a `sockaddr_in` or `sockaddr_in6` (or others) depending on the socket’s family.

  * For IPv4: you can cast `addr` to `(struct sockaddr_in*)` and then use `ntohs(addr_in->sin_port)` and `inet_ntoa(addr_in->sin_addr)` to print.
  * For IPv6: cast to `struct sockaddr_in6` and use `inet_ntop` to format address.
* **Example:**

```c
struct sockaddr_in addr;
socklen_t len = sizeof(addr);
if (getsockname(client_fd, (struct sockaddr*)&addr, &len) == 0) {
    printf("Local address = %s:%d\n",
           inet_ntoa(addr.sin_addr),
           ntohs(addr.sin_port));
}
```

This prints the local IP and port of the client socket (which was connected to a server). For example, it might show "192.168.1.5:52344", meaning the OS picked port 52344 for this outgoing connection.

* **Webserv context:** Not commonly needed in a basic server. Possibly if you allow `bind` to 0 port (random port) for some reason (like running multiple ephemeral servers), you might call `getsockname` to know which port was chosen to maybe display it or log it. Or in testing, if binding to port 0 (system assign) to avoid conflicts.
* Could also be used to confirm that a socket is indeed bound to what you expect (for debugging).
* There's also `getpeername()` which is the counterpart to get the address of the remote side of a connection, if needed (e.g., after accept to get client address if you didn't already from accept, or on a connected socket to see who you're connected to).

## getprotobyname()

`getprotobyname()` is a legacy function that returns a `protoent` structure for a given protocol name (like "tcp" or "udp"). In practice, you rarely need to call this because you often know the protocol number or you pass 0 to `socket()` and let it choose. But it’s allowed, so here’s what it does:

* **Purpose:** Look up a protocol by name (like a lookup in `/etc/protocols` file) to get its number and aliases.
* **Usage:**

  ```c
  #include <netdb.h>
  struct protoent *getprotobyname(const char *name);
  ```

  * `name`: the protocol name, e.g., "tcp", "udp", "icmp".
* **Return:** Pointer to a static `protoent` struct (or NULL if not found). The `protoent` struct has fields:

  * `p_name` (official name, e.g., "tcp"),
  * `p_proto` (protocol number, e.g., 6 for TCP, 17 for UDP),
  * `p_aliases` (NULL-terminated array of alternate names).
* **Note:** These functions (`getprotobyname`, `getprotobynumber`) are not thread-safe in the old versions (they return pointers to statically allocated data). In modern usage, there are reentrant versions like `getprotobyname_r`. But for a simple usage or a single-threaded context, `getprotobyname` is fine.
* **Example:**

```c
struct protoent *proto = getprotobyname("tcp");
if(proto) {
    printf("TCP protocol number is %d\n", proto->p_proto);
}
```

This should print "6" because TCP is protocol number 6 in the IP suite.

* **Where you’d use it:** Possibly when calling `socket()` if you wanted to specify the protocol number explicitly instead of 0:

  ```c
  struct protoent *proto = getprotobyname("tcp");
  socket(AF_INET, SOCK_STREAM, proto ? proto->p_proto : 0);
  ```

  Here `proto->p_proto` would be IPPROTO\_TCP typically (6).
* But since you can just use `IPPROTO_TCP` constant (defined in `<netinet/in.h>`) or simply 0 for default, this function isn’t really necessary. It’s more for completeness or if reading some config that gives protocol names.
* Could also be used if you had a text config where protocol is given as a name and you need the number.
* **Webserv usage:** Likely minimal. The allowed functions list includes it presumably because it’s part of basic networking functions, but you might not need it explicitly. If you do use `getaddrinfo`, you get the protocol in `ai_protocol` already (no need to call getprotobyname).
* If not using getaddrinfo and you want to support both TCP/UDP or something, you might parse a string and then call getprotobyname to get the number for socket.

In summary, `getprotobyname` is a helper to convert "tcp" -> 6, "udp" -> 17, etc. For Webserv (HTTP server), you know you want TCP, so using the constant or 0 is easier.

---

**Cross-references and overall notes:**

* Use `getaddrinfo` for flexible address resolution, and always `freeaddrinfo`.

* Use `setsockopt` right after socket for options like `SO_REUSEADDR`. This will save you headaches when restarting the server frequently during development.

* Use `getsockname` if you ever bind to ephemeral ports or want to log "Server is listening on port X".

* `getprotobyname` you can mention as a way to get protocol numbers but also note that for "tcp" it’s typically not needed to call because we know the number or use 0.

* These utilities often interplay: e.g., `getaddrinfo` returns a protocol number and socktype for each address, which is essentially doing what `getprotobyname` and manual filling would do under the hood if you used older `gethostbyname`.

* `errno` and `gai_strerror`: `getaddrinfo` does not use `errno` for its errors; it returns an `int` and you use `gai_strerror(int)` to get a message. This is a bit different from most other calls.

Now we've covered the categories. Finally:

---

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