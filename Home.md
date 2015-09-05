```bash
$ clowder breed https://github.com/jrgoodle/llvm-projects.git
```
See [[clowder breed]]

---

```bash
$ clowder sync
```
See [[clowder sync]]

---

```bash
$ clowder herd
$ clowder herd -g clang llvm
$ clowder herd -v v0.1 # Check out fixed version
```
See [[clowder herd]]

---

```bash
$ clowder meow # print status of projects
```
See [[clowder meow]]

---

```bash
$ clowder groom # Discard any changes in projects
```
See [[clowder groom]]

---

```bash
$ clowder stash # Stash any changes in projects
```
See [[clowder stash]]

---

```bash
$ clowder fix -v v0.1 # Fix new version of clowder.yaml
```
See [[clowder fix]]

---

```bash
$ COMMAND='git status'
$ clowder forall -c "$COMMAND" # Run "$COMMAND" in all project directories
$ clowder forall -g clang llvm -c "$COMMAND" # Run "$COMMAND" in all project directories
```
See [[clowder forall]]
