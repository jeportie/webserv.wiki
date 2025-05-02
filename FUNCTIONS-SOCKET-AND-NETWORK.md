# Socket and Network Functions

This section covers functions that create and manage network sockets – the endpoints for communication between a server and clients. You can think of a socket like a **telephone line** or a **mailbox**: it provides a way to send and receive data between two parties over a network.

## socket()

The `socket()` function creates a new socket (communication endpoint). It’s like installing a new telephone line or putting a mailbox on your house – you’re creating a communication endpoint but not yet assigning a number/address to it. In code, `socket()` returns a file descriptor (an integer) that represents this new network socket.

* **Purpose:** Creates a socket, specifying the communication domain and protocol. For an internet socket (IPv4), you’ll typically use the domain `AF_INET` (or `AF_INET6` for IPv6) and `SOCK_STREAM` for a TCP stream socket.
* **Analogy:** Think of `socket()` as buying a phone. You have the phone (socket file descriptor), but it doesn’t have a phone number (IP/port) until you bind it.
* **Mnemonic:** *“Create the communication socket.”* The name itself is a reminder – *socket = endpoint*.
* **Common parameters:**

  * **Domain:** `AF_INET` (IPv4), `AF_INET6` (IPv6), etc. (Webserv will usually use `AF_INET` for IPv4 or `AF_INET6` for IPv6).
  * **Type:** `SOCK_STREAM` (reliable TCP byte stream) or `SOCK_DGRAM` (UDP datagrams). For an HTTP server, use `SOCK_STREAM` (TCP).
  * **Protocol:** Usually `0` (auto-select the default protocol for the given domain/type; e.g. TCP for `AF_INET`+`SOCK_STREAM`). Alternatively, you can use constants like `IPPROTO_TCP` (for TCP) obtained via `getprotobyname("tcp")` (see **Address and Protocol Utilities**).
* **Return value:** On success, returns a new socket file descriptor (non-negative int). On error, returns `-1` and sets `errno` to indicate the error (e.g., `EMFILE` if too many descriptors open).

**Example (creating a TCP IPv4 socket):**

```c
#include <sys/socket.h>    // For socket()
#include <netinet/in.h>    // For AF_INET, SOCK_STREAM, IPPROTO_TCP
#include <stdio.h>         // For perror()
#include <stdlib.h>        // For exit()

int main() {
    // Create an IPv4 TCP socket
    int server_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (server_fd == -1) {
        perror("socket failed");
        exit(EXIT_FAILURE);
    }
    printf("Socket created! fd = %d\n", server_fd);
    // ... (we will bind and listen on this socket next)
}
```

**Flags and Options:** `socket()` itself doesn’t take flag constants like open() does, but the combination of domain and type implicitly chooses protocols. For most use-cases in Webserv:

* Use `AF_INET` or `AF_INET6` (or `AF_UNSPEC` with `getaddrinfo()` to handle both).
* Use `SOCK_STREAM` for TCP. (HTTP runs over TCP, a reliable stream.)
* Protocol can be `0` (the system picks the appropriate protocol for the given type, which will be TCP for `SOCK_STREAM` in the Internet domain).

After creating a socket, you might want to tweak it with `setsockopt()` (see **Address and Protocol Utilities** section) before binding. For example, enabling `SO_REUSEADDR` on a socket (to allow quick reuse of the address) is common **right after** `socket()` and **before** `bind()`.

## bind()

The `bind()` function assigns an address to a socket. This is like registering your phone with a phone number or putting your house’s address on your mailbox. By binding, you tell the socket *“listen on this specific IP address and port number.”* On the server side, `bind()` is used to set the **local** address (IP and port) on which the server will accept connections.

* **Purpose:** Tie a socket to a specific local address (IP) and port, so that other devices know how to reach it. Without `bind()`, your socket doesn’t have a known address/port to accept connections.
* **Analogy:** *Binding* is like **tacking your name and address onto your mailbox**, so the mailman knows where to deliver letters. For a server, `bind()` assigns a port number (like a mailbox number) and an IP (like a street address) to your socket.
* **Usage:** You provide `bind()` with:

  * The socket file descriptor from `socket()`.
  * A pointer to a structure (e.g. `struct sockaddr_in` for IPv4) that specifies the address and port.
  * The size of that address structure.
