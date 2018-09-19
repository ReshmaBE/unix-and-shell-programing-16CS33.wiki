user command: nc.openbsd


options:


1. I


2. i


3. k

4. l


5. n

options description:


1. I :length
          Specifies the size of the TCP receive buffer.


2. i :interval
             Specifies a delay time interval between lines of text sent and
             received.  Also causes a delay time between connections to multiple
             ports.


3. k :Forces nc to stay listening for another connection after its
             current connection is completed.  It is an error to use this option
             without the -l option.


4. l :Used to specify that nc should listen for an incoming connection
             rather than initiate a connection to a remote host.  It is an error
             to use this option in conjunction with the -p, -s, or -z options.
             Additionally, any timeouts specified with the -w option are
             ignored.


5. n :Do not do any DNS or service lookups on any specified addresses,
             hostnames or ports.

![](https://github.com/ReshmaBE/unix-and-shell-programing-16CS33/blob/master/Screenshot%20(22).png) 


output description:


     The nc (or netcat) utility is used for just about anything under the sun
     involving TCP, UDP, or UNIX-domain sockets.  It can open TCP connections,
     send UDP packets, listen on arbitrary TCP and UDP ports, do port scanning,
     and deal with both IPv4 and IPv6.  Unlike telnet(1), nc scripts nicely, and
     separates error messages onto standard error instead of sending them to
     standard output, as telnet(1) does with some.
