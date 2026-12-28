[Golang]([[Learn & Work Balance#**Phase 1 The Foundation (Weeks 1–7)**]])
# Introduction to GO

### Packages and Import

```go
package main

import ("fmt", "math")
```

Each Go source file must declare its package at the top of the file.

The package declaration specifies the name of the package to which the file belongs.

```go
var ExportedVariable int

var unexportedVariable int
```

**Package Organisation**
```
myapp/
|- mypackage/
	|- file1.go
	|- file2.go
```

### Variables

```go
var age int
age = 32
var num1, num2 int = 10, 20

var name string = "John Doe"

someInt := 14
```

### Data types

Numeric Type: int, float, complex
Text Type: string
Boolean Type: bool
Composite Types: array, slices, maps, struct, pointer

```go
//Array
var number [5]int

//Maps are key-value data structures
var employeeSalary map[string]int

//Stuct used to group variables of different d-types
type Person struct {
	Name string
	Age int
}
```

### Constants

```go
const Pi = 3.14
const MaxValue = 100
const Greeting = "Hello, World"

const (
	Pi = 3.14
	MaxValue = 100
	Greeting = "Hello, World"
)
```

### Conditional Statements

```go
if condition {
	//Code
} else {
	//Some other code
}
```

Switch is used to evaluate a expression against multiple values
```go
day := "Wednesday"

switch day {
	case "Monday":
		fmt.Println("Start of the week")
	case "Wednesday":
		fmt.Println("Half of the week")
	case "Friday":
		fmt.Println("End of the week")
	default:
		fmt.Println("Day either begins with a S or a T")
}
```

### Looping Statements

```go
for i := 0; i < 5; i++ {
	//Code
}

for key, value := range collection {
	//Code
}
```

### Break & Continue

```go
// Break used to exit a loop
for condition {
	//Code
	
	if condition {
		break
	}
}

// Continue is used to skip a iteration of a loop
for condition {
	//Code
	
	if condition {
		continue // Skips when condition is met
	}
}
```

### Goto Statement

Goto statement is a control flow statement that allows you to unconditionally jump to a labeled section of you code

```go

i := 0
switch i {
	case condition
		goto label1
	case condition
		goto label2
	case condition 
		got label3
}

label1:
	// Code
	
label2:
	// Code
	
label3:
	// Code
```

### Defer statement

Used to schedule a function call to be executed when the surrounding function returns.

```go
func someFunction() {
	
	defer conn.Close()
	
	// Function body
	// When the function body is done the connection is closed
}
```

panic function is used to trigger a panic or runtime error
```go
func doSomething() {
	if condition {
		panic("An error occurred")
	}
}
```

recover function is used to catch and handle panics
```go

func main() {
	
	defer func(){ // Aliase function that defer calls at the end
		if r := recover(); r != nil {
			fmt.Println("Recovered from panic: ". r)
		}
	}()
	
	panic("Something went wrong")
}

// main return
// Recovered from panic: Something went wrong
```

### Setup local go environment
**Step 1: Download and Install Go**

1. Visit the official Go website at _https://golang.org/dl/_ to download the latest version of Go for your operating system (Windows, macOS, or Linux).
    
2. Run the downloaded installer and follow the installation instructions specific to your operating system.
    

**Step 2: Configure Your Go Workspace**

1. Create a directory to serve as your Go workspace. By convention, this directory is often referred to as **go** and is located in your user's home directory. On Windows, you can create a **go** folder in your user profile directory, typically _C:\Users\<YourUsername>\._
    
2. Set the GOPATH environment variable to point to your Go workspace.
    
3. Add the GOPATH/bin directory to your system's PATH environment variable so that you can run Go binaries installed by packages. On Windows, you can set the PATH environment variable similarly to the GOPATH variable.
    
4. Reload your shell profile or restart your terminal to apply the changes.
    

**Step 3: Verify Your Installation**

1. Open a terminal or command prompt.
    
2. To verify that Go is correctly installed and configured, enter the following command:
		`go version`

You should see the installed Go version displayed, indicating that your installation was successful.

**Step 4: Designing a program in Go**

Create a new Go source code file named **main.go** using your preferred text editor.
```go
package main

import "fmt"

func main () {
	fmt.Println("Something")
}
```

Save the file and return to the terminal.

**Build and run the Go program:**
`go run main.go`

The output will be **Hello, Go!** printed to the terminal, indicating that your Go environment is correctly set up.

---
# Core Go Concepts

### Variable Scoping

- Block Scope
- Package Scope
- Function parameter
- Shadowing
- Lexical Scoping

```go
package main

import "fmt"

// This is lexical scoping
// variable's scope is determined by its physical location within the source code

var globalVar = 42 // Global variable

func main() {

	fmt.Println(globalVar)
	
	x := 10 // x is in the scope of the function
	
	if x > 5 {
		y := 20 // y is in the scope of the block
		
		// Go lets you declare a new variable with the same name of one
		// that is not in the same scope
		
		x := 20 // Define a new x variable
		
		fmt.Println(x) // Returns 20
	}
	
	fmt.Println(x) // Returns 10
}
```


### Data Types

Pointers
Pointers allow you to indirectly access and manipulate the underlying data by referencing its memory location.

```go
var pointerName *DataType
```

You can obtain the memory address of a variable by using the `&` operator followed by the variable

```go
&myVar // retuns memory address

*ptr // returns the value stored at the memory address 
```

Example
```go
func main() {
	var num int = 42
	
	var ptr *int
	
	prt = &num
	
	fmt.Println("Value pointed to by ptr: %d", *ptr)
}
```

### Arrays and Slices

Arrays are always fixed in size.
It can store less elements than it's max size

```go
var arrayName [size]DataType

numbers := [5]int{1, 2, 3, 4, 5}
```

Arrays are passed to functions by value.

This means that when you pass an array to a function, a copy of the array is created, and any modifications made to the array inside the function do not affect the original array.

If you want to modify the original array from within a function, you should pass a pointer to the array.

Slices are dynamic size and have additional characteristics.

A slice is a pointer to a specific area of an array.

```go
var mySlice []DataType // notice no size is given

myArray := [5]int{1, 2, 3, 4, 5}

someSlice := myArray[1:4]

otherSlice := []int{1, 2, 3, 4, ..., 99}
```

### Maps

Collection of key-value pairs.
Provides fast lookups and values that can retrieve, update, or delete with the help of keys.
It's a reference to a hash table.
Due to its reference type, passing it costs less.
Keys are always unique.

```go
var mapName map[KyeType]ValueType{key1: value1, ..., keyN: valueN}

map1 := map[int]string{1 : "Dog", 2 : "Cat"}

map2 := make(map[int]string)
map2[1] := "Dog"
map2[2] := "Cat"

// Checking Existing Keys
fruitCount := map[string]int{"Apple" : 2, "Banna" : 5}

count, exists := fruitCount["Apple"]

if exists {
	fmt.Println("Apple count: ", count)
} else {
	fmt.Println("Apple not found")
}
```

### Functions

```go
func functionName(parameters) returnType {
	return result
}
```

Variadic Functions
Functions that accept a variable number of arguments.
```go
func sum(numbers ...int) int {
	total := 0
	
	for _, num := range numbers {
		total += num
	}
	
	return total
}
```

Multiple Return values
```go
func swap(a, b, int) (int, int) {
	return b, a
}

x, y := swap(1, 2) // Returns (2, 1)
```

### Methods
```go
func (receiver ReceiverType) MethodName(parameters) ReturnType {
	// Method body
}

type author struct {
	name string
	branch string
	particles int
	salary int
}

func (a authur) show() {
	fmt.Println("Author's Name: ", a.name)
	fmt.Println("Author's Salary: ", a.salary)
}
```

### Anonymous Functions
In Go, you can declare anonymous functions (also known as function literals) without giving them a name. Anonymous functions are commonly used when you want to define a function on the fly.

```go
func main() {

    add := func(a, b int) int {

        return a + b

    }

    result := add(2, 3)

    fmt.Println("Result:", result)

}
```

---

# Error Handling, Go Structs and Interfaces

```go

import (
	"fmt"
	"errors"
	"log"
)

result, err := someFunction()

if err != nil {
	log.Printf("Error: %v", err)
}

err := fmt.Errorf("Error: %d", 404)
```

Error Wrapping
Wrap for adding context to errors and creating wrapped errors.
Context to errors makes them more informative while.

```go
import (
	"fmt"
	"errors"
	"github.com/pkg/errors"
)

func main () {
	err := errors.New("original error")
	wrappedErr := errors.Wrpa(err, "additional context")
	
	fmt.Println(wrappedErr)
	fmt.Println(errors.Cause(wrappedErr))
}
```

Error Handling

Defer cleans up resources when error occurs
```go
file, err := os.Open("data.txt")

if err != nil {
	// Handle error
}
defer file.Close()
```

### Structs
Any real-world entity which has some set of properties/files.
Can contain multiple data types.

```go
type StructName struct {
	Member1 datatype
	Member2 datatype
}

varName := StructName{value1, value2}

StructName.Member1 // Returns value1
```

# Interfaces
Type that implements all the methods of an interface is aid to satisfy that interface.
Enable polymorphism and allow you to write code that is more flexible.
Provides only method signatures consisting of the method name, input arguments, and return types.

```go
type InterfaceName interface {
	// Methods
}

type Shape interface {
	Area() float64
	Perimeter() float64
}

func (c Circle) Area() float64 {
	return 3.14 * c.Radius * c.Radius
}

func (c Circle) Perimeter() float64 {
	return 3.14 * c.Radius * 2
}
```

---
# Concurrency and Channels

Concurrency in Go is mulit-threading.
Allows you to run task in parallel.
Continue to execute other tasks while waiting for I/O.

Goroutines are cheap, lightweight threads.
A go routine is a function that runs independently of the function that started it.

Channels are the conduits that allow for communication between goroutines.
A channel is a pipeline for sending and receiving data.
Channels provide a way for one goroutine to send structured data to another.

### Goroutine

```go
func name() {
	// Code
}

// using go keyword as the prefix of your function call
go name()
```
```go
package main

import (
	"fmt"
	"time"
)

func sayHello() {
	for i := 0; i < 3; i++ {
		fmt.Println("Hello!")
		time.Sleep(time.Millisecond * 500)
	}
}

func main() {
	go sayHello()
}
```

### Anonymous Goroutine

```go
func funcName() {
	// Code
	
	go func() {
		// Code
		// Will continue to execute alongside the other function until stopped
	}()
	
	// Code
}
```

### Goroutine Synchronization

Techniques and mechanisms to control the order of execution, share data between goroutines, and prevent race conditions and deadlocks.

The process of coordinating the execution of goroutines.

```go
var wg sync.WaitGroup

wg.Add(1)

go func() {
	defer wg.Done() // Mark the goroutine as done
}()

wg.Wait()
```

**Channels:**
```go
ch := make(chan int)

go func() {
	ch <- 42 // Send data to channel
}()

value := <- ch // Receive data from a channel
```

**Mutexes (Mutual Exclusion):**
Used to protect shared data from concurrent access.
Goroutines can use locks to ensure exclusive access to shared resources.
```go
var mu sunc.Mutex

mu.Lock()

// Access and modify shared data

mu.Unlock()
```

**RWMutex:**
Allows multiple goroutines to read shared data simultaneously but ensures exclusive access during writes.
```go
var rwmu sync.RWMuetex

rwmu.RLock() // Read lock

// Read shared data

rwmu.RUnlock()
```

**Atomic Operations:**
Provides low-level synchronisation and shared memory access.
These operations ensure that certain operations are atomic.
```go
var counter int32

atomic.AddInt32(&counter, 1)
```

**Context Package:**
Used for goroutine management.
Cancellations, timeouts, and deadlines.
Allows for graceful exit in response to external events.
```go
ctx, cancel := context.WithCancel(context.Backgroud())

go func(){
	select {
		case <- ctx.Done():
			return // Handle cancellation
			
		default:
	}
}()
```

**Once:**
Ensures taht a function is executed exactly once, even if multiple goroutines attempt to call it concurrently.
```go
var once sync.Once

once.Do(func(){
	// This code will run only once
}())
```

**Wait Groups**
A wait group is a synchronisation construct provided by the sync package in Go.

- It is used to wait for a collection of goroutines to complete their execution before allowing the main program to continue.
    
- Wait groups are particularly useful when you have multiple goroutines that need to finish their work before the program can proceed, ensuring that all concurrent tasks are completed.
    
The typical workflow with wait groups includes:

1. Adding a goroutine to the wait group before it starts its work.
    
2. Marking the goroutine as done when it completes its work.
    
3. Waiting for all goroutines to be done before proceeding.
    
4. Creating and managing worker pools of goroutines is common in concurrent programs. This allows you to process a queue of tasks concurrently, limiting the number of active goroutines and controlling resource usage.

**Worker Pools**
A worker pool is a common concurrency pattern used in Go where a fixed number of worker goroutines are created to process tasks from a queue.

- The purpose of a worker pool is to limit the number of concurrently running goroutines, which can help control resource usage.
    
- Worker pools are commonly used in scenarios where you have a large number of tasks to perform, but you don't want to spawn a goroutine for each task due to resource constraints.
    
- You create a fixed number of worker goroutines, and they pick up tasks from a queue and process them concurrently.

### Go Channels
```go
var Channel_name chan type

ch := make(chan int)
```

**Buffered Channel**
Fixed length of buffer capacity so one can send that number of data values.
Provides decoupling between send and receiver.
Suitable for scenarios when strict sync is not required.

```go
ch := make(chan string, 2)
```

**Unbuffered Channel**
No capacity limit
Synchronous.
Provides a way for goroutines to communicate in a blocking manner.
Two goroutines can not read or write at the same time.
Capacity of zero, which means they can hold only one element at a time.
```go
ch := make(chan Type)

ch := make(chan int)
```

**Channel Usage**

Sending Data:
```go
ch <- 42
```

Sending pointers or reference like slice, map, and so on, through a channel is not safe because the value of pointers or reference my change.

Receive Data:
```go
value := <- ch
```

Close Channel:
```go
close(ch)

else, ok := <- MyChannel
// ok = true means channel is open

value, ok := <- close(MyChannel)
if ok {
	fmt.Println("MyChannel is still open")
}
```

### Select Statement
Select statement is just like the switch statement.
Case statement in the select statement refers to communication.

```go
select {
case <- ch1:
// Handle data from ch1

case data := <- ch2:
// handle data from ch2

case ch3 <- value:
// Sen data to channel 3

default: 
// Handle the case when none of the channels are ready
}
```

**Timeouts with Select**

You can use the **select** statement in combination with the time. After function to implement timeouts. This allows you to specify a maximum time for a channel operation to complete, and if it doesn't, you can take specific action. Timeouts are crucial for preventing your program from getting stuck in cases where communication takes longer than expected.

```go
select {
case result := <-ch:
// Handle received data
case <-time.After(2 * time.Second):
// Handle timeout
}
```

**Select with default Case**

The **default** case in a **select** statement can be used to handle situations where none of the other channel operations are ready. It allows you to perform a default action, like handling cases when no data is available. It's useful for non-blocking operations and as a form of polling.

```go
select {
case result := <-ch1:
// Handle data from ch1
case data := <-ch2:
// Handle data from ch2
default:
// Handle when no channel operation is ready
}
```

**Multiple select Statements:**

You can nest select statements or use multiple select statements in your code to handle more complex scenarios involving multiple channels. This approach allows you to manage a variety of communication operations concurrently.

```go
select {
case result := <-ch1:
// Handle data from ch1
case data := <-ch2:
// Handle data from ch2
}

select {
case data := <-ch3:
// Handle data from ch3
case result := <-ch4:
// Handle data from ch4
}
```

**break and goto with select**

You can use **break** and **goto** statements in combination with select to control the flow of your program. This can be useful for handling exceptional cases or breaking out of a loop when certain conditions are met.

```go
for {
	select {
	case data := <-ch:
	// Handle data from ch
	default:
		if someCondition {
			break // Break out of the loop
		}
	
		goto AnotherLabel // Jump to another part of the code*
		}
}
AnotherLabel:
// Code after the label
```

### Recovering from Panic with Select
You can use select to recover from panics in goroutines by using a recover call within a select case. This allows you to gracefully handle panics without crashing your entire program.

```go
go func() {
	defer func() {
		if r := recover(); r != nil {
			// Handle the panic
		}
	}()
	// Perform some potentially panicking operation
}()
```

**Example**
```go
package main

import "fmt"

func main() {
	ch := make(chan int)
	
	go func() {
		defer func() {
			if r := recover(); r != nil {
				fmt.Println("Recovered from panic:", r)
			}
		}()
		panic("Something went wrong!")
		ch <- 42
	}()

	select {
		case value := <-ch:
				fmt.Println("Received from channel:", value)
				}
		fmt.Println("Program continues after recovery")
	}
}
```
Code Output

|   |
|---|
|_**Recovered from panic: Something went wrong!**_<br><br>_**fatal error: all goroutines are asleep - deadlock!**_<br><br>_**goroutine 1 [chan receive]:**_<br><br>_**main.main()**_<br><br>_**/tmp/wzRbGfy5qg.go:23 +0x79**_<br><br>_**exit status 2**_|

**Code Explanation**

- We create a channel **ch** for communication between the main goroutine and the panic-recovering goroutine.
    
- Inside the goroutine, we use **defer** along with recover to handle panics. The **recover** function is called within a **select** case. If a panic occurs, it will be caught by the recover function, and the recovery code will execute.
    
- We simulate a panic by calling panic **Something went wrong!**. This will trigger a panic, and the recovery code will be executed.
    
- After the recovery code has executed, the program continues running, and we attempt to send a value **42** to the channel **ch**. However, the panic prevents this code from being executed.

---
# Packages and Modules

### Go Packages

```
myproject/
	|- main.go
	|- mypackage/
	|	|- mypackage.go
	|- go.mod
```

### Go Modules
Managing dependencies and versioning

```bash
mkdir go_modules
cd go_modules

go mod init go_modules
```

**Versioning**
Link with versioning tool i.e. GitHub
```bash
git tag v1.0.0

git push origin v1.0.0
```

**Adding Dependencies**
```bash
go mod init <module_name>

go get github.com/...

go get -u //Gets the latest version
```

**Vendor your dependencies**
```bash
go mod vendor
```

**Need of Compatibility**

Maintaining compatibility in your Go modules is crucial to ensure that your project continues to work as expected and to provide a stable and reliable experience for your users.

**Best Practices**

1. **Use Semantic Versioning (Semver):** Follow the principles of semantic versioning to manage your module's version numbers. **Semver** consists of three segments: MAJOR.MINOR.PATCH. Increment the version number accordingly: **-MAJOR** for incompatible changes (e.g., breaking API changes).
    
    **-MINOR** for backward-compatible additions.
    
    **-PATCH** for backward-compatible bug fixes.
    
2. **Avoid Breaking Changes:** Be cautious about making breaking changes (changes that require users to modify their code). If you must make breaking changes, increment the **MAJOR** version number.
    
3. **Use Deprecation Notices:** When you plan to deprecate a function, type, or feature, provide deprecation notices in your documentation. Inform users about alternatives and when the feature will be removed.
    
4. **Maintain Documentation:** Keep your module's documentation up to date. Describe changes and updates, and provide clear instructions on how to use your module. This helps users adapt to changes.
    
5. **Test Thoroughly:** Implement comprehensive test suites to validate that your module behaves as expected. Automate testing and consider using tools like go test, table-driven tests, and property-based testing to catch regressions.
    
6. **Continuous Integration (CI):** Set up continuous integration pipelines to automatically test your module with various Go versions and environments. This helps identify compatibility issues early.
    
7. **Linting and Static Analysis:** Use Go linters and static analysis tools like golint, go vet, and golangci-lint to catch code issues, which can help maintain compatibility and code quality.
    
8. **Goroutines and Concurrency:** When working with concurrency, be cautious about introducing race conditions or other bugs that may affect the behavior of your module. Test your module thoroughly under concurrent conditions.
    
9. **Dependencies:** Carefully manage your module's dependencies. Regularly update them to include bug fixes and improvements. Pay attention to changes in dependencies that could impact your module's compatibility.
    
10. **Version Control:** Use version control (e.g., Git) for your module's source code. This allows you to track changes, review history, and tag versions. Encourage users to use specific versions.
    
11. **Clear Error Messages:** Make your error messages descriptive and clear so that users can understand and address issues easily.
    
12. **User Feedback and Issues:** Encourage users to provide feedback and report issues. Address issues promptly, and use user feedback to improve your module.
    
13. **Community Engagement:** Engage with your module's user community, respond to questions, and actively participate in discussions related to your module.
    
14. **Backward Compatibility Testing:** When making changes, especially breaking ones, test the compatibility with existing code that uses your module.
    
15. **Changelog:** Maintain a changelog that describes changes for each version of your module. This provides transparency to users about what to expect in each release.
    
16. **Experimental Features:** If you're introducing experimental features or APIs, make it clear that they may change or be removed in future versions.
    
17. **Communication:** Keep an open line of communication with users. When making significant changes, announce them in advance, providing time for users to adapt.
    
18. **Staged Rollouts:** For significant updates, consider staged rollouts to a subset of your user base, allowing for testing and gradual adoption.

