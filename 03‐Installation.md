
# Installation

Voici les étapes pour installer et configurer le projet sur votre machine.

### 1. Cloner le dépôt

Clonez ce dépôt en utilisant la commande suivante :

```bash
git clone https://github.com/your-username/monte-carlo-option-pricing.git
cd monte-carlo-option-pricing
```

### 2. Créer un répertoire de build

Créez un répertoire `build` pour séparer les fichiers source des fichiers générés par la compilation :

```bash
mkdir build
cd build
```

### 3. Exécuter CMake

Lancez CMake pour configurer le projet et générer les fichiers nécessaires à la compilation :

```bash
cmake ..
```

### 4. Compiler le projet

Après avoir configuré le projet avec CMake, compilez-le avec la commande `make` :

```bash
make
```

Cela générera l'exécutable `monte_carlo_option_pricing` dans le répertoire `build`.

