# messenger

A project that demonstrates adding a new project to the workspace, along with some more advance Go concepts.

## Adding A New Project

The steps here are what I did to add this project to the workspace.  Obviously, this would not be needed again, as this is now in the workspace - but by adjusting the steps accordingly, new projects can follow the same pattern.

### Create directory for the project

We want a directory in the root directory of the project - it has to have the same name as the module:
```bash
mkdir messenger
```

### Initialize the module

```bash
cd messenger
go mod init maccergit/go-workspace/messenger
```

### Register the module with the workspace

```bash
cd ..
go work use ./messenger
```