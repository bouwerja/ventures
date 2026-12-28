# Reflection and Metaprogramming

### Reflection
The ability of a program to introspect and analyse its structure during run-time.
Use the reflect package in Golang's standard library.

```go
import "reflect"

reflect.ValueOf(x interface{})
relect.TypeOf(x interface{})
refect.Kind() // int32, int64, string, complex64
```

`NumField()` returns the number of fields in a struct.
`Field()` allows us to access each field in the struct.

### Metaprogramming
Write programs that can generate, inspect, or modify other Go code during the compilation or runtime phase.

`go generate`

### Unsafe Package
A package and set of operations that allow you to bypass the type safety and memory safety.
