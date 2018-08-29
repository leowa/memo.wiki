

***
### [fluent-logger-golang](https://github.com/fluent/fluent-logger-golang/)

**This project is thoroughly tested.**

- Naming convention for test case: *Test_New_itShouldUseUnixDomainSocketIfUnixSocketSpecified*
- Create a complex struct object with a single *Config* argument like this:

```go
New(Config{
    FluentNetwork:    network,
    FluentSocketPath: socketFile})
```
- Create a http server in golang with just few line of code using go routine:

```go
	listener, err := net.Listen("tcp", "0.0.0.0:6666")
	if err != nil {
		println("error listening:", err.Error())
	}
	go func() {
		for {
			conn, err := listener.Accept()
			if err != nil {
				println("Error accept:", err.Error())
				return
			}
			go EchoFunc(conn)
		}
	}()
```
- It is OK to replace internal member in unit-test for mocking like this (Conn is like mock object):

```go     
        // in Test_send_WritePendingToConn
	f, _ := New(Config{Async: true})
	conn := &Conn{}
	f.conn = conn
```
