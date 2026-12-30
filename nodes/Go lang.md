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


### Go command

`go` command is the primary CLI tool for managing Go applications.
Unlike JS where you use Node.js, npm, Prettier, Jest and other separate tools, Go provides much of this functionality through a single command.

#### Essential commands
- `go version` - displays the installed Go version
- `go run` - compiles and executes a program
- `go build` - compiles packages and produces an executable for a main package
- `go test` - runs tests
- `go fmt` - formats source code
- `go mod` - manages modules and dependencies
- `go get` - adds or updates dependencies
- `go install` - compiles and installs executables
- `go vet` - detects suspicious code and common mistakes
- `go env` - displays Go environment configuration
- `go help` - displays command documentation

#### Running and building applications
```bash
# run and build a specific file
go run main.go
go build main.go

# run and build an entire package instead of individual files
go run .
go build .
```
> `.` refers to the current directory. Particularly useful when your package consists of multiple Go packages.

```bash
# specify the name of the generated executable
go build -o myapp .
./myapp
```

#### Formatting source code

`fmt` is a built-in standardized code formatter.
> [!tip] Go **doesn't offer** extensive styling configuration. Go encourages consistent formatting across all projects.

```bash
# format a single package
go fmt main.go

# format packages throughout your project
go fmt ./....
```

#### Modules and dependency management

Go has built-in dependency management.

```bash
# initializes a module and generates a go.mod file
go mod init example.com/myapp
```

Commands:
- `go mod init` - initializes a module
- `go mod tidy` - adds missing and removes unused dependencies
- `go mod download` - downloads module dependencies
- `go get <package>` - adds or updates a dependency


#### Testing and static analysis

```bash
# . targets the current package
go test .

# targets packages in the current directory and its subdirectories
go test ./...

# -v enables verbose output
go test -v ./...

# detects suspicious construct that might not produce compilation errors
go vet ./...
```



## Syntax

### Variables
- declare types explicitly or they have to be inferred. These types cannot be changed afterwards, or at least not without a type conversion.

```go
var myVar = "string";
```
