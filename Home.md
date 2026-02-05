# run

`run` is a tiny command runner for people who don’t want to write Makefiles just to run long shell commands.

It's like aliases, but local to a project.  
What most people want to use instead of `make`(but also written in rust and less bloated).  
Also: one letter shorter than `make`.

---

## Usage

Create a `run.txt` file in the directory you want to work in.

Define commands using this format:
`command: <your very long command && second long command && third long command`

### example run.txt
```
default: fastfetch
assemble: as -o fizzbuzz.o fizzbuzz.s && ld -o fizzbuzz fizzbuzz.o
flex: fastfetch
```

### how run.txt files work
Doing `./run <key>` will run whatever you type after the ':' key in that same line. Each key is only one line long. 

your commands are called "keys". You can make your keys whatever name you want. 
If you have a "default" key in your run.txt, then _running_ `./run` with no arguments will execute the "default" key. 

# have fun, just make sure no malicious actors have access to your `run.txt` file while _running_

