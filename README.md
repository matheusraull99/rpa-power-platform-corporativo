# RPA Microsoft Power Platform — Corporativo

Repositório de **soluções low-code/no-code Microsoft** para automação corporativa, cobrindo o stack completo:

- **Power Automate** (Cloud + Desktop) — orquestração de fluxos
- **Power Apps** — interface pro usuário disparar e acompanhar bots
- **Copilot Studio** — chatbot/agente que aciona fluxos via linguagem natural
- **Dataverse** — banco gerenciado pra estado e histórico

> Este repo versiona **as solutions exportadas** (formato Microsoft) + documentação de arquitetura. Power Platform é primariamente visual — o código complementa, não substitui o estúdio.

## Arquitetura corporativa típica

```
Usuário ──► Power App / Copilot Studio (chat)
                    │
                    │ HTTP / connector
                    ▼
            Power Automate Flow
                    │
        ┌───────────┼────────────┐
        ▼           ▼            ▼
   Dataverse   SQL Server    SharePoint
   (estado)    (legado)      (arquivos)
                    │
                    ▼
        Power Automate Desktop
        (legado: SAP, TOTVS, browser)
```

## Estrutura

```
power-automate/
├── flows/
│   ├── aprovacao-pedido.json           # exportado via "Export → Package (.zip)" -> flow JSON
│   ├── ingestao-bitrix-deals.json
│   └── README.md
└── desktop/
    └── extracao-relatorio-sap.txt      # Power Automate Desktop UI flow (notação PAD)

power-apps/
├── solution.zip.README.md              # como exportar/importar canvas app
├── canvas-app-screens.md               # documentação das telas
└── formulas/                           # snippets Power Fx
    └── filtros-galeria.pfx

copilot-studio/
├── topicos/
│   ├── consultar-status-pedido.yaml
│   └── abrir-ticket-suporte.yaml
└── docs/
    └── arquitetura-agente.md

dataverse/
├── tables/
│   ├── RpaJob.json                     # schema de tabela
│   └── RpaJobLog.json
└── solution-manifest.xml

docs/
├── arquitetura.md
├── alm-application-lifecycle.md        # solutions managed vs unmanaged, environments
└── governance.md                       # CoE Starter Kit, DLP, capacity
```

## Power Automate — Fluxo "Aprovação de Pedido"

Cenário: pedido entra no Bitrix24 → fluxo lê via webhook → solicita aprovação ao gerente via Teams → grava decisão no Dataverse → notifica solicitante.

**Triggers e ações principais**:

| Step | Ação | Connector |
|---|---|---|
| 1 | When HTTP request received | Request |
| 2 | Get item details | HTTP (Bitrix24 REST) |
| 3 | Start approval | Approvals |
| 4 | Condition: Approve / Reject | - |
| 5 | Update Dataverse row | Microsoft Dataverse |
| 6 | Post message | Microsoft Teams |
| 7 | Response | Request |

Exportar do Make.powerautomate.com → **Export → Package (.zip)**. O `definition.json` interno está em `power-automate/flows/aprovacao-pedido.json`.

## Power Apps — App "Painel RPA"

App Canvas com 3 telas:

1. **Lista de jobs** — Gallery com `Filter(rpa_jobs, status = "running")`
2. **Detalhe do job** — Form com `LookUp` por ID, exibe logs e link pra screenshot
3. **Novo job** — botão dispara `'PowerAutomate.EnfileirarJob'.Run(bot, payload)`

Power Fx típico em `formulas/filtros-galeria.pfx`:

```powerfx
SortByColumns(
    Filter(
        rpa_jobs,
        StartsWith(Title, txtBusca.Text),
        StatusFiltro.Selected.Value in [Status]
    ),
    "createdAt",
    Descending
)
```

## Copilot Studio — Tópico "Consultar Status do Pedido"

Trigger phrases:
- "qual o status do meu pedido"
- "cadê meu pedido"
- "pedido número {número}"

Fluxo do tópico:

```
1. Captura entidade Number do usuário
2. Chama action (Power Automate flow "GetPedidoStatus")
3. Recebe { status, prazo, etapa_atual }
4. Renderiza Adaptive Card
5. Pergunta: "deseja ser notificado quando andar de etapa?"
6. Se sim → escreve linha em DataverseSubscriptions
```

Estrutura YAML em `copilot-studio/topicos/consultar-status-pedido.yaml`.

## Dataverse — Tabelas

**RpaJob**:

| Coluna | Tipo | Notas |
|---|---|---|
| name | text | Nome do bot |
| status | choice | queued / running / ok / failed |
| payload | text (multiline) | JSON serializado |
| started_on | datetime | |
| finished_on | datetime | |
| error_message | text | |
| owner_id | lookup → User | RBAC built-in |

**RpaJobLog** (1:N com RpaJob): log estruturado de etapas.

Schema completo em `dataverse/tables/`.

## ALM (Application Lifecycle Management)

Pipeline padrão Microsoft:

```
DEV environment → UAT environment → PROD environment
   │                  │                   │
   │ export unmanaged │ import managed    │ import managed
   │                  │                   │
   └──► Azure DevOps Pipeline (Power Platform Build Tools) ───►
```

- **Solutions unmanaged em DEV**: dev edita
- **Solutions managed em UAT/PROD**: só import, sem edição direta
- **Source control**: solution é exportada como pasta de YAMLs (`pac solution unpack`) — versionável no git
- **Build & Deploy**: tarefas oficiais "Power Platform" no Azure DevOps fazem export → unpack → commit → import target

Detalhado em `docs/alm-application-lifecycle.md`.

## Governance — pontos críticos

- **DLP (Data Loss Prevention)** policies separando conectores Business / Non-Business
- **Capacity monitoring** via CoE Starter Kit
- **Environment isolation**: DEV / UAT / PROD nunca compartilham connection references
- **Managed Identities** em vez de credenciais hardcoded

## O que esse repo **não** substitui

- O **Power Platform Studio** continua sendo onde se edita visualmente
- Este repo é **histórico + documentação + ALM**, não o app fonte ativo
- Para edição offline real, usar `pac` CLI (Power Platform CLI) e `pac solution clone/sync`