* **Important details:**

  * You often fill a `sockaddr_in` for IPv4. Set `sin_family = AF_INET`, set `sin_port` using `htons(port_number)` (which converts the port to **network byte order**), and set `sin_addr.s_addr` to an IP (in network byte order). A common choice is `INADDR_ANY` (converted with `htonl`) to bind to all local interfaces (all IPs on the machine). `INADDR_ANY` basically says “listen on all available network interfaces” (commonly `0.0.0.0` for IPv4).
  * Use `htons()` for port and `htonl()` for IPv4 addresses if needed, because network protocols use big-endian byte order. Mnemonic: **h**ost to **n**etwork short/long (htons for 16-bit short, htonl for 32-bit long).
  * If `bind()` fails with `EADDRINUSE`, it means the address/port is already in use (perhaps another instance of your server recently ran). This is where you’d use `setsockopt(..., SO_REUSEADDR, ...)` **before** bind to allow reuse of the port immediately after a previous socket closed.

**Example (binding socket to port 8080 on all local IPs):**

```c
#include <arpa/inet.h>     // For htons(), htonl(), sockaddr_in
#include <string.h>        // For memset()
...
    int port = 8080;
    struct sockaddr_in server_addr;
    memset(&server_addr, 0, sizeof(server_addr));       // zero out the struct
    server_addr.sin_family = AF_INET;                   // IPv4 family
    server_addr.sin_port = htons(port);                 // convert port to network byte order
    server_addr.sin_addr.s_addr = htonl(INADDR_ANY);    // 0.0.0.0 (all addresses)

    if (bind(server_fd, (struct sockaddr*)&server_addr, sizeof(server_addr)) < 0) {
        perror("bind failed");
        exit(EXIT_FAILURE);
    }
    printf("Socket bound to port %d\n", port);
```

* **Flags/Options:** `bind()` itself doesn’t have flag parameters, but the address struct has to be set up correctly. Key constants:

  * `AF_INET`, `AF_INET6` – Address family in the `sockaddr`.
  * `INADDR_ANY` – Bind to all interfaces (instead of a specific IP).
  * Use `htons()` for port and `htonl()` for any IPv4 address (like `INADDR_ANY` or a specific IP parsed via `inet_aton` or `inet_pton`).
  * If binding an IPv6 socket, use `struct sockaddr_in6` and `in6addr_any` for the address.

## listen()

After binding, a server socket needs to `listen()` for incoming connections. This call marks the socket as a **passive socket**, meaning it will be used to accept incoming client connections rather than initiate a connection itself. If `socket()` is like buying a phone and `bind()` is like getting a phone number, then `listen()` is like **turning the ringer on and waiting for calls**. It tells the system, “I’m ready to accept connections on this socket.”

* **Purpose:** Put the socket into listening mode, and specify the **backlog** – the number of incoming connections that can be queued waiting for acceptance.
* **Analogy:** Imagine a shop that has opened its doors: `listen()` is like opening the door and allowing customers to line up in the lobby. The **backlog** is the size of the waiting room – how many customers can wait at once. If the room (queue) is full and more clients come, new connection attempts may be refused until there’s space.
* **Usage:** Call `listen(server_fd, backlog)`. The `backlog` is an integer for the max queue length for pending connections. A typical backlog might be 5 or 10, or you can use the constant `SOMAXCONN` to ask for the maximum allowed by the system.
* **What happens:** The system will start queueing connection requests on that socket. You still need to call `accept()` to actually accept each connection from the queue.
* **Return value:** Returns 0 on success, -1 on error (e.g., if the socket wasn’t bound or is already connected, or if backlog is invalid).

**Example:**

```c
int backlog = 10;  // allow up to 10 pending connections
if (listen(server_fd, backlog) < 0) {
    perror("listen failed");
    exit(EXIT_FAILURE);
}
printf("Listening on port %d (backlog %d)...\n", port, backlog);
```

* **Backlog:** This defines the length of the queue for pending connections. If more clients try to connect than the backlog size, new connections may be refused (or ignored) until you `accept()` some of the pending ones. Note that the backlog is not a strict maximum of simultaneous connections; it’s just how many connection *requests* can wait to be accepted. After you accept one, a new connection can take its place in the queue.
* **Tip:** Always call `listen()` after a successful `bind()` on a socket that will accept connections. If you forget `listen()`, your `accept()` calls will not work properly.

## accept()

The `accept()` function is used by a server to accept an incoming connection from a client. After you’ve started listening with `listen()`, calling `accept()` will return a new socket file descriptor for an actual connection with a client. It’s as if your telephone (the listening socket) is ringing and you pick it up to answer – `accept()` is answering the call and creating a new conversation line just for that call, while the original phone line (listening socket) stays ready to accept other calls.

