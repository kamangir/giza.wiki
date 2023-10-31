`giza` 🔻 is a mathematical model that yields a language for humans and machines to use to interact in the context of a problem space. Such interactions include ingesting and processing data, training and evaluating models, producing artifacts in an AI production system, and interfacing with digital systems through API calls. [awesome-bash-cli 🚀 ](https://github.com/kamangir/awesome-bash-cli) is a hybrid [Python](https://www.python.org/) + [Bash](https://www.gnu.org/software/bash/) library for implementing a `giza` language.

[[plugins]] enable multiple trees in the language space. For example, [`vanwatch`: Vancouver-Watching 🌈](https://github.com/kamangir/Vancouver-Watching) runs object detection on the latest images from traffic cameras in downtown Vancouver. In this example, runs an [[ingest]] followed by a [[publish]]. 

```bash
abcli select
# vanwatch discover vancouver
vanwatch ingest vancouver
abcli publish . random_url
```

also see: [[abstraction]].