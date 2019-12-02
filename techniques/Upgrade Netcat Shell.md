## About
#### Source: https://blog.ropnop.com/upgrading-simple-shells-to-fully-interactive-ttys/

Netcat shells are extremely common, but not very fun. Many of the luxuries that terminal users enjoy today such as tab-completion and shell history are completely absent. However, if the correct tools are installed, it's possible to upgrade a lowly Netcat shell to a full TTY!

Python has a `pty` module that can create a pseudo-terminal with some upgraded features, but still isn't great to work in. The pseudo-terminal can be further upgraded by setting some `stty` options on the host machine.

## How-To

After getting a basic Netcat shell, follow these instructions to upgrade:

*In Netcat Shell*
1. `python -c 'import pty; pty.spawn("/bin/bash")'` 
2. Background shell with `Ctrl-Z`

*In Host Shell*

3. `echo $TERM` record output for later
4. `stty -a` record rows and columns for later

5. `stty raw -echo`

**NOTE**: Next two commands will not be printed to standard out when you type them

6. `fg`

*In Netcat Shell*

6. `reset`
7. `export SHELL=bash`
8. `export TERM=xterm-256color` replace with your value from step 3
9. `stty rows 49 columns 211` replace with your values from step 4
