<html>
<body>
<!--StartFragment--><h1 data-pm-slice="0 0 []">🚗 Estaciona Aí — Wiki Oficial de Engenharia e Gestão (TCC SENAI)</h1><p>Bem-vindo à <strong>Wiki Oficial</strong> do projeto <strong>Estaciona Aí — Sistema de Gestão e Compartilhamento Inteligente de Garagens</strong>, desenvolvido pelos alunos do <strong>Curso Técnico em Desenvolvimento de Sistemas</strong> da <strong>Escola SENAI Suíço-Brasileira "Paulo Ernesto Tolle"</strong> (Santo Amaro - São Paulo/SP), sob orientação da <strong>Profa. Fiama Brenda Santos</strong>.</p><blockquote><p>💡 <strong>Fonte Única da Verdade:</strong> Esta Wiki é sincronizada automaticamente via <em>GitHub Actions</em> a partir da pasta <a href="https://www.google.com/search?q=../tree/main/docs" title="null">/docs</a> do repositório principal a cada <em>push</em> aprovado na branch <code>main</code> ou <code>develop</code>.</p></blockquote><h2>🧭 Navegação Rápida por Domínio (Índice Semântico)</h2>
Módulo da Documentação | Página da Wiki / Arquivo /docs | Responsável Principal | Status
-- | -- | -- | --
1. Estratégia & Negócio | [[01-visao-e-mvp\|01 — Visão do Produto, MVP, Personas e Canvas]] | Vinícius Araújo (PO) & Rodrigo de Paula (SM) | ✅ Concluído
2. Engenharia de Requisitos | [[02-requisitos\|02 — Regras de Negócio (RN), RF e RNF (ISO 25010)]] | Vinícius Araújo (PO) & Francisco Alamino (Back) | ✅ Concluído
3. Qualidade & Casos de Teste | [[03-roteiro-e-evidencias-testes\|03 — Roteiro de Testes, Plano de QA e Bug Tracking]] | Gabriel Vereda (QA) | 🔄 Contínuo
4. Automação E2E Cypress | [[04-testes-cypress\|04 — Arquitetura e Suíte de Testes E2E com Cypress]] | Gabriel Vereda (QA) & Gabriel Lima (Front) | 🔄 Em Execução
5. Arquitetura, UML & DER | [[05-arquitetura-e-modelagem\|05 — Submódulos, Casos de Uso, Classes e Banco SQL]] | Ryan Ferreira (TechLead) & Francisco Alamino (Back) | ✅ Concluído
6. Gestão Ágil & Sprints | [[06-gestao-agil-sprints\|06 — Métricas em Dias Paralelos e Relatórios (Sprints 1–4)]] | Rodrigo de Paula (Scrum Master) | 🔄 Em Execução
7. Governança & Git Flow | [[CONTRIBUTING\|Manual de Contribuição, Tags Semânticas e Kanban WIP]] | Rodrigo de Paula (SM) & Ryan Ferreira (TechLead) | ✅ Ativo

<h2>👥 Equipe de Desenvolvimento e Governança (SENAI Suíço-Brasileira)</h2><ul><li><p><strong>Ryan Ferreira da Silva</strong> — <em>TechLead &amp; Arquitetura Cloud/Security</em></p></li><li><p><strong>Rodrigo Junior de Paula Silva</strong> — <em>Scrum Master &amp; Governança de Documentação</em></p></li><li><p><strong>Vinícius Araújo da Silva</strong> — <em>Product Owner &amp; UX/UI Design</em></p></li><li><p><strong>Francisco Alamino Neto</strong> — <em>Developer Back-end (Java / Spring Boot / SQL)</em></p></li><li><p><strong>Gabriel de Lima Silva</strong> — <em>Developer Front-end (Angular / TypeScript / Atomic Design)</em></p></li><li><p><strong>Gabriel Vereda dos Santos</strong> — <em>Quality Assurance (Testes Integrados &amp; Automação Cypress)</em></p></li></ul><!--EndFragment-->
</body>
</html>🚗 Estaciona Aí — Wiki Oficial de Engenharia e Gestão (TCC SENAI)

Bem-vindo à Wiki Oficial do projeto Estaciona Aí — Sistema de Gestão e Compartilhamento Inteligente de Garagens, desenvolvido pelos alunos do Curso Técnico em Desenvolvimento de Sistemas da Escola SENAI Suíço-Brasileira "Paulo Ernesto Tolle" (Santo Amaro - São Paulo/SP), sob orientação da Profa. Fiama Brenda Santos.

