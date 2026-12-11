# Open Source/License
Port of the Original Bourne Shell. 
(What your shell pretends to be when you run `/bin/sh`)

## Why though??
- Extremely minimal (compared to zsh, bash, or dash)
- The configs here exist for those who want the real deal... 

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
