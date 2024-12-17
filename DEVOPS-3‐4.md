# DEVOPS-3: Utiliser un workflow permettant le travail collaboratif en parallèle sur le gestionnaire de code source
## Qu'est-ce que la collaboration autour du code source ?
Des outils tels que Git permettent aux équipes de travailler en parallèle en utilisant des flux de travail tels que :
GitFlow : un modèle de ramification qui sépare les fonctionnalités, les correctifs et les versions.
GitHub Flow : un flux de travail simplifié axé sur les demandes d'extraction et les révisions de code.
## Pourquoi c'est important :
Les flux de travail collaboratifs garantissent la qualité du code et rationalisent le travail d'équipe, en particulier dans les grands projets.
### Voici un exemple de flux de travail Git simple (GitHub Flow) :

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
## Explication :

Ce flux de travail suit le processus standard de GitHub Flow : branch, commit, push, et ouverture d'une pull request.

# DEVOPS-4: Automatiser une ou plusieurs étapes du cycle DevOps (CI/CD)
## Qu'est-ce que la CI/CD ?
Intégration continue (CI) : Les développeurs fusionnent fréquemment les modifications de code dans un référentiel partagé, où des constructions et des tests automatisés sont exécutés.
Livraison/déploiement continus (CD) : Les modifications apportées au code sont automatiquement déployées dans des environnements de production ou de mise en scène.
## Pourquoi c'est important :
L'automatisation de ces processus réduit les erreurs, augmente la vitesse de livraison et garantit un déploiement fiable des logiciels.
### Cet exemple utilise les actions GitHub pour automatiser un pipeline CI Python simple.

Créez un fichier .github/workflows/ci.yml :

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

## Explication :

Le flux de travail s'exécute sur les événements de requête push ou pull.
Il vérifie le code, configure Python, installe les dépendances et exécute les tests en utilisant unittest.
GitHub Actions automatise ce processus de CI à chaque fois que des changements sont poussés vers le dépôt.