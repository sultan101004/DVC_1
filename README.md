# DVC Data Versioning Demo

This repository demonstrates how to use DVC (Data Version Control) for versioning datasets and reverting changes using hashes.

## What is DVC?

DVC is a version control system for data science and machine learning projects. It helps you:
- Track and version your datasets
- Reproduce experiments
- Collaborate on data science projects
- Manage large files efficiently

## Demo Overview

This demo shows:
1. **Data Versioning**: How to track different versions of datasets
2. **Hash-based Reverting**: How to revert to previous data versions using hashes
3. **Git Integration**: How DVC works with Git for complete project versioning

## Repository Structure

```
├── data/
│   ├── sample_dataset_v1.csv      # Initial dataset (5 records)
│   ├── sample_dataset_v1.csv.dvc  # DVC metadata for v1
│   ├── sample_dataset_v2.csv      # Updated dataset (7 records)
│   ├── sample_dataset_v2.csv.dvc  # DVC metadata for v2
│   └── sample_dataset_v3.csv      # Future dataset (9 records)
├── .dvc/                          # DVC configuration
└── README.md                      # This file
```

## Demo Steps

### 1. Initial Setup
```bash
# Initialize DVC
dvc init

# Add first dataset version
dvc add data/sample_dataset_v1.csv
git add data/sample_dataset_v1.csv.dvc data/.gitignore
git commit -m "Add initial dataset version v1"
```

### 2. Data Versioning
```bash
# Add second dataset version
dvc add data/sample_dataset_v2.csv
git add data/sample_dataset_v2.csv.dvc
git commit -m "Add dataset version v2 with additional records"
```

### 3. Hash Information
Each dataset version has a unique hash:
- **Version 1**: `md5: eb5d61a38c4221b55035d468e2385058`
- **Version 2**: `md5: 384443d4af0b75e364457091cc03bdd7`

### 4. Reverting Using Hashes
```bash
# Checkout previous commit
git checkout <previous-commit-hash>

# Restore data to match that commit
dvc checkout

# Return to latest version
git checkout master
dvc checkout
```

## Key DVC Commands Demonstrated

| Command | Purpose |
|---------|---------|
| `dvc init` | Initialize DVC repository |
| `dvc add <file>` | Track file with DVC |
| `dvc checkout` | Restore data to match current Git commit |
| `dvc status` | Check status of tracked files |
| `git log --oneline` | View commit history |

## Hash-based Versioning Benefits

1. **Data Integrity**: MD5 hashes ensure data hasn't been corrupted
2. **Efficient Storage**: DVC only stores unique data once
3. **Reproducibility**: Exact data versions can be restored
4. **Collaboration**: Team members can sync exact data versions

## Sample Data

The demo uses employee datasets with different versions:
- **v1**: 5 employees
- **v2**: 7 employees (added 2 new records)
- **v3**: 9 employees (added 2 more records)

## Getting Started

1. Clone this repository
2. Install DVC: `pip install dvc`
3. Run `dvc checkout` to restore data files
4. Explore the `.dvc` files to see hash information

## Learn More

- [DVC Documentation](https://dvc.org/doc)
- [DVC Tutorial](https://dvc.org/doc/tutorial)
- [DVC Best Practices](https://dvc.org/doc/user-guide/best-practices)

---

**Note**: This demo shows how DVC tracks data versions using hashes and enables easy reverting to previous states, making data science workflows more reproducible and collaborative.
