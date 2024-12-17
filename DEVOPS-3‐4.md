# DEVOPS-3: Utiliser un workflow permettant le travail collaboratif en parallèle sur le gestionnaire de code source
Here’s an example of a simple Git workflow (GitHub Flow):

```
# Step 1: Clone the repository
git clone https://github.com/user/project.git
cd project

# Step 2: Create a feature branch
git checkout -b feature-new-functionality

# Step 3: Make changes and commit
echo "print('Hello, DevOps!')" > new_file.py
git add new_file.py
git commit -m "Add new functionality"

# Step 4: Push the branch to remote
git push origin feature-new-functionality

# Step 5: Create a Pull Request on GitHub
```
Explanation:

This workflow follows the standard GitHub Flow process: branch, commit, push, and open a pull request.

# DEVOPS-4: Automatiser une ou plusieurs étapes du cycle DevOps (CI/CD)
This example uses GitHub Actions to automate a simple Python CI pipeline.

Create a .github/workflows/ci.yml file:

```
name: Python CI

on: [push, pull_request]  # Trigger on push and pull request events

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Set up Python
      uses: actions/setup-python@v3
      with:
        python-version: '3.10'

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt

    - name: Run tests
      run: |
        python -m unittest discover tests
```

Explanation:

The workflow runs on push or pull request events.
It checks out the code, sets up Python, installs dependencies, and runs tests using unittest.
GitHub Actions automates this CI process whenever changes are pushed to the repository.