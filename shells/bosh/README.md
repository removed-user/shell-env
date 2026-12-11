# Open Source/License
Port of the Original Bourne Shell. 
(What your shell pretends to be when you run `/bin/sh`)

## Why though??
- Extremely minimal (compared to zsh, bash, or dash)
- The configs here exist for those who want the real deal... 

Why would you though?... 

### Multi-call explainer. 
Modern shells have a... "Personality disorder"; joking, this is a good thing.
They'll restrict their own behaviour to that of a different shell.

The shebang line `#!/bin/sh` executes... `/bin/sh`

But "nowadays"; the binary at that location... usually - 
Is actually just a symlink pointing to a different shell. 
Normally that shell is either:

- `bash`
Or in even slightly sane configurations... 
- `dash`
- `ash` or
- `ksh`

When you run a binary, it gets your command line as a series of arguments. 
With itself being the '0'th argument. 
`ARGV[0]` of the process. 

Which - it can use internally to toggle options. 
If `ARGV[0]==sh` it tells the called shell to emulate this behaviour 

# It's still running bash?

So, the answer is in "seperation of concerns", as it relates to memory and code reachability.

When `Bash`, `dash`, `ash`, or `ksh`, are just "pretending" to be `sh`... that doesn't make them actually become `sh`... 

aka: the shell may implement traditional POSIX behaviour incorrectly. 

Especially if the shell is tricked into toggling off that behaviour somehow.

The only surefire way to restrict a binary to a set of behaviour, is - to ensure that it only includes that set of behaviour internally... and even that depends on static compilation.

# Opinion
Much as I like bash... it does have the ability to do networking without any external binaries, even if that feels aweful... 

My "embedded first" mentality doesn't like that... 
Init should be simple.
Init should do the job of... setting up everything the OS needs for secure, steady, reliable behaviour.

Unless either:
   - A: Your init script is... "building the OS from source"?... or 
   - B: Your root mount point is... an NFS share

The initramfs does NOT need ANY networking code whatsoever. 
Especially not in the shell.

(Also? In both of those cases you're probably still doing something wrong... unless you know that, then you'd better do it right.)

# How to do it right?
Start with the most minimal/tiny shell you can. 

Using A headless Bourne shell before creating the tty grants a great deal of control over the systems startup process. 

That way you can:
   - source and set all the environment variables
      - set some read-only in init...
   - verify user/group ownership on device and sysfs paths/nodes
   - set keyboard/(tty/term)-caps/keysyms (load in a sak hotkey)
   - load kernel modules (baked into initramfs as modules)
   - open a tty device
   - Load all of that env config into pamenv
   - Mount root
   - exec a less minimal shell with login
   - ask for a username+password
