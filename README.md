# AllWell

Our group project for an IoT and Cloud Computing lab (2026/27).

AllWell watches the daily routine of someone who is alone at home (an older parent, or a kid after school) with simple motion and door sensors, no camera. If something that normally happens does not happen, the family gets a message.

## Documents
- [Business context](BUSINESS_CONTEXT.md) - Task #1: problem, idea, use cases, user stories
- [Project tasks](docs/PROJECT_TASKS.md) - the 10 project tasks from Blackboard, with notes
- [Architecture](docs/architecture/) - Task #2: C4 diagrams

## Architecture (Task #2)

The two required diagrams: [System Context](docs/architecture/png/1-system-context.png) and [Container](docs/architecture/png/2-container.png). Diagrams 3-5 are extra.

We wrote the diagrams as code with [LikeC4](https://likec4.dev), so when we change something we change it once and all views update. Source: [`architecture/`](architecture/).

Interactive version: https://berkayr.github.io/IoT-and-Cloud-Computing-laboratory-Project/architecture/ (hover over a box to see more, click the backend to see its modules). The same file is in [`docs/architecture/allwell-architecture.html`](docs/architecture/allwell-architecture.html) if you want to open it offline.

To run it locally:

```
cd architecture
npm install
npx likec4 start
```

### 1. System Context
![System Context](docs/architecture/png/1-system-context.png)

### 2. Containers
![Containers](docs/architecture/png/2-container.png)

### 3. Components of the backend
![Components](docs/architecture/png/3-backend-components.png)

### 4. Scenario: the routine breaks
![Scenario](docs/architecture/png/4-scenario-routine-breaks.png)

### 5. Deployment on Azure
![Deployment](docs/architecture/png/5-deployment-azure.png)