* **Purpose:** Accept one pending connection from the queue of connections (from `listen()` backlog). It returns a **new socket descriptor** that represents the connection with that specific client.
* **Analogy:** If `listen()` opened the shop’s front door, `accept()` is like **greeting a specific customer** and bringing them to a service counter. Now you have a private interaction with that customer. Similarly, `accept()` gives you a new socket that you use to communicate with that one client. The original socket remains open to keep the shop door open for more customers.
* **Usage:** `int client_fd = accept(server_fd, (struct sockaddr*)&client_addr, &addr_len);`

  * The first argument is the listening socket file descriptor.
  * The second argument is a pointer to a `sockaddr` structure (like `sockaddr_in`) that will be filled with the client’s address (IP and port). You can pass `NULL` if you don’t need the client’s address info.
  * The third argument is a pointer to a socklen\_t variable that initially contains the size of the client address structure, and will be updated with the actual length of the client address. (You can pass `NULL` for the second and third arguments if you don’t care about the client’s address.)
* **Blocking behavior:** By default, `accept()` will block (wait) if there are no incoming connections yet. It will sleep until a client connects. In a non-blocking server (Webserv is typically non-blocking), you would set the listening socket to non-blocking mode (using `fcntl()`, see **Error Handling and Misc**) or use an event mechanism (poll/epoll) to know when a connection is ready, so that `accept()` won’t block your whole program.
* **Return value:** On success, returns a new socket descriptor for the client connection. On error, returns `-1` and sets `errno`. Common errors: `EAGAIN/EWOULDBLOCK` if the socket is non-blocking and no connection is present, or `ECONNABORTED` if a connection was abandoned before accept.

**Example (accepting a client):**

```c
struct sockaddr_in client_addr;
socklen_t client_len = sizeof(client_addr);
int client_fd = accept(server_fd, (struct sockaddr*)&client_addr, &client_len);
if (client_fd < 0) {
    perror("accept failed");
} else {
    printf("Accepted a client! fd = %d\n", client_fd);
    // Now you can send/recv on client_fd
}
```

Often, you’ll call `accept()` inside a loop (especially if using blocking calls) to continually accept multiple clients. In a non-blocking or event-driven server, you call `accept()` when your polling mechanism (select/poll/epoll) indicates the server socket is ready for reading (meaning a new connection is waiting).

* **Cross-reference:** Remember, before you can `accept()`, you must have a socket created with `socket()`, bound to an address with `bind()`, and listening with `listen()`. If you skip any of those steps, `accept()` won’t work. (See **socket()**, **bind()**, and **listen()** above for those steps.)
* **Client address:** The `client_addr` filled by `accept()` will contain the remote client’s IP and port (if you provided a buffer for it). You could use `inet_ntoa(client_addr.sin_addr)` and `ntohs(client_addr.sin_port)` to print the client’s IP and port, for instance. This is useful for logging connections.

## connect()

The `connect()` function is used by a client to establish a connection to a listening server. While a server uses `accept()` to accept incoming calls, a client uses `connect()` to dial out. If we continue the telephone analogy: if the server’s socket is a phone waiting for calls, `connect()` is the client **dialing the server’s number** to start a conversation.

* **Purpose:** Initiate a connection from a socket (typically a client socket) to a server’s address (IP and port).
* **Usage:** Usually, you create a socket with `socket()`, then call `connect(fd, server_addr, addrlen)`.

  * `server_addr` is a pointer to a `sockaddr` (like `sockaddr_in`) that holds the server’s IP and port you want to connect to.
  * `addrlen` is the size of that address structure.
* **Analogy:** `connect()` is **knocking on the door** or **dialing the phone number**. If the server is listening, the knock will be answered (server’s `accept()` will return). If no one is listening at that address, `connect()` will fail (like a call that doesn’t go through).
* **Behavior:** In a blocking socket, `connect()` will block until the connection is established or fails (which could take a few seconds if the server is unreachable or not responding). If the socket is non-blocking, `connect()` returns immediately with -1 and errno = `EINPROGRESS` to indicate the connection is in progress; you’d then use `poll`/`select` to wait for it to complete.
* **Return value:** Returns 0 on successful connection (the socket is now connected to the server). Returns -1 on error (for example, `ECONNREFUSED` if the server is not accepting connections at that address/port, or `ETIMEDOUT` if it couldn’t connect in time).

**Example (client connecting to a server):**

