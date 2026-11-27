# 🩺 Simulador de Agendamento Inteligente

> Plataforma fullstack de **triagem médica inteligente**: classifica a **especialidade** e a **urgência** de um paciente a partir dos sintomas informados, usando **roteamento híbrido em dois níveis** (Machine Learning rápido + fallback com LLM) para equilibrar velocidade, custo e precisão.

![Python](https://img.shields.io/badge/Python-FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![XGBoost](https://img.shields.io/badge/ML-XGBoost-EC6B23)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

**Versão:** 1.0.0

## 🎯 O problema

Em serviços de saúde, a triagem inicial costuma ser manual e lenta: o paciente descreve os sintomas, alguém decide para qual especialidade encaminhar e com que prioridade. Erros nessa etapa geram filas mal distribuídas e atrasos em casos urgentes.

## 💡 A solução

O paciente preenche um formulário de sintomas e o sistema decide automaticamente **para quem** e **com que urgência** encaminhar o caso, em poucos segundos:

1. Um modelo **XGBoost** classifica o caso. Se a confiança for **≥ 90%**, o resultado é aceito diretamente (rápido e sem custo de tokens).
2. Se a confiança for **< 90%**, o caso cai em um **fallback com LLM** (Gemini/OpenAI), que devolve uma classificação em **JSON estrito, validado com Pydantic**.
3. O ticket é salvo e aparece em um **Kanban** para os médicos da especialidade correspondente.

O resultado é um sistema que usa IA generativa **somente quando necessário**, reduzindo custo e latência sem abrir mão de qualidade.

---

## 🏗️ Arquitetura

**Monólito modular** (FastAPI + React) com **persistência poliglota**, escolhendo o banco certo para cada tipo de dado.

```mermaid
flowchart TD
    A["Paciente envia sintomas"] --> B["POST /triage/submit"]
    B --> C["Módulo triage"]
    C --> D["Módulo ML: feature engineering"]
    D --> E["XGBoost: predict_proba"]
    E --> F{"Confiança >= 90%?"}
    F -->|Sim| G["Aceita classificação do ML"]
    F -->|Não| H["Módulo assistant (LLM)"]
    H --> I["JSON estruturado + validação Pydantic"]
    G --> J["Resultado final"]
    I --> J
    J --> K["triage persiste ticket no MongoDB (status WAITING)"]
    K --> L["Médico vê o ticket no Kanban da sua especialidade"]
```

### Responsabilidade dos módulos

| Módulo | Responsabilidade |
|---|---|
| `auth` | Cadastro (paciente e médico), login, refresh, logout, sessões e RBAC |
| `triage` | Submissão do paciente, fila do médico, finalização de atendimento e **persistência do ticket** |
| `classification` | Feature engineering, inferência XGBoost e decisão de acionar o fallback, classificação via LLM com resposta estruturada, retry e falha segura ||


### Persistência poliglota

| Banco | O que guarda | Por quê |
|---|---|---|
| **PostgreSQL** | Usuários, credenciais e sessões de refresh token | Dados relacionais com garantias ACID |
| **MongoDB Atlas** | Tickets de triagem, texto livre e payloads de IA | Documentos flexíveis e dinâmicos |
| **Redis** | Rate limiting (SlowAPI) e fila de tarefas | Baixa latência |

---

## 🧰 Stack

| Camada | Tecnologias |
|---|---|
| **Frontend** | React, TypeScript, Tailwind CSS, Axios, React Router |
| **Backend** | Python, FastAPI, Pydantic, SQLAlchemy, Pytest |
| **Machine Learning** | XGBoost, Scikit-Learn (MinMaxScaler, StandardScaler, MultiLabelBinarizer, TfidfVectorizer) |
| **IA Generativa** | Gemini / OpenAI com saída estruturada |
| **Dados** | PostgreSQL, MongoDB Atlas, Redis |
| **Infra** | Docker Compose, GitHub Actions; deploy em Render (Fase 1) e AWS EC2 (Fase 2, planejada) |

---

## ✨ Decisões técnicas de destaque

- **Roteamento híbrido ML → LLM:** o modelo barato e rápido resolve os casos de alta confiança; a LLM entra só como segunda opinião. O limiar de 90% é aplicado sobre a probabilidade bruta, sem arredondamento.
- **Pipeline de features com artefatos pré-treinados:** severidade (`MinMaxScaler`), duração (`StandardScaler`), sintomas (`MultiLabelBinarizer`) e descrição (`TfidfVectorizer`) são concatenados em uma única matriz `X_final`. Os artefatos são carregados **uma vez no startup**, não a cada requisição.
- **Saída da LLM nunca é confiada às cegas:** a resposta é validada rigorosamente via Pydantic (`LLMClassificationSchema`) antes de ser repassada.
- **Resiliência:** em caso de timeout ou rate limit do provedor, há até **3 retentativas**; se todas falharem, o sistema aplica uma classificação segura (`CLINICA_GERAL` + `MEDIA`) para que **nenhum ticket do paciente seja perdido**.
- **Auditoria de custo:** o consumo de tokens da LLM é registrado.
- **Separação de responsabilidades (Clean Code / SOLID):** `router.py` só orquestra, `service.py` concentra a regra de negócio e `core/` isola banco e segurança. Os módulos `ml` e `assistant` **não** persistem o ticket; apenas o `triage` escreve no banco.
- **Finalização atômica de atendimentos:** a atualização do ticket é atômica, evitando que dois médicos finalizem o mesmo atendimento simultaneamente.

---

## 🔐 Segurança

- **JWT** de acesso com expiração curta (**15 min**).
- **Refresh Token opaco** em cookie `HttpOnly` + `Secure` + `SameSite=Strict`, nunca acessível via JavaScript.
- **Refresh Token Rotation:** a cada renovação o token anterior é revogado; apenas o **hash SHA-256** é persistido.
- **Senhas** com hash seguro e política de senha forte.
- **RBAC** (`patient` / `doctor`) validado no backend; o `role` e o `user_id` **nunca** vêm do cliente.
- **Access Token apenas em memória** no frontend (sem `localStorage`).
- **Rate limiting** (SlowAPI + Redis) contra abuso e para controle de custo de IA.
- **Respostas sanitizadas:** nenhum hash ou detalhe interno é exposto.
- Rotas internas de ML e LLM **não são expostas** ao frontend.

---

## 🔌 API

### Autenticação

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/auth/register` | Cadastro de paciente |
| `POST` | `/auth/register_doctor_endpoint` | Cadastro de médico (com especialidade) |
| `POST` | `/auth/login` | Login (access token no corpo, refresh em cookie) |
| `POST` | `/auth/refresh` | Renovação de sessão com rotação de token |
| `POST` | `/auth/logout` | Encerramento e revogação da sessão |

### Triagem

| Método | Rota | Perfil | Descrição |
|---|---|---|---|
| `POST` | `/triage/submit` | Paciente | Envia sintomas e recebe a classificação |
| `GET` | `/triage/queue` | Médico | Fila paginada de tickets `WAITING` da sua especialidade |
| `PATCH` | `/triage/{ticket_id}/finish` | Médico | Finaliza um atendimento (operação atômica) |

> Com o backend rodando, a documentação interativa (Swagger) fica disponível em `/docs`.

---

## 📁 Estrutura do projeto

```text
.
├── backend/
│   └── app/
│       ├── core/              # sessão de banco, JWT, hash
│       ├── auth/              # router.py, service.py, schemas
│       ├── triage/            # router.py, service.py, schemas
│       ├── ml/                # pipeline de features + inferência
│       └── assistant/         # fallback LLM
├── frontend/
│   └── src/
│       ├── lib/api.ts         # instância única do Axios
│       └── modules/
│           ├── auth/          # pages, components, services, types, hooks, context
│           └── triage/        # pages, components, services, types, hooks
├── docker-compose.yml
└── .github/workflows/         # CI com GitHub Actions
```

---

## 📊 Status do projeto

| Funcionalidade | Status |
|---|---|
| Autenticação (JWT + refresh rotativo + RBAC) | ✅ Implementado |
| Cadastro separado de paciente e médico | ✅ Implementado |
| Submissão de triagem pelo paciente | ✅ Implementado |
| Fila e finalização de atendimento pelo médico | ✅ Implementado |
| Classificação híbrida ML + fallback LLM | ✅ Implementado |
| Rate limiting (SlowAPI + Redis) | ✅ Implementado |
| Containerização (Docker Compose) e CI (pytest + linters) | ✅ Implementado |
| **Integração com Jira (criação automática de issues)** | 🚧 **Ainda não implementada** |
| Processamento assíncrono com Celery | 🚧 Em desenvolvimento |
| Verificação das metas (KPIs) | 🔎 Pendente |

### 🔗 Integração com Jira (planejada)

Ainda **não implementada**. O plano é: ao criar um ticket de triagem, um evento é enviado à fila Redis + Celery e um worker cria automaticamente uma issue no Jira com os dados pré-preenchidos. O `ticket_issue_key` retornado será gravado de volta no documento do ticket no MongoDB, sem bloquear a resposta ao paciente.

### 🎯 Metas (KPIs de referência)

> Estes números são **metas de projeto**, ainda em fase de verificação, e não resultados medidos.

- Redução de ~70% no consumo de tokens via roteamento híbrido.
- Redução de ~85% no tempo inicial de triagem (**< 3 segundos**).
- ~94% de precisão na atribuição correta de especialidades.

---

## 🗺️ Roadmap

Evoluções planejadas, organizadas por área. Todas **ainda não implementadas**.

### 🤖 Machine Learning e IA

- [ ] **Refatorar a arquitetura do ML:** separar treinamento, pré-processamento, inferência e avaliação; garantir que o processamento em treino seja idêntico ao de produção; centralizar transformações; versionar modelos e artefatos. *(Scikit-Learn, XGBoost, Joblib, Pandas)*
- [ ] **Evoluir o fallback LLM:** prompts mais robustos, JSON estruturado, validação com Pydantic, timeout/retry com tratamento de indisponibilidade, registro de justificativas e comparação entre modelos LLM. *(Pydantic, Gemini API, OpenAI API, Tenacity)*
- [ ] **Avaliação e monitoramento dos modelos (MLOps):** precisão, recall, F1, matriz de confusão, análise por especialidade e urgência, monitoramento de uso do LLM, comparação entre versões e detecção de data drift. *(MLflow, Evidently AI, Matplotlib)*
- [ ] **Histórico de decisões dos modelos:** registrar resultado original do ML, score, uso de fallback, modelo LLM, resultado final, tempo de processamento e versão do modelo, para auditoria e depuração.
- [ ] **Revisão humana (human-in-the-loop):** profissionais autorizados poderão corrigir classificações, com registro das divergências. Essas correções poderão alimentar datasets futuros, **somente após validação e governança**. *(FastAPI, MongoDB, PostgreSQL, Pandas, MLflow)*

### 🖥️ Frontend e produto

- [ ] **Painel administrativo:** gestão de usuários e permissões, cadastro de especialidades, histórico de triagens, uso de ML/LLM, erros de processamento e métricas gerais. *(React, TypeScript, FastAPI, PostgreSQL, Recharts)*
- [ ] **Nova interface do médico:** Kanban reorganizado, filtros por urgência e especialidade, detalhes completos, destaque de classificações ML vs. LLM, justificativas e melhor responsividade. *(Tailwind CSS, Shadcn/UI)*
- [ ] **Nova interface do paciente:** formulário em etapas, validações visuais, confirmação de envio, acompanhamento do status da triagem e acessibilidade. *(React Hook Form, Zod)*

### ⚙️ Qualidade, DevOps e Cloud

- [ ] **Testes automatizados:** ampliar testes unitários e de integração, cenários de baixa confiança, simulação de falhas do LLM, validação de respostas estruturadas, permissões por perfil e testes de regressão de classificação. *(Pytest, HTTPX, Factory Boy)*
- [ ] **CI/CD aprimorado:** pipelines separados de frontend e backend, lint e análise estática, build e validação de imagens Docker, deploy automatizado e versionamento de artefatos de ML. *(GitHub Actions, Ruff, ESLint)*
- [ ] **Observabilidade:** logs estruturados, métricas de latência do ML e do LLM, custos, filas do Celery, disponibilidade e rastreamento ponta a ponta de uma triagem. *(OpenTelemetry, Prometheus, Grafana)*
- [ ] **Deploy na AWS:** migração de backend e workers, banco gerenciado, gestão de credenciais, domínio com HTTPS, monitoramento e publicação automatizada. *(EC2, RDS, ECR, S3, CloudWatch)*

### 🔒 Segurança e privacidade (dados de saúde)

- [ ] Adequação à **LGPD** no armazenamento e tratamento de dados.
- [ ] **Auditoria de acesso** às triagens.
- [ ] Isolamento de dados por perfil e permissões.
- [ ] Evitar exposição de dados sensíveis em logs.
- [ ] Políticas de **retenção e exclusão** de dados. *(OWASP, JWT)*

### 🔗 Integrações

- [ ] **Jira REST API** via Celery (detalhes na seção [Status do projeto](#-status-do-projeto)).

---

## 👤 Autor

**João Pedro**
[LinkedIn](https://www.linkedin.com/in/joaop-melo/) · [GitHub](https://github.com/JoaoP-Melo) · <seu-email>

---

⭐ Se este projeto foi útil ou interessante, considere deixar uma estrela no repositório!