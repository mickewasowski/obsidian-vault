---
aliases:
context:
- "[[Software Development]]"
---

#wip

# Go lang

Go (Golang) is an open-source, statically typed, compiled programming language developed at Google and public since 2009.

---

## Setup

### Install Golang

```bash
# install Go
sudo apt install golang-go

# check version
go version

# inspect go environment
go env

# add Go to path
echo 'export PATH=/usr/local/go/bin:$HOME/go/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

#### Initialize your first project
```bash
mkdir hello-go
cd hello-go

go mod init hello-go
touch main.go
```

## Introduction

1. Why use Go? - Golang is performant, single binary deployment, built-in concurrency, fast compilation. Excels at web services, microservices, CLI tools, and system software.

2. How to scaffold your first app:
``` bash
#declares an executable package
package main

# imports the standard formatting package
import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

3. Specifics
- Go is *case-sensitive*
- semicolons are not written explicitly
- opening function braces must be on the same line as the declaration
- unused imports cause compilation errors
- single line comments use `//`
- multiline comments use `/* */`


## Basics

### Printing

1. `Print()` - prints on the same line without a newline
2. `Println()` - prints with a new line
3. `Printf()` - prints formatted output (`%s`, `%f`, `%d`, `%v`)


### Compilation and Execution

> [!tip] Go compiles into native executable that can run without having Go installed on the target machine.

```bash
go version

# compiles into temporary executable which is run automatically
go run main.go

# compiles into an executable that is saved to the disk in ./main
go build main.go

./main

go fmt main.go
```




### Variables
- declare types explicitly or they have to be inferred. These types cannot be changed afterwards, or at least not without a type conversion.

```go
var myVar = "string";
```
