# Remote Access Capabilities

Rizin can be run locally, or it can be started as a server process which is controlled by a local rizin process.
This is possible because everything uses Rizin's IO subsystem which abstracts access to system(), cmd() and all
basic IO operations so to work over a network.

Help for commands useful for remote access to rizin:

```
[0x00000000]> R?
Usage: R[?]   # Connect with other instances of rizin
| R [[<fd>] <cmd>]        # List all open connections / Exec <cmd> at remote <fd>
| R< [<fd> <cmd>]         # Send output of local <cmd> to remote <fd>
| R! <cmd>                # Run command via rz_io_system
| R+ <[proto://]host:port> # Connect to remote host:port
| R- [<fd>]               # remove all hosts or host 'fd'
| R= <fd>                 # Open remote session with host 'fd', 'q' to quit
| R!= <fd>=0              # Enable remote cmd mode, sending commands to remote <fd> server
| R=!                     # Disable remote cmd mode
| Rg[!]                   # Start the gdbserver
| Rh[*?]                  # HTTP webserver commands.
| Rt <[host:]port> [<cmd>] # Start the tcp server
```

You can learn rizin remote capabilities by displaying the list of supported IO plugins: `rizin -L`.

A little example should make this clearer. A typical remote session might look like this:

At the remote host1 start the HTTP server (`Rh`, listening on `http.bind`:`http.port`, which are `localhost` and `9090`
by default):

```
$ rizin -e http.bind=0.0.0.0 -e http.port=1234 -c Rh /bin/ls
```

At the remote host2:

```
$ rizin -e http.bind=0.0.0.0 -e http.port=1234 -c Rh /bin/ls
```

> The HTTP server runs every command it receives and has no authentication unless `http.auth` is enabled.
> Do not expose it to networks you do not trust.

At localhost:

```
$ rizin =
```

Add hosts (`R+` accepts the `http://`, `tcp://`, `udp://` and `unix://` protocols, `http://` is the default):

```
[0x00000000]> R+ http://<host1>:1234/cmd/
[0x00000000]> R+ http://<host2>:1234/cmd/
[0x00000000]> R
0 fd:<fd> http://<host1>:1234/cmd/
1 fd:<fd> http://<host2>:1234/cmd/
```

To execute commands on host1:

```
[0x00000000]> R 0 px
[0x00000000]> R s 0x666
```

To open a session with host2:

```
[0x00000000]> R= 1
[http://:/]> pi 1
...
[http://:/]> q
```

To remove hosts (and close connections):

```
[0x00000000]> R-
```

The same can be done from the command line: `rizin -C <host>:<port>` is an alias for `-cR+http://<host>:<port>/cmd/`
and runs every command on the remote host (`R!= 0`), while `rizin -=` enables the remote command mode (`R!=`) from the start.

A simpler server is the TCP command server (`Rt <port>`): it waits for a connection, reads one command
terminated by a newline, sends the output back and closes the connection. `Rt` also works as a client:

```
$ rizin -c 'Rt 1234' /bin/ls
```

```
[0x00000000]> Rt <host>:1234 "px 16"
```

::: {.callout-warning}
`tcp.islocal` defaults to `false`, so `Rt <port>` binds every network interface (`INADDR_ANY`) and runs
whatever command a client sends, without any authentication. Use `e tcp.islocal=true` before `Rt` to bind
only the loopback interface.
:::

You can also redirect rizin output to a TCP or UDP server (such as `nc -l`). First, Add the server with `R+ tcp://` or
`R+ udp://`, then you can redirect the output of a command to be sent to the server:

```
[0x00000000]> R+ tcp://<host>:<port>/
[0x00000000]> R
0 fd:5 tcp://<host>:<port>/
[0x00000000]> R<5 cmd...
```

The `R<` command will send the output from the execution of `cmd` to the remote connection whose `fd` is N
(or the last one used if no id specified).
