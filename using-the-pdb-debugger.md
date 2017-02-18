# Intro
We need a way to debug our python development. Currently our python runs from the alfred command line, so we should be able to fire up a debugger that puts break points on that process.

# pdb
we are using pdb (see [this PR](https://github.com/lobolabs/productivity_scripts/pull/15)). see reference for [pdb](https://docs.python.org/2/library/pdb.html). This is kind of the poor man's CLI debugger, we cannot use the remote debugging of pycharm since it's only available in the enterprise edition. 

# how to use pdb
- instead of putting a breakpoint using GUI, the following text functions as a "break point": 
```
 rpdb.set_trace()
``` 
- first run logger by hitting the hot key (currently <kbd>⌥</kbd><kbd>⌘</kbd><kbd>L</kbd>_
- you'll see the alfred window showing up
<img width="591" alt="screen shot 2017-02-18 at 6 40 19 am" src="https://cloud.githubusercontent.com/assets/774379/23090349/2248d80c-f5a5-11e6-9fd0-b3ea7fdd85fa.png">
- open a terminal window and run the command `nc 127.0.0.1 4444`
- 