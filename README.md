# AllWell

Camera-free routine monitoring for older people living alone and children who are home alone. Sensors learn the daily routine and the family is told when it breaks. IoT and Cloud Computing project.

## Documents
- [Business context](BUSINESS_CONTEXT.md) - Task #1: problem, idea, use cases, user stories
- [Project tasks](docs/PROJECT_TASKS.md) - the 10 project tasks from Blackboard, with notes
- [Architecture](docs/architecture/) - Task #2: C4 diagrams

## Architecture (Task #2)

The diagrams are made with [LikeC4](https://likec4.dev) (C4 model as code). The source is in [`architecture/`](architecture/) (`model.c4`, `views.c4`, `deployment.c4`, `spec.c4`).

**Online (link only):** https://berkayr.github.io/IoT-and-Cloud-Computing-laboratory-Project/ (business context + interactive diagrams). The site is rebuilt from the `gh-pages` branch.

**Interactive version (offline):** download [`docs/architecture/allwell-architecture.html`](docs/architecture/allwell-architecture.html) and open it in a browser (works offline). Hover over an element to see its description, click a container to go one level down.

To run it from the source:

```
cd architecture
npm install
npx likec4 start
```

### 1. System Context
![System Context](docs/architecture/png/index.png)

### 2. Containers
![Containers](docs/architecture/png/containers.png)

### 3. Components of the backend
![Components](docs/architecture/png/backend.png)

### 4. Scenario: the routine breaks
![Scenario](docs/architecture/png/missed-routine.png)

### 5. Deployment on Azure
![Deployment](docs/architecture/png/production.png)
