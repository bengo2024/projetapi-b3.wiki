# Installation

## Prérequis

- Python 3.11 ou supérieur
- Git
- Un compte GitHub

## Étapes

### 1. Cloner le dépôt

\`\`\`bash
git clone https://github.com/bengo2024/projetapi-b3.git
cd projetapi-b3
git switch develop
\`\`\`

### 2. Créer un environnement virtuel

**Windows :**
\`\`\`bash
python -m venv venv
venv\Scripts\activate
\`\`\`

**Linux/Mac :**
\`\`\`bash
python3 -m venv venv
source venv/bin/activate
\`\`\`

### 3. Installer les dépendances

\`\`\`bash
pip install -r requirements.txt
pip install black flake8 isort pre-commit
pre-commit install
\`\`\`

### 4. Vérifier l'installation

\`\`\`bash
python -m uvicorn main:app --reload
\`\`\`

Ouvrez http://localhost:8000/docs