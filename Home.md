`giza` 🔻 is a mathematical model for building a language for humans and machines to use to interact in the context of a problem space. Such interactions include ingesting and processing data, training and evaluating models, producing artifacts in an AI production system, and interfacing with digital systems through API calls. [awesome-bash-cli 🚀 ](https://github.com/kamangir/awesome-bash-cli) is a hybrid [Python](https://www.python.org/) + [Bash](https://www.gnu.org/software/bash/) library for implementing a `giza` language.

---

A `giza` language defines valid [[commands]] that can be run through a [[terminal]] in a [terraformed](terraform) environment, individually or as a part of a [script](scripts).

---

[[plugins]] enable multiple trees in the language space. For example, [`vanwatch`: Vancouver-Watching 🌈](https://github.com/kamangir/Vancouver-Watching) runs object detection on the latest images from traffic cameras in downtown Vancouver. Here, `vanwatch` is used to run an [[ingest]] into an [object](objects) followed by [publish](publishing) it. 

```bash
abcli select <object-name>
# vanwatch discover vancouver
vanwatch ingest vancouver
abcli publish . random_url
```

also see: [[abstraction]].