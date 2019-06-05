# Git Workflows
## Feature Branches
### Create feature-branch in Fork from current upstream/master

* **Approach A**
```bash
git fetch https://github.com/hyrise/hyrise.git master
git checkout -b <FEATURE_BRANCH_NAME>
```

* **Approach B**
```bash
# Add hyrise/hyrise as a new remote (only once)
git remote add upstream https://github.com/hyrise/hyrise.git
# Create the feature-branch
git fetch upstream
git checkout -b <FEATURE_BRANCH_NAME> upstream/master
```