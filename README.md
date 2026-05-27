# 🤖 SÓCIO PRO

> **Consultoria empresarial com IA na palma da mão.**
> Plataforma Android com arquitetura multi-agente baseada em LLM, voltada aos **17 milhões de micro-empreendedores brasileiros**.

[![Site](https://img.shields.io/badge/Site-socioproapp.com-000000?style=for-the-badge&logo=netlify&logoColor=white)](https://socioproapp.com)
[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Claude](https://img.shields.io/badge/Anthropic_Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://www.anthropic.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-2EA44F?style=for-the-badge)](./LICENSE)

---

## 📌 Visão geral

O **SÓCIO PRO** é um aplicativo Android (Flutter) que entrega consultoria empresarial sob demanda através de uma arquitetura **multi-agente**: um **agente orquestrador (CEO)** coordena **11 especialistas** — cada um focado em uma área-chave da gestão de pequenos negócios.

O produto é desenvolvido em **regime solo** (founder-developer) e cobre todo o ciclo: arquitetura, código, design, infraestrutura, segurança e go-to-market.

> ⚠️ Este repositório é um **showcase público** do projeto. O código do aplicativo é mantido em repositório privado.

---

## 🎯 Problema que resolve

MEIs e pequenos empreendedores brasileiros raramente têm acesso a consultoria estratégica de qualidade. O SÓCIO PRO democratiza esse acesso oferecendo, dentro do bolso, um time virtual de especialistas que conversa em português, entende o contexto brasileiro e responde com profundidade.

---

## 🧠 Arquitetura multi-agente

```mermaid
flowchart TD
    U[👤 Usuário MEI]:::user --> APP[📱 App Flutter / Android]:::app
    APP -->|prompt + contexto| CEO[🧑‍💼 Agente CEO<br/>Orquestrador]:::ceo
    CEO --> A1[📊 Financeiro]:::spec
    CEO --> A2[📦 Operações]:::spec
    CEO --> A3[📈 Marketing]:::spec
    CEO --> A4[💰 Vendas]:::spec
    CEO --> A5[👥 RH]:::spec
    CEO --> A6[⚖️ Jurídico/Fiscal]:::spec
    CEO --> A7[📝 Estratégia]:::spec
    CEO --> A8[🎯 Branding]:::spec
    CEO --> A9[💻 Tecnologia]:::spec
    CEO --> A10[🔍 Pesquisa de mercado]:::spec
    CEO --> A11[📚 Educação do empreendedor]:::spec
    A1 & A2 & A3 & A4 & A5 & A6 & A7 & A8 & A9 & A10 & A11 -->|respostas| CEO
    CEO -->|síntese final| APP
    APP -->|persiste localmente| HIVE[(📦 Hive<br/>storage local)]:::store
    CEO -.->|API REST| CLAUDE[(🧠 Anthropic Claude<br/>claude-sonnet-4-5)]:::llm

    classDef user fill:#FEF3C7,stroke:#F59E0B,color:#78350F
    classDef app fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef ceo fill:#FCE7F3,stroke:#DB2777,color:#831843
    classDef spec fill:#E0E7FF,stroke:#4F46E5,color:#312E81
    classDef store fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef llm fill:#FED7AA,stroke:#EA580C,color:#7C2D12
```

**Como funciona:**
1. O usuário descreve seu desafio no app.
2. O **CEO** interpreta o contexto e decide quais especialistas acionar.
3. Cada especialista recebe um prompt direcionado e responde via API Anthropic Claude.
4. O CEO sintetiza as respostas em uma recomendação final coerente.
5. Toda a conversa é persistida localmente com **Hive**.

---

## 🛠️ Stack técnica

| Camada | Tecnologias |
|---|---|
| **Mobile** | Flutter, Dart, Hive, HTTP, Markdown, Google Fonts |
| **IA** | Anthropic Claude API (`claude-sonnet-4-5`), Prompt Engineering, Multi-Agent Orchestration |
| **Web (landing)** | HTML5, CSS3, JavaScript |
| **Infra & Segurança** | Netlify, gestão de DNS, CSP, SPF/DMARC, headers Grade A |
| **Versionamento** | Git |

---

## 📊 Status do projeto

- ✅ **MVP funcional** rodando em dispositivo Android físico
- ✅ **Agente CEO + 11 especialistas** integrados via API Anthropic Claude
- ✅ **Persistência local** com Hive
- ✅ **Landing page institucional** publicada em [socioproapp.com](https://socioproapp.com) com **Grade A** em segurança
- ✅ **Infraestrutura completa**: DNS, Netlify, CSP, SPF/DMARC configurados
- 🟡 **Beta privado** em preparação
- 🟡 **Publicação na Play Store** — em planejamento

---

## 💰 Modelo de negócio (SaaS)

Monetização estruturada em **3 tiers**:

| Tier | Público | Proposta |
|---|---|---|
| **Free** | Curiosos / validação | Consultas limitadas / acesso básico |
| **Essential** | MEIs ativos | Acesso completo aos especialistas |
| **Advanced** | Pequenas empresas | Recursos avançados / histórico estendido |

---

## 👤 Autor

**Ruan Pablo Morando** — Desenvolvedor Flutter focado em IA, fundador solo do SÓCIO PRO.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ruan_Pablo_Morando-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ruan-morando/)
[![GitHub](https://img.shields.io/badge/GitHub-recipackruan--debug-181717?style=flat&logo=github&logoColor=white)](https://github.com/recipackruan-debug)
[![Email](https://img.shields.io/badge/Email-recipack.ruan@gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:recipack.ruan@gmail.com)

---

## 📜 Licença

Distribuído sob a licença **MIT**. Veja [`LICENSE`](./LICENSE) para mais detalhes.

---

<sub>🇧🇷 Feito no Brasil, para os 17 milhões de MEIs que movem a economia.</sub>
