# Exemples d'utilisation

## Avec curl

### Créer un projet
\`\`\`bash
curl -X POST http://localhost:8000/projects \
  -H "Content-Type: application/json" \
  -d '{
    "studentName": "Alice Dupont",
    "course": "Versionning Git",
    "githubUrl": "https://github.com/alice/projet"
  }'
\`\`\`

### Lister tous les projets
\`\`\`bash
curl http://localhost:8000/projects
\`\`\`

### Obtenir un projet par ID
\`\`\`bash
curl http://localhost:8000/projects/1
\`\`\`

### Noter un projet
\`\`\`bash
curl -X PUT http://localhost:8000/projects/1/grade \
  -H "Content-Type: application/json" \
  -d '{"grade": 18.5}'
\`\`\`

### Supprimer un projet
\`\`\`bash
curl -X DELETE http://localhost:8000/projects/1
\`\`\`

### Filtrer par cours
\`\`\`bash
curl http://localhost:8000/projects/course/Versionning%20Git
\`\`\`

## Avec Swagger UI

1. Démarrez le serveur : \`uvicorn main:app --reload\`
2. Ouvrez http://localhost:8000/docs
3. Testez les endpoints directement dans l'interface