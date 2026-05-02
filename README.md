# Taller CI/CD — Jenkins local

Pipeline CI/CD con Jenkins corriendo en Docker, monitoreando el repo
[taller-cicd-pipeline](https://github.com/DakyLabs/taller-cicd-pipeline) localmente.

---

## Estructura

```
taller-cicd-jenkins/
├── docker-compose.yml  → levanta Jenkins
├── Jenkinsfile         → define el pipeline
└── README.md           → este archivo
```

---

## Requisitos

- Docker Desktop instalado
- Repo `taller-cicd-pipeline` clonado en la carpeta hermana:

```
lab-ci-cd-politecnica/
├── unir-test-master/       ← repo de la app
└── taller-cicd-jenkins/    ← este repo
```

---

## Inicio rápido

### 1. Levantar Jenkins

```bash
docker-compose up -d
```

Jenkins disponible en: **http://localhost:8090**

### 2. Obtener la contraseña inicial

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### 3. Configurar Jenkins

1. Abre http://localhost:8090
2. Pega la contraseña inicial
3. Instala los plugins sugeridos
4. Crea usuario admin
5. Clic en **New Item** → **Pipeline** → nombre: `taller-cicd`
6. En **Pipeline** → **Definition** → `Pipeline script from SCM`
7. **SCM** → `Git` → Repository URL: `file:///home/repo`
8. **Branch** → `*/main`
9. **Script Path** → `Jenkinsfile` (apunta al Jenkinsfile de ESTE repo)
10. Guardar

### 4. Configurar polling (detección automática de cambios)

En la configuración del job:
- **Build Triggers** → marcar **Poll SCM**
- Schedule: `* * * * *` (cada minuto)

---

## Flujo de ramas

```
feature/mi-cambio  →  Pull Request  →  main
       │                   │              │
  desarrollador       Jenkins corre    solo código
  trabaja aquí        el pipeline      aprobado
```

### Crear una rama feature

```bash
cd ../unir-test-master
git checkout -b feature/mi-cambio
# hacer cambios
git commit -m "mi cambio"
git checkout main
git merge feature/mi-cambio
```

Jenkins detecta el nuevo commit en `main` y corre el pipeline automáticamente.

---

## El pipeline

| Stage | Comando | Si falla |
|-------|---------|----------|
| Build | `make build` | STOP |
| Pruebas Unitarias | `make test-unit` | STOP |
| Pruebas BDD | `make test-behavior` | STOP |
| Pruebas API | `make test-api` | STOP |
| Análisis de Calidad | `make pylint` | STOP |
| Despliegue | `make server` | Solo si todo verde y rama main |

---

## Demostración del taller

### Escenario 1 — Todo funciona

```bash
# En unir-test-master
git checkout -b feature/mejora
# hacer un cambio válido
git commit -m "mejora válida"
git checkout main
git merge feature/mejora
# Jenkins detecta → pipeline verde → app desplegada
```

### Escenario 2 — Bug que bloquea el despliegue

```bash
# En unir-test-master
git checkout -b feature/bug
# introducir un bug en app/calc.py
git commit -m "cambio con bug"
git checkout main
git merge feature/bug
# Jenkins detecta → test-unit FALLA → pipeline rojo → NO se despliega
```

### Escenario 3 — Corrección del bug

```bash
# corregir el bug
git commit -m "fix: corrijo el bug"
# Jenkins detecta → pipeline verde → app desplegada
```

---

## Detener Jenkins

```bash
docker-compose down
```
