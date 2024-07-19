Welcome to the development wiki of the Boréal programming experiment!

Here you will find more details about some design choices that have been made.

## Architecture

### Physical Components

The physical components, which which you will interact, are the following:

* `boreal-daemon` (or `boreald` on the command-line: The compilation daemon that receives, schedules and executes compilation queries
* `boreal-client` (or `boreal` on the command-line: The lightweight client that you directly use to compile files. It will start `boreald` in the backgroudn if it does not already run.

![boreal architecture](https://github.com/user-attachments/assets/45d12481-712e-4577-bd3e-55170662ec85)

### Logical Components

The client and daemon are the most visible parts of the project, but they are powered by the `boreal-api` package, which defines the client-server protocol. The types are defined in this package and used by the client and server programs. 

Moreover, the `tree-sitter` parser, used by the server, is also usable from your editor.