```c
int client_fd = socket(AF_INET, SOCK_STREAM, 0);
// ... (error check omitted for brevity, and possibly setsockopt if needed)
struct sockaddr_in serv_addr;
memset(&serv_addr, 0, sizeof(serv_addr));
serv_addr.sin_family = AF_INET;
serv_addr.sin_port = htons(8080);
// Convert server IP string to binary form:
inet_pton(AF_INET, "127.0.0.1", &serv_addr.sin_addr);  // connecting to localhost

if (connect(client_fd, (struct sockaddr*)&serv_addr, sizeof(serv_addr)) < 0) {
    perror("connect failed");
    exit(EXIT_FAILURE);
}
printf("Connected to server!\n");
// Now client_fd can be used with send()/recv()
```

* **Note:** In the above snippet, we used `inet_pton` to convert an IP address string to the numeric form required in `sockaddr_in`. The server must already be listening on 127.0.0.1:8080 for this to succeed.
* **Typical use in Webserv:** Webserv itself is a server, so it mainly uses `accept()`. You might use `connect()` if your webserver acted as a client to another service (for example, if implementing a proxy or connecting to an upstream server), but for a basic HTTP server project, `connect()` is primarily something the clients (like browsers or `curl`) do.

## send()

The `send()` function sends data over a connected socket. It’s basically the socket-specific version of `write()`. You can think of `send()` as **putting a letter into the mail slot** or **speaking into the telephone** – you are sending data out through the connection. On the other end, the receiver would use `recv()` (or `read()`) to get the data.

* **Purpose:** Transmit a sequence of bytes to the peer on a connected socket. It is used after a connection is established (after `connect()` on a client, or after `accept()` on a server).
* **Usage:** `ssize_t sent_bytes = send(socket_fd, buffer, length, flags);`

  * `socket_fd` is a connected socket descriptor.
  * `buffer` is a pointer to the data you want to send.
  * `length` is the number of bytes to send.
  * `flags` is usually 0 for normal operation. (Flags like `MSG_NOSIGNAL` can be used on some systems to prevent sending a SIGPIPE if the connection is broken; by default, writing to a closed socket can raise SIGPIPE. Webserv often disables SIGPIPE globally using `signal(SIGPIPE, SIG_IGN)` or uses `MSG_NOSIGNAL` on Linux to avoid crashes when a client disconnects unexpectedly.)
* **Return value:** Returns the number of bytes actually sent. It can be less than the requested length (especially if using non-blocking sockets or if a signal interrupts the call), so you might need to call `send()` again for the remaining data. On error, returns -1 and sets `errno`. If the connection is broken or closed by the peer, `send()` may return -1 with errno set to `EPIPE` (and might trigger a SIGPIPE signal if not suppressed).
* **Analogy:** If the socket is like a two-way pipe, `send()` is **pouring data into the pipe** from your end. The data will eventually flow out at the receiver’s end for them to collect.
* **Common errors:** `EAGAIN` or `EWOULDBLOCK` if the socket is non-blocking and the send would block (socket send buffer is full) – in this case you’d try again later once the socket is writable (often detected via `poll`/`select`). `ECONNRESET` if the connection was reset by the peer. `EPIPE` if you try to send on a connection that has been closed from the other side (and SIGPIPE is ignored or handled).

**Example (sending a simple message to a client):**

```c
const char *msg = "Hello, client!\n";
size_t msg_len = strlen(msg);
ssize_t bytes_sent = send(client_fd, msg, msg_len, 0);
if (bytes_sent == -1) {
    perror("send failed");
} else {
    printf("Sent %zd bytes to the client\n", bytes_sent);
}
```

In the context of a web server, after accepting a client you would use `recv()` to get an HTTP request and then `send()` to send back an HTTP response (headers and body). Remember that `send()` does not guarantee sending all bytes in one call, especially if the data is large or the socket is non-blocking, so you may need to loop to send remaining data.

* **Tip:** `send()` vs `write()`: For a TCP socket, `send(fd, buf, len, 0)` is equivalent to `write(fd, buf, len)`. You can use either. `send()` provides the extra flags parameter, which is rarely needed for basic usage (except possibly `MSG_NOSIGNAL`). In Webserv, you might see `send()` used for clarity that it’s a network operation, but `write()` would work too on the socket fd.

## recv()

The `recv()` function receives data from a connected socket. It’s the counterpart to `send()`, analogous to `read()`, but for network sockets specifically (again with an option for flags). You can think of `recv()` as **taking a letter out of your mailbox** or **listening on the phone** to hear what the other side sent.

* **Purpose:** Read incoming data from a socket. This call will retrieve bytes that a remote peer has sent (using `send()` or equivalent).
* **Usage:** `ssize_t bytes_received = recv(socket_fd, buffer, length, flags);`

  * `socket_fd` is the connected socket from which you want to receive data.
  * `buffer` is where the incoming data will be stored.
  * `length` is the maximum number of bytes to read into the buffer.
  * `flags` can usually be 0. (`MSG_PEEK` is a flag to peek at incoming data without consuming it, which is advanced usage; `MSG_DONTWAIT` to make it non-blocking if you didn’t set the socket non-blocking; in practice, Webserv might set the socket to non-blocking with `fcntl` rather than using this flag each call.)
