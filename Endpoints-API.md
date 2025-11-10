# Endpoints API

## Base URL

\`http://localhost:8000\`

## Endpoints disponibles

### 1. POST /projects
**Soumettre un nouveau projet**

**Request Body :**
\`\`\`json
{
  "studentName": "Alice Dupont",
  "course": "Versionning Git",
  "githubUrl": "https://github.com/alice/projet"
}
\`\`\`

**Response (201) :**
\`\`\`json
{
  "id": 1,
  "studentName": "Alice Dupont",
  "course": "Versionning Git",
  "githubUrl": "https://github.com/alice/projet",
  "grade": null
}
\`\`\`

---

### 2. GET /projects
**Lister tous les projets**

**Response (200) :**
\`\`\`json
[
  {
    "id": 1,
    "studentName": "Alice Dupont",
    "course": "Versionning Git",
    "githubUrl": "https://github.com/alice/projet",
    "grade": 18.5
  }
]
\`\`\`

---

### 3. GET /projects/{id}
**Obtenir un projet par ID**

**Response (200) :**
\`\`\`json
{
  "id": 1,
  "studentName": "Alice Dupont",
  "course": "Versionning Git",
  "githubUrl": "https://github.com/alice/projet",
  "grade": 18.5
}
\`\`\`

**Response (404) :**
\`\`\`json
{
  "detail": "Project not found"
}
\`\`\`

---

### 4. PUT /projects/{id}/grade
**Noter un projet**

**Request Body :**
\`\`\`json
{
  "grade": 18.5
}
\`\`\`

**Response (200) :**
\`\`\`json
{
  "id": 1,
  "studentName": "Alice Dupont",
  "course": "Versionning Git",
  "githubUrl": "https://github.com/alice/projet",
  "grade": 18.5
}
\`\`\`

---

### 5. DELETE /projects/{id}
**Supprimer un projet**

**Response (204) :** No Content

**Response (404) :**
\`\`\`json
{
  "detail": "Project not found"
}
\`\`\`

---

### 6. GET /projects/course/{courseName}
**Filtrer par cours**

**Exemple :** \`GET /projects/course/Versionning%20Git\`

**Response (200) :**
\`\`\`json
[
  {
    "id": 1,
    "studentName": "Alice Dupont",
    "course": "Versionning Git",
    "githubUrl": "https://github.com/alice/projet",
    "grade": 18.5
  }
]
\`\`\`