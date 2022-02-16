To create a new feature branch from an existing sprint branch:

```
$ git checkout -b new_feature sprint-01
```

This is equivalent to running:

```
$ git checkout sprint-01
$ git branch new_feature
$ git checkout new_feature
```

More Git branching basics can be found in [this guide](https://stackoverflow.com/a/63418267/4298546).