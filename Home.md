⚠️ obsolete -> https://www.overleaf.com/read/hhytkyyxzfck#6b2796

---

`giza` 🔻 is a mathematical model for building a language for humans and machines to interact in the context of a problem space. Ingesting and processing data, training and evaluating models, producing artifacts in an AI production system, and interfacing with digital systems through API calls, are examples of digital interactions that `giza` models. In short, `giza` is a recipe for AI languages. [awesome-bash-cli](https://github.com/kamangir/awesome-bash-cli) 🚀 is a [Python](https://www.python.org/) + [Bash](https://www.gnu.org/software/bash/) library for implementing `giza` languages and an AI language built using `giza`.

A `giza` language defines valid [[commands]] that can be run through a [[terminal]] in a [terraformed](terraform) environment, individually or as [[scripts]]. `giza` scripts can also be submitted to job processing systems such as [AWS Batch](https://aws.amazon.com/batch/).

`giza` [[plugins]] enable multiple trees in the language space. For example, [`vanwatch`: Vancouver-Watching 🌈](https://github.com/kamangir/Vancouver-Watching) runs object detection on the latest images from traffic cameras in downtown Vancouver. Here, `vanwatch` is used to run an `ingest` into an [object](objects) followed by [publish](publishing) it. 

```bash
abcli select <object-name>
# vanwatch discover vancouver
vanwatch ingest vancouver
abcli publish . random_url
```

`giza` uses the following [[abstractions]]. 