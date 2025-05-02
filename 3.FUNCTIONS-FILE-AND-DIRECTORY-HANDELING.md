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