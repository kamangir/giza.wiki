A command is a sequence of characters connected by special characters, such as spaces, pipes (`|`), semicolons, and dots. A command can be pasted into a [[terminal]]. In general, the command `<command>` produces the following reply,

```bash
bash: <command>: command not found.
```

If not, the command is valid. 🔥 

A valid [bash command](https://www.gnu.org/software/bash/) is the string of characters `<command>` that, when entered in the bash prompt, does not produce the following error message,





Any valid bash command is a `giza` command. Conversely, Any `giza` command is a valid bash command in a [terrformed](terraform) environment.

---

A `giza` command starts with a [[callable]] and contains 🔥 

- the command

- A `<keyword>`.
- Reference to an [object](objects): `<object-name>`, `.`, `..`, `...`, `....`.
- An [`options`](options) string representation of a dictionary, such as `<keyword>=<value>,<keyword>,~<keyword>,<...>`.
- Named arguments, such as `--<arg> <value>`, as expected by a Linux tool.

Many arguments have a default and are optional.