# Welcome to the go-workspace wiki!

This wiki will document my exploration of Go - along with details about each module in repo.  Note that much of this is being done with the assistance of the Gemini AI - but everything is vetted and edited by me (code, wiki text, etc...).

The audience is an experienced Java, C/C++, or Python programmer using a bash shell - this does not teach how to program, nor does it discuss how to use Go in Windows.

## Environment

Based on recommendations by the AI, I am using Visual Studio Code for my IDE.  While my experience is mainly in Eclipse, it looks like Eclipse support for Go is not as well maintained as the Go support in VS Code.

Of course, GutHub is my repository - although it looks like we end up using the command line for Git more than I am used to doing in Eclipse.

To keep the Go projects together, but keep the various modules separate, the AI suggested a layout called a "monorepo" - where each module is subdirectory under a root directory for all the Go work.

Some of these projects use web sites suggested by the AI for testing - at the time of this writing, they are available for free use (although they often provide additional services or functionality for a fee, the free level is more than sufficient for these explorations).  I have NO affiliation with these services - and you should verify them and make sure you are comfortable with them before using them.  [caveat emptor](https://en.wikipedia.org/wiki/Caveat_emptor) - if you use them and get a horrible computer virus that shuts down the world, it's your own fault.  The same goes for the code in these projects - these are personal projects with little consequence if the code crashes - so be careful if you use this code.  While I try to write professional quality code, I also don't spend a lot of time trying to make it "bullet proof".

## Projects

### [greetings](https://github.com/maccergit/go-workspace/wiki/greetings)
A "hello world" style standalone program on steroids.  Shows some of the easier Go syntax and idioms and is a gentle introduction to Go.

### [messenger](https://github.com/maccergit/go-workspace/wiki/messenger)
A program to broadcast a message to several receivers that shows more advanced Go concepts (duck typing, polymorphism, modularity).  Also includes instructions on how to set up a new project in the workspace.