# 1. Décorateurs (PY2-1)
## Que sont les décorateurs ?
Les décorateurs sont une fonctionnalité puissante de Python qui permet de modifier ou d'étendre le comportement d'une fonction sans modifier son code source.
## Pourquoi c'est important :
Comprendre les décorateurs permet d'obtenir un code propre, modulaire et réutilisable, en particulier dans les projets complexes.

## En voici un exemple :

```
# Define a decorator that logs the execution time of a function
import time

def timing_decorator(func):
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        print(f"{func.__name__} executed in {end_time - start_time:.4f} seconds")
        return result
    return wrapper

@timing_decorator
def slow_function():
    time.sleep(2)  # Simulate a long process
    print("Function completed!")

# Call the decorated function
slow_function()
```

Output:

```
Function completed!  
slow_function executed in 2.0001 seconds
```
## Explication :

Le décorateur de temps calcule et imprime la durée d'exécution de la fonction.
La syntaxe @timing_decorator intègre la fonction slow_function avec ce comportement.

# 2. Générateurs (PY2-2)
## Qu'est-ce qu'un générateur ?
Les générateurs constituent un moyen efficace d'itérer sur des données, car ils produisent des éléments un par un à l'aide du mot-clé yield, au lieu de tout charger en mémoire.
## Pourquoi c'est important :
Les générateurs sont essentiels à l'optimisation des performances, en particulier lorsque l'on travaille avec de grands ensembles de données ou des flux de données en temps réel.

## En voici un exemple :

```
# A generator to yield even numbers up to n
def even_numbers(n):
    for i in range(n):
        if i % 2 == 0:
            yield i  # Yield values one by one

# Use the generator
for num in even_numbers(10):
    print(num)
```
Output:

```
0
2
4
6
8
```
## Explication :

Le mot-clé yield génère des valeurs à la demande, ce qui permet d'économiser de la mémoire par rapport au renvoi d'une liste complète.
# 3. Fonctions Lambda (PY2-3)
## Qu'est-ce qu'une fonction lambda ?
Les fonctions lambda sont de petites fonctions anonymes définies à l'aide du mot-clé lambda. Elles sont principalement utilisées pour des opérations simples pour lesquelles il ne serait pas nécessaire d'écrire une fonction complète.
## Pourquoi c'est important :
Les fonctions lambda favorisent un code concis et lisible pour les tâches simples.

## En voici un exemple :

```
# Use lambda to sort a list of dictionaries by age
people = [{"name": "Alice", "age": 25}, {"name": "Bob", "age": 20}, {"name": "Eve", "age": 30}]

# Sort by 'age' using lambda
sorted_people = sorted(people, key=lambda person: person['age'])

print(sorted_people)
```
Output:

```
[{'name': 'Bob', 'age': 20}, {'name': 'Alice', 'age': 25}, {'name': 'Eve', 'age': 30}]
```
## Explication :

La fonction lambda extrait la clé « âge » pour le tri.
# 4. Filtres et Maps (PY2-4)
## Que sont les fonctions filter() et map() ?
filter() applique une fonction à une table itérative et renvoie uniquement les éléments qui remplissent une condition.
map() applique une fonction à chaque élément d'une table itérative et le transforme.
## Importance de l'outil :
Ces outils offrent une approche de programmation fonctionnelle en Python, permettant une manipulation propre et efficace des données.

## En voici un exemple :

```

numbers = [1, 2, 3, 4, 5, 6]

# Filter out even numbers
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))

# Square each number using map
squared_numbers = list(map(lambda x: x**2, numbers))

print("Even numbers:", even_numbers)
print("Squared numbers:", squared_numbers)
```
Output:


```
Even numbers: [2, 4, 6]
Squared numbers: [1, 4, 9, 16, 25, 36]
```
# 5. Expressions Régulières (PY2-5)
## Que sont les expressions régulières (Regex) ?
Les expressions régulières sont des séquences de caractères qui définissent des modèles de recherche, utilisés pour la correspondance, l'analyse et la manipulation de chaînes de caractères.
## Pourquoi c'est important :
Les expressions régulières sont un outil indispensable pour le traitement du texte, car elles constituent un moyen robuste de valider, de nettoyer et d'extraire des données.

## En voici un exemple :

```
import re

# Sample text
text = "My email is example@example.com and my phone is +1234567890."

# Extract email and phone number
email = re.search(r'\S+@\S+', text)
phone = re.search(r'\+\d+', text)

print("Email:", email.group())
print("Phone:", phone.group())
```
Output:

```
Email: example@example.com  
Phone: +1234567890
```
## Explication :

La fonction re.search() utilise des expressions régulières pour extraire des motifs.