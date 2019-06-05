# Git Workflows
## Feature Branches
### Create feature-branch in Fork from current upstream/master

* **Approach A**
```git
git fetch https://github.com/hyrise/hyrise.git master
git checkout -b <FEATURE_BRANCH_NAME>
```

* **Approach B**

Add a hyrise/hyrise as a new remote (only once)
```git
git remote add upstream https://github.com/hyrise/hyrise.git
```
Create feature-branch
```
git fetch upstream
git checkout -b <FEATURE_BRANCH_NAME> upstream/master
```