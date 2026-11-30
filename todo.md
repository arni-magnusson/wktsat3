# This week

## qcTAF functions to rename

### From

```
qc.all.scripts.exist
qc.any.scripts.exist
```

### To

```
qc.scripts.exist.all
qc.scripts.exist.any
```

### Add

`qc.scripts.exist`

**Example**

```
qc.scripts.exist("data")
qc.scripts.exist("model")
qc.scripts.exist("output")
qc.scripts.exist("report")
```

## qcTAF package help page

Divide into three sections:

1. Checks before running
2. Checks after running
3. Functions that have been renamed