💡 Fonte Única da Verdade: Esta Wiki é sincronizada automaticamente via GitHub Actions a partir da pasta [/docs](https://www.google.com/search?q=../tree/main/docs) do repositório principal a cada push aprovado na branch main ou develop.

🧭 Navegação Rápida por Domínio (Índice Semântico)

Módulo da Documentação

Página da Wiki / Arquivo /docs

Responsável Principal

Status

1. Estratégia & Negócio

[[01-visao-e-mvp|01 — Visão do Produto, MVP, Personas e Canvas]]

Vinícius Araújo (PO) & Rodrigo de Paula (SM)

✅ Concluído

2. Engenharia de Requisitos

[[02-requisitos|02 — Regras de Negócio (RN), RF e RNF (ISO 25010)]]

Vinícius Araújo (PO) & Francisco Alamino (Back)

✅ Concluído

3. Qualidade & Casos de Teste

[[03-roteiro-e-evidencias-testes|03 — Roteiro de Testes, Plano de QA e Bug Tracking]]

Gabriel Vereda (QA)

🔄 Contínuo

4. Automação E2E Cypress

[[04-testes-cypress|04 — Arquitetura e Suíte de Testes E2E com Cypress]]

Gabriel Vereda (QA) & Gabriel Lima (Front)

🔄 Em Execução

5. Arquitetura, UML & DER

[[05-arquitetura-e-modelagem|05 — Submódulos, Casos de Uso, Classes e Banco SQL]]

Ryan Ferreira (TechLead) & Francisco Alamino (Back)

✅ Concluído

6. Gestão Ágil & Sprints

[[06-gestao-agil-sprints|06 — Métricas em Dias Paralelos e Relatórios (Sprints 1–4)]]

Rodrigo de Paula (Scrum Master)

🔄 Em Execução

7. Governança & Git Flow

[[CONTRIBUTING|Manual de Contribuição, Tags Semânticas e Kanban WIP]]

Rodrigo de Paula (SM) & Ryan Ferreira (TechLead)

✅ Ativo

🏗️ Resumo da Arquitetura Técnica

flowchart LR
    A["📱 SPA Front-end\nAngular + SCSS + Atomic Design"] -->|REST API / JWT| B["⚙️ Back-end\nJava 17 + Spring Boot"]
    B -->|Persistência UUID| C[("🗄️ MySQL\n10 Tabelas / 18 FKs")]
    B -->|Upload de Imagens #19| D["☁️ Microsoft Azure\nBlob Storage"]
    E["🧪 Cypress E2E\nQuality Assurance"] -.->|Valida Fluxos Críticos| A


📊 Painel Executivo das 4 Sprints (18/10/2026 a 09/12/2026)

Sprint

Período

Objetivo Central (Sprint Goal)

Esforço Planejado

Status

Sprint 1

18/10 a 28/10/2026

Fundação de submódulos, SQL, CRUD Usuários/Veículos, Upload Azure (#19), Atomic Design, Notificações (#30) e Auth JWT (#35).

42 dias

✅ Concluída

Sprint 2

29/10 a 11/11/2026

Telas de Login/Cadastro, Home com Mapa de Vagas (#12), CRUD de Garagens, Geocodificação e suíte inicial Cypress.

48 dias

🚀 Em Andamento

Sprint 3

12/11 a 25/11/2026

Motor de Reservas (Hora/Diária), bloqueio de conflito (RN04), Checkout (#21), Salas de Chat e Landing Page.

50 dias

📅 Planejada

Sprint 4

26/11 a 09/12/2026

Avaliações Mútuas 1–5★ (RN08), integração final de alertas, regressão E2E completa no Cypress e entrega da Banca SENAI.

46 dias

📅 Planejada

👥 Equipe de Desenvolvimento e Governança (SENAI Suíço-Brasileira)

Ryan Ferreira da Silva — TechLead & Arquitetura Cloud/Security

Rodrigo Junior de Paula Silva — Scrum Master & Governança de Documentação

Vinícius Araújo da Silva — Product Owner & UX/UI Design

Francisco Alamino Neto — Developer Back-end (Java / Spring Boot / SQL)

Gabriel de Lima Silva — Developer Front-end (Angular / TypeScript / Atomic Design)

Gabriel Vereda dos Santos — Quality Assurance (Testes Integrados & Automação Cypress)