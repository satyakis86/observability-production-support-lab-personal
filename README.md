observability-production-support-lab/
│
├── README.md
│
├── architecture/
│   ├── system-architecture.png
│   ├── monitoring-architecture.png
│   └── data-flow-diagram.png
│
├── app/
│   ├── Dockerfile
│   ├── app.py
│   ├── requirements.txt
│   └── README.md
│
├── database/
│   ├── docker-compose.yml
│   ├── schema.sql
│   └── README.md
│
├── observability/
│   ├── datadog/
│   │   ├── agent-installation.md
│   │   ├── apm-configuration.md
│   │   ├── log-collection.md
│   │   ├── dashboards.md
│   │   └── alerts.md
│   │
│   ├── synthetic-monitoring/
│   │   └── health-checks.md
│   │
│   └── screenshots/
│       ├── apm-traces.png
│       ├── latency-dashboard.png
│       ├── error-rate-alert.png
│       └── infra-metrics.png
│
├── runbooks/
│   ├── high-latency.md
│   ├── application-crash.md
│   ├── database-slow-queries.md
│   └── cpu-memory-saturation.md
│
├── incidents/
│   ├── INC-001-high-latency.md
│   ├── INC-002-application-crash.md
│   └── INC-003-cpu-spike.md
│
├── rca/
│   ├── RCA-001-high-latency.md
│   ├── RCA-002-application-crash.md
│   └── RCA-003-resource-exhaustion.md
│
├── metrics/
│   ├── slo-sla-definitions.md
│   ├── mttr-mtbf.md
│   └── alert-noise-reduction.md
│
├── automation/
│   ├── alert-simulation.sh
│   ├── load-generator.py
│   └── chaos-testing.md
│
├── security/
│   ├── secrets-management.md
│   └── access-control.md
│
├── ci-cd/
│   └── pipeline-overview.md
│
└── docs/
    ├── setup-guide.md
    ├── troubleshooting.md
    └── lessons-learned.md
