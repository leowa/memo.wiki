

***
### [fluent-logger-golang](https://github.com/fluent/fluent-logger-golang/)

**This project is thoroughly tested.**

- Naming convention for test case: *Test_New_itShouldUseUnixDomainSocketIfUnixSocketSpecified* or just use feature name like *Test_MarshalAsJSON*
- Create a complex struct object with a sinTTgle *Config* argument like this:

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

- Use reflect.DeepEqual to check equality: `reflect.DeepEqual(expect, got) `
- Refer to test case * TestAsyncConnect* on how to wait for async result or timeout using **chan** and **select**
- Define array of unnamed struct:

```go
var testData = []struct {
		in  map[string]string
		out string
	}{
		{
			map[string]string{"foo": "bar"},
			"[\"tag_name\",1482493046,{\"foo\":\"bar\"},null]",
		},
		{
			map[string]string{"fuga": "bar", "hoge": "fuga"},
			"[\"tag_name\",1482493046,{\"fuga\":\"bar\",\"hoge\":\"fuga\"},null]",
		},
	}
```

- Refer to test case * Benchmark_PostWithShortMessage * for an example on writing benchmark test case:

```go
func Benchmark_PostWithShortMessage(b *testing.B) {
	b.StopTimer()
	f, err := New(Config{})
	if err != nil {
		panic(err)
	}

	b.StartTimer()
	data := map[string]string{"message": "Hello World"}
	for i := 0; i < b.N; i++ {
		if err := f.Post("tag", data); err != nil {
			panic(err)
		}
	}
}
```

- Learn a bit about golang *reflect*: how to get underline type for an interface object, and how to get tags from a struct field

```go
	msg := reflect.ValueOf(message)
	msgtype := msg.Type()

	if msgtype.Kind() == reflect.Struct {
		// message should be tagged by "codec" or "msg"
		kv := make(map[string]interface{})
		fields := msgtype.NumField()
		for i := 0; i < fields; i++ {
			field := msgtype.Field(i)
			name := field.Name
                        // here is the code to get some named tag
			if n1 := field.Tag.Get("msg"); n1 != "" {
				name = n1
			} else if n2 := field.Tag.Get("codec"); n2 != "" {
				name = n2
			}
			kv[name] = msg.FieldByIndex(field.Index).Interface()
		}
		return f.EncodeAndPostData(tag, tm, kv)
	}

```

- Advanced struct formatting such as *%+v*, *%#v*, refer to [string formatting](https://gobyexample.com/string-formatting) for detail.
- Some *select* syntax I don't understand at the moment. It is explained in [A Tour of Go](https://tour.golang.org/concurrency/6)
> The default case in a select is run if no other case is ready.

```go
	select {
	case f.pending <- data:
	default:
		return fmt.Errorf("fluent#appendBuffer: Buffer full, limit %v", f.Config.BufferLimit)
	}
```
