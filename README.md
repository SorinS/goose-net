# net

TCP client sockets for the Goose language, after the client half of Go's
net package: a connection with a deadline on connecting, reads and
writes with timeouts, and a check whether an idle connection has been
closed. POSIX (macOS, Linux) and Windows (Winsock). It is what
[http](https://github.com/SorinS/httpgoose)'s client connects with.

```goose
import net from "SorinS/netgoose@v0.7.0";

let fd = net::dial("example.com", 80, 5000);
if fd < 0 { ... }                     // one of net::ERR_*
net::write(fd, req, 5000);
let n = net::read(fd, buf, 5000);     // > 0 bytes, 0 at the end, < 0 error
net::close(fd);
```

A connection is an i64, the socket. Every result >= 0 is a success; a
negative one is one of the `ERR_*` constants in net.goose, which also
documents each function. A timeout of 0 (or less) means none.

The C is `src/net.c`, named by the sidecar `net.build` and compiled
only into programs that call it. The package needs no other.

## Tests

```bash
python3 scripts/net_check.py   # src/net.c without Goose, against servers on 127.0.0.1
```

It compiles `test/native/net_drive.c` with `src/net.c` (cc, or `$CC`).

This repository is gslib's `net` on its own, kept in step with gslib
(github.com/SorinS/gslib) by its `scripts/split.py`.
