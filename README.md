## Overview

This repository contains an anonymized artifact for a submission to ATVA.

It includes the implementation, benchmarks, and scripts required to reproduce the experimental results.  
All identifying information has been removed for double-blind review.

---

## Building

```
mkdir build
cd build
cmake ..
make
```

Binary:
```
./build/bin/benchmarks
```

---

## Quick Test

```
./build/bin/benchmarks --bench max_multi --size 4
```

---

## Reproducing Results

```
./ext/get_files.sh
```

To reduce runtime, edit:
```
SIZE_MAX=5
```

---

## Output

Results:
```
out/benchmarks_<date>/
```

CSV:
```
./ext/generate_csv.sh out/benchmarks_<date>/stats/header.csv
```

Output file:
```
out/benchmarks_<date>/stats/results.csv
```

---

## Notes

A legacy Docker setup is available under `docker/` but is not required.
