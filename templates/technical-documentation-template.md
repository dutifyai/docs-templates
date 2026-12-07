# [System name]: technical documentation

Owner: [Team or name]    Status: [Draft / Current / Deprecated]
Last updated: [YYYY-MM-DD]    Repository: [Link]

## 1. Overview
What it does: [two sentences]
Who uses it: [teams, customers, other services]
Related docs: [Links]

## 2. Architecture
```mermaid
flowchart LR
  Client[Client] --> API[API service]
  API --> DB[(Database)]
  API --> Queue[Job queue]
  Queue --> Worker[Worker]
```

| Component | Responsibility | Tech | Owner |
| --- | --- | --- | --- |
| [Component] | [What it does] | [Language, framework] | [Team] |

## 3. Getting started
Prerequisites: [runtime and version, access you need]

```bash
git clone [repository URL]
cd [folder]
[install command]
[run command]
```

Check it works: [URL to open or command to run, and what you should see]

## 4. Configuration
| Variable | Required | Default | What it does |
| --- | --- | --- | --- |
| [NAME] | [Yes/No] | [Value] | [Description] |

## 5. Interfaces
| Method | Path or topic | What it does | Auth |
| --- | --- | --- | --- |
| [GET] | [/resource] | [Description] | [Key, token, none] |

## 6. Data
- Stores: [database, bucket, cache] - [what lives where]
- Schema: [link]
- Retention and backups: [policy]

## 7. Deploy and operate
- Environments: [dev, staging, production]
- How to deploy: [steps or pipeline link]
- Monitoring: [dashboard link]
- Alerts and on-call: [who is paged, for what]

## 8. Troubleshooting
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| [What you see] | [Why] | [What to do] |

## 9. Decisions
| Date | Decision | Why | Link |
| --- | --- | --- | --- |
| [YYYY-MM-DD] | [What was decided] | [Reason] | [ADR or discussion] |

## 10. Changelog
| Version | Date | Change |
| --- | --- | --- |
| [1.0] | [YYYY-MM-DD] | [What changed] |
