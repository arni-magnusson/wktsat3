# This week

## qcTAF functions to rename

### From

```
qc.all.scripts.exist
qc.any.scripts.exist
```

### To

```
qc.script.exists.all
qc.script.exists.any
```

## qcTAF package help page

Divide into three sections:

1. Checks before running
2. Checks after running
3. Functions that have been renamed

## qcTAF new functions

**1. script exists**

`qc.script.exists`

*Examples*

```
qc.script.exists("data")
qc.script.exists("model")
qc.script.exists("output")
qc.script.exists("report")
```

**2. script contains mkdir**



## qcTAF redesign

Some TAF workflows produce subdirectories and write files such as:

```
model/assessment/results.rds
report/assessment/biomass.png
```

QC checks should support nested directory trees.
