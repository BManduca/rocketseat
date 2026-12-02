# Entendendo a relação entre as Ferramentas na Prática

## Etapas de Desenvolvimento

![Etapas de desenvolvimento](./assets/etapas_desenvolvimento_pic.png)

- Para realizar o deslocamento todo o código em si, para um cluster Kubernetes ou para qualquer outra estrutura, se eu não tiver a infraestrutura provisionada.
  - Eu moveria o que? Para onde? Como?
  - Antes de qualquer trabalho automatizado, qualquer trabalho relacionado a DevOps, é necessário vir com infraestrutura.
- O que é uma infraestrutura?
  - Se eu vou rodar um cluster Kubernetes, preciso subir um cluster Kubernetes
  - Se eu vou rodar uma máquina, eu já subo uma máquina
  - Já preparo toda minha parte de Secret Manager
  - Preparo toda a parte de IAM(Identidade)
    - Aonde teremos roles, policies e assim, por diante.

```mermaid
flowchart LR
    OPS[OPS] --> I[Infraestrutura]
    I --> CL[CLOUD]
    CL --> SV1(AWS, Google Cloud)
    CL --> SV2(Azure, OCI e Outros)

    I --> IAC[IAC / Configurações]
    IAC --> SV3(Terraform, Pulumi)
    IAC --> SV4(Ansible, Chef, Puppet)
    I --> OTRS[Outros]
    OTRS --> SV5(Banco de dados / LB)
    OTRS --> SV6(Vault / IAM)
    OTRS --> SV7("OIDC (Login Único)")

    OPS --> RLD[Release + Deploy]
    RLD --> RL[Release]
    RL --> FT(Feature Toogle)
    RLD --> CTN[Containers]
    CTN --> DCR(Docker)
    CTN --> K8S(Kubernetes)
    CTN --> OPNS(Openshift)

    OPS --> OTRS2[Outros]
    OTRS2 --> HLM[Helm]
    OTRS2 --> KSTE[Kustomize]
    OPS --> CI[CI/CD]
    OPS --> GOPS[GitOps]

    OPS --> MNTR[Monitor]
    MNTR --> MET[Metricas]
    MNTR --> GRA[Grafana]
    MET --> PMTH[Prometheus]
    MET --> ZBX[Zabbix]
    MNTR --> LOG[Logs]
    LOG --> ELK[ELK]
    LOG --> SPK[Splunk]
    LOG --> GRLG[Graylog]
    MNTR --> TRCE[Trace]
    TRCE --> JGR[Jaeger]
    TRCE --> OPNT[Open Telemetry]
    MNTR --> APM[APM]
    APM --> DNTE[Dynatrace]
    APM --> DTDG[Datadog]




    style CL fill:#e3f2fd,stroke:#64b5f6,stroke-width:2px,color:#000000
    style IAC fill:#e3f2fd,stroke:#64b5f6,stroke-width:2px,color:#000000
    style OTRS fill:#F0AE7B,stroke:#FF7000,stroke-width:2px,color:#000000
    style RLD fill:#e1bee7,stroke:#ba68c8,stroke-width:2px,color:#000000
    style RL fill:#B4D6EF,stroke:#338BCD,stroke-width:2px,color:#000000
    style CTN fill:#B4D6EF,stroke:#338BCD,stroke-width:2px,color:#000000
    style OTRS2 fill:#F0AE7B,stroke:#FF7000,stroke-width:2px,color:#000000
    style CI fill:#e1bee7,stroke:#ba68c8,stroke-width:2px,color:#000000
    style GOPS fill:#e1bee7,stroke:#ba68c8,stroke-width:2px,color:#000000
    style MET fill:#F0AE7B,stroke:#FF7000,stroke-width:2px,color:#000000
    style LOG fill:#F0AE7B,stroke:#FF7000,stroke-width:2px,color:#000000
    style TRCE fill:#F0AE7B,stroke:#FF7000,stroke-width:2px,color:#000000
    style APM fill:#F0AE7B,stroke:#FF7000,stroke-width:2px,color:#000000

    click ZBX "https://www.zabbix.com/" _blank
    click PMTH "https://prometheus.io/" _blank
    click SPK "https://www.splunk.com/en_us/download/observability-cloud-free-edition.html" _blank
    click GRLG "https://graylog.org/" _blank
    click JGR "https://www.jaegertracing.io/" _blank
    click OPNT "https://opentelemetry.io/" _blank
    click DNTE "https://www.dynatrace.com/monitoring/technologies/opentelemetry/?gad_source=1&gad_campaignid=10581078688" _blank
    click DTDG "https://www.datadoghq.com/" _blank
```
