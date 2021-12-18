dr-scratching has a debugmode which basically gives you a bunch more information to locate any issues. If you find any issues, [please report them](https://github.com/xDreamLand/dr-scratching/issues) by the way!

## How to enable debugmode?
Simple, head over to your `server.cfg`, **not** the `config.lua`. Add the following line:
```
setr dr-scratching-debugMode 1
```
if you changed the repository name just change the `dr-scratching` into your repository name, so for example 
```
setr scratchcards-debugMode 1
```
**The debugmode is now enabled!** You will see most logs in your server terminal, and the scratching card progress in the client terminal.


#### WARNING: debugmode should not be used in production as it might cause some performance impact.