```bash
clowder forall -c <COMMAND>
clowder forall -g <GROUPS>... -c <COMMAND>
```

## Description



## Usage

```bash
$ COMMAND='git status'
$ clowder forall -c "$COMMAND" # Run "$COMMAND" in all project directories
$ clowder forall -g clang llvm -c "$COMMAND" # Run "$COMMAND" in all project directories
```
