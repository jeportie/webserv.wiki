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