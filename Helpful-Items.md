# Screen

## Screen Command
Since these commands take time to run, we will use a command called `screen` which will let us open mulltiple terminal windows on colossus.  This way we can run one command, detach from that screen, open another screen, and then run another command.

## Install screen
```{BASH}
conda install --name Applied_Genomics -c conda-forge screen
```


### Open a screen
```{BASH}
screen -S de_novo
```
You can then run the command that you want

```{BASH}
conda activate BL2700
```
### Detach from the screen
To run other commands, you can then detach from the screen.

To detach from the screen you hold `ctrl` and `a` at the same time followed by `d`  

### Reattach to the screen
```{BASH}
screen -r de_novo
```