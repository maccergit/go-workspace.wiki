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

```go
/*
Simple program to show some unique Go elements :
- package and imports - note that elements with a first Capital letter are public
(this is a Go requirement - not simply a convention)
- mutiple return values - last value is typically an error status, as Go does not
have exceptions.
- "if with initialization" - common idiom used to check error condition after a call.
- Automatic Semicolon Insertion (ASI)
- Type inference with := operator.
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