* **Return value:** Returns the number of bytes actually received. If the return is 0, that means the connection was gracefully closed by the peer (end-of-file condition – e.g., the client closed the connection, so there’s no more data). If -1, an error occurred (check `errno`). On a non-blocking socket, `-1` with `errno == EAGAIN` or `EWOULDBLOCK` means there was no data available right now.
* **Analogy:** If the network socket is like a **pipe carrying messages**, `recv()` is like **putting your hand out to catch incoming water** or **listening on the phone for someone speaking**. If there’s no water coming (no data yet), in blocking mode you’ll wait. In non-blocking mode, you’ll just get nothing and move on.
* **Important:** You should check the return value carefully:

  * If > 0, you got that many bytes of data in your buffer.
  * If == 0, the other side closed the connection (you’ll typically stop reading and close the socket on your end too).
  * If == -1, an error occurred. If it’s `EAGAIN/EWOULDBLOCK`, that’s not a fatal error, it just means no data now (try again later when socket is ready).
* **Reading in loops:** It’s common to call `recv()` in a loop if you expect more data than your buffer can hold at once, or to keep reading until the connection closes. For example, reading an HTTP request, you might loop until you’ve received the full request (detected by "\r\n\r\n" end-of-headers, or Content-Length, etc.).

**Example (receiving data from a client):**

```c
char buffer[1024];
ssize_t bytes_read = recv(client_fd, buffer, sizeof(buffer)-1, 0);
if (bytes_read == -1) {
    perror("recv failed");
} else if (bytes_read == 0) {
    printf("Client closed the connection.\n");
} else {
    buffer[bytes_read] = '\0';  // null-terminate the received data
    printf("Received %zd bytes: \"%s\"\n", bytes_read, buffer);
}
```

In this snippet, we leave one byte at the end of the buffer for `'\0'` termination, which is useful if we expect text data and want to treat it as a C-string.

* **Note:** Just as `send()` is analogous to `write()`, `recv()` is analogous to `read()`. You could use `read(client_fd, buf, size)` on a socket and it behaves the same as `recv(..., 0)`.
* **Tip:** If using `recv()` on a TCP socket, you might not get all data in one go even if the sender sent it in one call. TCP is a stream protocol, so data can be fragmented. For example, if the client sends 1000 bytes, you might `recv()` 500 then another 500, or the entire 1000, depending on timing and buffer sizes. Be prepared to handle partial data and assemble complete messages (especially for protocols like HTTP where one request can span multiple packets).

---

**Putting it all together (simple server example):** After using `socket()`, `bind()`, and `listen()`, a typical server loop would use `accept()` to get a `client_fd`, then use `recv()` and `send()` on that `client_fd` to communicate. For instance, a very simple echo server might do:

```c
int server_fd = socket(AF_INET, SOCK_STREAM, 0);
// (error checks, setsockopt SO_REUSEADDR, bind, listen omitted for brevity)

for (;;) {
    int client_fd = accept(server_fd, NULL, NULL);
    if (client_fd < 0) {
        perror("accept");
        continue;
    }
    char buf[512];
    ssize_t n = recv(client_fd, buf, sizeof(buf), 0);
    if (n > 0) {
        // Echo back the received data
        send(client_fd, buf, n, 0);
    }
    close(client_fd); // Close the connection with this client
}
```

This is a blocking example – one client at a time. In Webserv, you’ll likely use non-blocking sockets and polling (as discussed in **Polling and Event Handling**) to handle multiple clients concurrently without threads.

Cross-references:

* You might see `read()`/`write()` used interchangeably with `recv()`/`send()` on sockets. They are effectively the same when no flags are needed.
* Use `close()` (see **File and Directory Handling**) to close sockets when done. Closing a socket will free its file descriptor and also initiate a TCP connection teardown (FIN packet). Always close your client sockets after done, and eventually the listening socket when shutting down the server.
* If writing to a socket that’s closed by the peer, the program can receive a SIGPIPE signal. To prevent your server from crashing on that, either handle or ignore SIGPIPE (see **signal()** in Error Handling), or use the flag `MSG_NOSIGNAL` with send (on Linux) to prevent the signal.
* For handling multiple simultaneous connections without blocking, see **select()**, **poll()**, **epoll()**, etc. in the Polling and Event Handling section.

---

