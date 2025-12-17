# greetings

This is a standalone program that introduces basic concepts use in Go.

Hint: At the command line, navigate to the directory for this module, and type:
```bash
code .
```
to open VS Code in the directory.

## monorepo

The root directory contains a file `go.work` to establish it as a Go workspace, and it specifies the relative paths to module subdirectories in the workspace.  It is created with:
```bash
go work init ./greetings
```
and modules can be added/removed with:
```bash
go work use ./<new-module-path>
go work edit -drop ./<old-module-path>
```
If a module references another module, and both are being worked on locally, having them in a workspace simplifies resolving the dependencies - as normal resolution is done using remote repositories, and changes to a dependency require pushing the change to the remote repo before it can be picked up.

Each module contains `go.mod`, which is a standard module file that defines the module, its definitive global name (which includes where it is stored in the remote repo), and its dependencies.  It is created with:
```bash
go mod init <module-path>

example : 
go mod init maccergit/go-workspace/greetings
```

and then can be updated automatically with:
```bash
go mod tidy
```
## Go Features

### Package And Imports
Just like Java, the first non-blank, non-comment line needs to be a "package" statement.  Unlike Java, it's not a dotted name that needs to be unique - the uniqueness comes from the go.mod file, so the package is just a single lower-case name (no underscores, dots, camel-case, etc...), and should match the name of the directory (all files in the directory should all be the same package).

"import" is a keyword that provides the list of modules that will export functionality to your code.  Note that they are inside quotes, are inside parentheses, and are not separated by commas (these are common things to mess up, and can result in strange compiler errors).  A strong indication that the import is incorrect is when autocomplete does not work as expected.  The modules are the full, unique, "remote" name of the modules - if the module is also in go.work, the resolver will use the local module to replace the remote call - other remote calls will resolve by pulling in the remote module.  Note that there are details that can lead to surprises down the road - local cache being used in preference to remote modules, new versions requiring new module paths (Go requires incompatible versions to be treated as distinct modules, to avoid "version hell"), and checksums of modules.

A Go requirement is that public symbols **must** start with a capital letter - and private symbols start with a lower-case character.

### Multiple Return Values
Unlike Java and C/C++, Go supports functions that return multiple return values - the convention is that the last return value is an error that should be checked after the call, and returning more than three or four values is considered a "bad smell" (consider returning a structured value).  This convention is because Go does not support throwing exceptions (unlike Java and C++).

Multiple return values are handled via a form of multiple assignment:
```go
a, b, err := func(parms)
```
This also shows defining and initializing the variables "a", "b", and "err" - the types are inferred by the return types from the function declaration.  And if one of these variables is not used, the compiler will throw an error - this helps make sure the programmer does not forget to check the error condition.  Sometimes, a value is not needed - but it has to be used.  In this case, the special variable "_" can be used for a variable whose value will be ignored - it explicitly indicates the value will be ignored.

### Type Inference
When a variable is initialized with the ":=" operator, it can use "type inference" to determine the data type - not just when getting return values from a function, but any time the variable is created and initialized.  Go is very strongly typed, and there are no untyped types (like "void *") - although there are generic functions and "catch-all" interfaces.  There are other times where Go can use type inference - but this is the most common use.

### Automatic Semicolon Insertion (ASI)
Go statements are actually terminated with the ";" character (like Java or C/C++).  However, Go will automatically add a semicolon at the end of the line, before the next line - this reduces the amount of "noise" in the code.  It's not just a convenience - it's a Go requirement.  However, it can require avoiding line breaks, so that Go does not insert a semicolon before the end of a statement.

For example, in Java, this is legal:
```Java
if (a < 5)
{
  do something
}
```
However, the equivalent spacing in Go throws a compiler error:
```go
if a < 5
{
  do something
}
```
because Go puts a semicolon after the "5", and then sees a naked block of code.  Instead, this forces the K&R standard blocks:
```go
if a < 5 {
  do something
}
```
It also produces another oddity - the requirement for a trailing comma at the end of lists:
```go
fruits := []string {
  "apple",
  "pear",
  "grape", // <----- the trailing comma is _required_, otherwise Go puts in a semicolon
}
```
Here, we also see that we can create a list of strings without providing a size - the size is determined by the initial list.  However, you do need to provide the type, as it would be ambiguous if the type should be "string[]" or "interface[]".

### If With Init Pattern
Combing these together, we can easily check return status with the "if-with-init" pattern:
```go
if value, err := func(parms); err == nil {
  // do something with "value" - call was OK
} else {
  // handle "err" - call failed
}
```
Note that "value" and "err" are only in scope over the if-else blocks.  If the code in the blocks would be too complex, it should be refactored into a separate function call - we see this in the "greetings" code.
```go
/*
Simple program to show some unique Go elements:
*/

package main

import (
	"errors"
	"fmt"
	"os"
	"strings"
)

// extractNameFromArgs validates the presence of an argument and returns the
// raw name string or an error if the argument is missing.
func extractNameFromArgs(args []string) (string, error) {
	if len(args) < 2 {
		return "", errors.New("missing command-line argument.\nUsage: go run greetings.go <name>")
	}
	return args[1], nil
}

// generateMessage validates the name content and returns the formatted greeting or an error.
func generateMessage(name string) (string, error) {
	cleanedName := strings.TrimSpace(name) 
	if cleanedName == "" {
		return "", errors.New("name cannot be empty")
	}
	message := fmt.Sprintf("Hi, %v. Welcome!", cleanedName)
	return message, nil
}

// displayGreeting calls the business logic and handles printing the final result or error.
func displayGreeting(rawName string) {
	if message, err := generateMessage(rawName); err != nil {
		fmt.Printf("Error: Could not generate greeting: %v\n", err)
		os.Exit(1)
	} else {
		fmt.Println(message)
	}
}

// main is the entry point of the executable program. It handles I/O validation.
func main() {
	if rawName, err := extractNameFromArgs(os.Args); err != nil {
		fmt.Printf("Error: %v\n", err)
		os.Exit(1)
	} else {
		displayGreeting(rawName)
	}
}
```