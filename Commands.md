A valid [bash command](https://www.gnu.org/software/bash/) is a string of characters that, when entered in the bash prompt, does not produce the following error message,

```bash
bash: `<command>`: command not found.
```

Any valid bash command is a `giza` command. Conversely, Any `giza` command is a valid bash command in a [terrformed](terraform) environment.

A `giza` implementation is built on a [[core]] that can be called by its name.

```bash
<core> <command>
```

For example, `abcli` is the core of [`awesome-bash-cli` 🚀 ](https://github.com/kamangir/awesome-bash-cli). `giza` [[plugins]] are also generally callable,

```bash
<plugin-name> <command>
```

For example, see [`vanwatch`](https://github.com/kamangir/Vancouver-Watching).

---

A `giza` command is made from arguments.

- A `<keyword>`.
- Reference to an [object](objects): `<object-name>`, `.`, `..`, `...`, `....`.
- An [`options`](options) string representation of a dictionary, such as `<keyword>=<value>,<keyword>,~<keyword>,<...>`.
- Named arguments, such as `--<arg> <value>`, as expected by a Linux tool.

Many arguments have a default and are optional.