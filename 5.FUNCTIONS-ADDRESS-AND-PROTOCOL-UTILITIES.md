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