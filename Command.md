# Usage

```bash
$ clowder breed https://github.com/jrgoodle/llvm-projects.git
```

```bash
$ clowder sync
```

```bash
$ clowder herd
$ clowder herd -g clang llvm
$ clowder herd -v v0.1 # Check out fixed version
```

```bash
$ clowder meow # print status of projects
```

```bash
$ clowder groom # Discard any changes in projects
```

```bash
$ clowder stash # Stash any changes in projects
```

```bash
$ clowder fix -v v0.1 # Fix new version of clowder.yaml
```

```bash
$ COMMAND='git status'
$ clowder forall -c "$COMMAND" # Run "$COMMAND" in all project directories
$ clowder forall -g clang llvm -c "$COMMAND" # Run "$COMMAND" in all project directories
```
