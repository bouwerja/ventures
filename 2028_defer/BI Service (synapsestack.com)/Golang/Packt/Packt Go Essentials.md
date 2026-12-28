Course Resources:
[https://github.com/PacktPublishing/Go-Essentials-A-Practical-Guide-to-Concurrency-gRPC-and-More](https://github.com/PacktPublishing/Go-Essentials-A-Practical-Guide-to-Concurrency-gRPC-and-More)

# Fundamentals of Go

## Pointers

```go

func Add(x *int, y *int) int {
	*x = 0
	return *x + *y
}

func main() {
	val1 := 2
	val2 := 4
	answer := Add(&val1, &val2) // This function will modify the value of x
	fmt.Println(answer) // The return value would be 4
}
```

## Modules

`go mod init example.com/course` in the home directory.

```go
// File in course/greeting

package greeting

import "fmt"

func Greet() {
	fmt.Println("Hello !")
}
```

```go
package main

import gr "example.com/course/greeting"

func main() {
	gr.Greet() // This will print out Hello !
}
```

## Maps

```go
package main

import "fmt"

func LearnMaps() {
	mappy := make(map[int]string) // int is the key, string is the value
	mappy[5] = "five"
	mappy[1] = "one"
	
	maps := make(map[string]int){"one": 1, "five": 5}
	
	var ok bool
	maps["two"] = 0
	_, ok = maps["two"]
	fmt.Println(ok) // True because the key is present in the map
	
	delete(maps, "two")
	_, ok = maps["two"]
	fmt.Println(ok) // False because the key is not present in the map
	
	fmt.Println(mappy)
}

func main() {
	LeanMaps() //return: map[1 : "one" 5 : "five"]
}
```

## Struct & Methods

```go
type Person struct { // This is essentially creating your own data type
	age int
	name string
}

func (p *person) showUsername() { // Getter method
	// Even if no values are modify convention is to still pass a pointer
	fmt.Println(user.name)
}

func (p *person) changeUser() { // Setter method
	p.age = 35 
	p.name = "Steve"
	// The values of person can be modified because we pass them as pointers
	
	fmt.Println(*p)
}

func main() {
	var user Person = Person{30, "Bob"}
	
	showUsername(user) // {30, "Bob"}
	
	changeUser(user) // {35, "Steve"}
}
```

## Errors
```go
func main() {
	doSomething()
	
	fmt.Println("More Code") // This will run with recover
}

func doSomething() {
	defer func () {
		recover() // Finish execution without recover
		// Doesn't stop execution
	}
	fmt.Println("1")
	panic(doSomething)
	fmt.Println("2") // No code after panic is executed
	// Even with recover no code is ran after panic
}
```

## Goroutines and Channles

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func printOne(wg *sync.WaitGroup) {
	defer wg.Done()
	
	for i := 0; i<50; i++ {
		fmt.Println("1")
		time.Sleep(10 * time.Millisecond) // Simulation of running tasks
	}
}

func printTwo(wg *sync.WaitGroup) {
	defer wg.Done()
	
	for i := 0; i<50; i++ {
		fmt.Println("2")
		time.Sleep(10 * time.Millisecond) // Simulation of running tasks
	}
}

func sum(numbers []int, resultChan chan <- int, wg *sync.WaitGroup) {
	defer wg.Done()
	
	sum := 0
	for _, num := range numbers {
		sum += num
	}
	
	resultChan <- sum
}

func main() {
	var wg sync.WaitGroup
	
	resultChan := make(chan int)
	numbers := []int{1, 2, 3, 4,5 ,6}
	
	numGoRoutines := 4
	
	sliceSize := len(numbers) / numGoRoutines
	
	for i := 0; i < numGoRoutines; i++ {
		startIdx := i * sliceSize
		endIdx := (i + 1) * sliceSize
		
		if i == numGoRoutines-1 {
			endIdx = len(numbers)
		}
		
		wg.Add(1)
		go sum(numbers[startIdx:endIdx], resultChan, &wg)
	}
	
	var collectWg sunc.WaitGroup
	collectWg.Add(1)
	
	go func (){
		defer collectWg.Done()
		totalSum := 0
		
		for i:=0; i<numGoRoutines; i++ {
			partialSum := <- resultChan
			totalSum += partialSum
		}
	}
	
	fmt.Printf("Sum of numbers %d\n", totalSum)
	

	
	wg.Add(2)
	go printOne(&wg) 
	go printTwo(&wg)
	// Can't use return functions
	
	wg.Wait()
	
	close(resultChan)
	collectWg.Wait()
}
```

**Concurrency in Go**
- **Goroutines**: Functions that run concurrently, initiated with the `go` keyword. They are lightweight compared to threads and allow for efficient task management.
- **Example**:
```go
go printOne(&wg)
go printTwo(&wg)
```

**Channels for Communication**
- **Channels**: Used to send values between goroutines, ensuring that the sending goroutine has sent the value before the receiving goroutine uses it.
- **Example**:
```go
resultChan := make(chan int)
go sum(numbers, resultChan)
totalSum := <- resultChan
```    

**Synchronization with Wait Groups**
- **Wait Groups**: A synchronization primitive that waits for a collection of goroutines to finish executing.
- **Example**:
```go
var wg sync.WaitGroup

wg.Add(2) // Number of goroutines to wait for
wg.Done() // Call this when a goroutine finishes
wg.Wait() // Wait for all goroutines to finish
```

## Mutexes
Mutex => Mutual Exclusion.
Used to lock read and write to shared data to prevent data races.

```go
package main

import "sync"

func increment(counter *int, mu *sync.Mutex) {
	mu.Lock()
	defer mu.Unlock()
	// Without the lock you would get inaccurate results
	// Two routines would end up trying to change the value at the same time
	// One of the routines would fail to change the value
	// and it would not get incremented
	
	*counter++
}

func main() {
	numGoRoutines := 1000
	var wg sync.WaitGroup
	var counter int
	var mu sync.Mutex
	
	for i := 0; i < numGoRoutines; i++ {
		wg.Add(1)
		go func(){
			defer wg.Done()
			increment(&counter, &mu)
		}()
	}
	
	wg.Wait()
	fmt.Printf("Final counter value: %d\n", counter)
}
```

## Testing

Use this package with `go test`

```go
//main_test.go
package main

import "testing"

func TestSum(t *testing.T) {
	result := Sum(3, 5)
	exect := 8
	
	if result != expect {
		t.Errorf("Sum(3, 5) return %d, expected %d", result, expect)
	}
	
	// Testing multiple values
	testCases := []struct{
		a, b, expected int
	}{
		{3, 5, 8},
		{-2, 6, 4},
		{0, 0, 0}
	}
	
	for _, tc := range testCases {
		result := Sum(tc.a, tc.b)
		
		if result != tc.expected {
			t.Errorf("Sum return %d, expected %d", result, tc.expected)
		}
	}
}
```

```go
// main.go
package main

func main() {

}

func Sum(a, b int) int {
	return a + b
}
```

## Generics

Write code that can work with any give type.

```go
package main

type Num interface {
	int | int8 | int16 | int32 | int64 | float32 | float64
}

func Add[T comparable, V Num](m map[T]V) V {
	var s V
	for _, v := range m {
		s += v
	}
	
	return s
}

func main() {
	ints := map[string]int {
		"first": 34,
		"second": 12,
	}
	
	floats := map[int]float64 {
		1: 35.98,
		2: 26.99,
	}
	
	result := Add(ints)
	fmt.Println(result)
	
	result2 := Add(floats)
	fmt.Println(result2)
}
```