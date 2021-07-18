This is a collection of commands and concepts that I found useful for operating a server from the terminal via SSH.

tmux is a utility I learned about via ~sitful-hatred's subject.network blog when setting up a bitcoin node on my Raspberry Pi 4. Essentially what it seems to do is create a named terminal window that you can call in and out of using the command line.

to install:
`sudo apt install tmux`

then run it as you would any other utility, and use `--help` to get a vaguely confusing list of commands. 

`tmux new -s <window name>` will create a new terminal window
`ctrl+B` then `d` will detach (basically 'minimize') the terminal window
`tmux a -t <window name>` will re-attach (re-open) the terminal window of that name.

mouse scrolling, at least on my version, isn't on my default, so if you need to navigate through the history, use `ctrl+b` and then `[` to enable the arrow keys for moving the cursor. 