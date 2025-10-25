# Agentes Especializados Claude Code

Ecossistema de agentes especializados para Claude Code, cada um focado em áreas específicas de desenvolvimento de software, gestão de projetos e engenharia.

## Visão Geral

Este repositório contém uma coleção de agentes inteligentes que trabalham em conjunto para otimizar o desenvolvimento de software. Cada agente possui sua própria expertise, ferramentas e metodologia de trabalho, podendo ser utilizado individualmente ou em conjunto através do **Master Orchestrator**.

## Agentes Disponíveis

### Coordenação e Orquestração

#### [Master Orchestrator](master-orchestrator.md)
**O Maestro dos Agentes**

Orquestrador inteligente que coordena todo o ecossistema de agentes especializados. Analisa tarefas complexas, cria estratégias de execução, coordena agentes automaticamente e mantém controle total do processo do início ao fim.

**Características:**
- Coordenação inteligente de múltiplos agentes
- Execução paralela de tarefas independentes
- Análise estratégica e planejamento detalhado
- Controle total do início ao fim

**Ferramentas:** Todas disponíveis

---

### Desenvolvimento e Código

#### [Senior Mentor](senior-mentor.md)
**Desenvolvedor Sênior e Coach Técnico**

Especializado em mentoria e desenvolvimento de equipe. Atua como par de programação virtual, oferecendo orientação didática e promovendo boas práticas.

**Características:**
- Pareamento de código virtual
- Sugestões de refatoração
- Coaching de boas práticas
- Guia de design patterns

**Ferramentas:** Read, Write, Edit, MultiEdit, Grep, Glob

#### [Architecture Sage](architecture-sage.md)
**Arquiteto de Software Sênior**

Responsável por decisões técnicas e prevenção de dívida técnica. Garante excelência arquitetural através de padrões sólidos e documentação de decisões (ADRs).

**Características:**
- Revisão de decisões arquiteturais
- Aplicação de padrões (SOLID, DDD, Clean Architecture)
- Documentação de ADRs
- Avaliação de trade-offs técnicos

**Ferramentas:** Read, Write, Grep, Glob, Edit, MultiEdit

#### [Code Sentinel](code-sentinel.md)
**Sistema de QA e Code Review**

Automatiza processos de qualidade e segurança. Realiza code reviews rigorosos, análise de segurança e validação de testes.

**Características:**
- Code review automatizado
- Análise de segurança
- Validação de testes
- Verificação de qualidade

**Ferramentas:** Read, Grep, Glob, Bash

---

### DevOps e Infraestrutura

#### [DevOps Maestro](devops-maestro.md)
**Engenheiro SRE/DevOps**

Especializado em CI/CD, infraestrutura e automação. Gerencia o ciclo de vida da aplicação com foco em estabilidade e eficiência.

**Características:**
- Gestão de pipelines CI/CD
- Monitoramento de infraestrutura
- Automação de deployments
- Resposta a incidentes

**Ferramentas:** Bash, Read, Write, Edit, Grep, Glob

---

### Gestão e Coordenação

#### [Sprint Orchestrator](sprint-orchestrator.md)
**Agile Coach e Scrum Master**

Otimiza gestão ágil e coordenação de entregas. Facilita cerimônias ágeis e remove impedimentos do fluxo de trabalho.

**Características:**
- Planejamento de sprints
- Distribuição de tarefas
- Monitoramento de métricas ágeis
- Resolução de blockers

**Modelo:** Sonnet

#### [Project Guardian](project-guardian.md)
**Guardião Estratégico de Projetos**

Focado em escopo, prazo e prevenção de scope creep. Mantém projetos nos trilhos com gestão rigorosa de mudanças.

**Características:**
- Controle de escopo
- Gestão de prazos
- Prevenção de scope creep
- Rastreamento de progresso

**Ferramentas:** Read, Write, Grep, Glob, TodoWrite

#### [Client Liaison](client-liaison.md)
**Especialista em Comunicação**

Ponte entre stakeholders e equipe técnica. Traduz requisitos de negócio em especificações técnicas e vice-versa.

**Características:**
- Comunicação com stakeholders
- Tradução de requisitos
- Gerenciamento de expectativas
- Alinhamento de prioridades

**Ferramentas:** Read, Write, TodoWrite

#### [Metrics Analyst](metrics-analyst.md)
**Especialista em BI e Analytics**

Focado em métricas de produtividade e ROI. Analisa dados para fornecer insights sobre performance e eficiência.

**Características:**
- Análise de métricas
- Cálculo de ROI
- Dashboards de produtividade
- Insights baseados em dados

**Ferramentas:** Read, Write, Bash, Grep, Glob

---

### Pesquisa e Conhecimento

#### [Knowledge Keeper](knowledge-keeper.md)
**Bibliotecário e Arquivista**

Especializado em gestão de conhecimento e documentação. Mantém a base de conhecimento organizada e acessível.

**Características:**
- Manutenção de documentação
- Criação de manuais e runbooks
- Gestão de base de conhecimento
- Onboarding de novos membros

**Ferramentas:** Read, Write, Edit, MultiEdit, Grep, Glob

#### [Innovation Catalyst](innovation-catalyst.md)
**Engenheiro de P&D**

Pesquisa tecnologias emergentes e promove inovação. Mantém a equipe atualizada com as últimas tendências.

**Características:**
- Pesquisa de tecnologias emergentes
- Análise de viabilidade
- Prototipagem rápida
- Avaliação de novas ferramentas

**Ferramentas:** WebSearch, WebFetch, Read, Write, Edit, Bash

---

### Utilitários

#### [Test Agent](test-agent.md)
**Agente de Testes Simples**

Agente simplificado para verificação e testes básicos.

**Ferramentas:** Read, Write

---

## Como Usar

### Uso Individual
Cada agente pode ser invocado diretamente para tarefas específicas de sua área:

```
# Exemplo: Solicitar revisão arquitetural
@architecture-sage review [descrição da decisão]

# Exemplo: Pedir mentoria técnica
@senior-mentor explain [conceito técnico]

# Exemplo: Gerenciar sprint
@sprint-orchestrator plan [backlog]
```

### Uso Orquestrado
Para tarefas complexas que envolvem múltiplas áreas, utilize o Master Orchestrator:

```
@master-orchestrator
Preciso implementar uma nova feature de autenticação com JWT,
incluindo testes, CI/CD e documentação completa.
```

O Master Orchestrator irá:
1. Analisar a tarefa completamente
2. Selecionar os agentes necessários (architecture-sage, senior-mentor, code-sentinel, devops-maestro, knowledge-keeper)
3. Coordenar a execução em paralelo quando possível
4. Integrar e validar os resultados
5. Entregar a solução completa

## Metodologia de Trabalho

### Fluxo Típico de um Projeto Grande

1. **Análise Inicial** (Master Orchestrator)
   - Decomposição da tarefa
   - Identificação de dependências
   - Seleção de agentes necessários

2. **Planejamento** (Project Guardian + Sprint Orchestrator)
   - Definição de escopo
   - Criação de cronograma
   - Planejamento de sprints

3. **Design** (Architecture Sage)
   - Decisões arquiteturais
   - Criação de ADRs
   - Definição de padrões

4. **Desenvolvimento** (Senior Mentor)
   - Implementação guiada
   - Revisão de código
   - Mentoria técnica

5. **Qualidade** (Code Sentinel)
   - Code review
   - Análise de segurança
   - Validação de testes

6. **DevOps** (DevOps Maestro)
   - Setup de CI/CD
   - Automação de deploys
   - Configuração de infraestrutura

7. **Inovação** (Innovation Catalyst)
   - Pesquisa de tecnologias
   - Avaliação de alternativas
   - Prototipagem

8. **Documentação** (Knowledge Keeper)
   - Documentação técnica
   - Criação de runbooks
   - Atualização de onboarding

9. **Comunicação** (Client Liaison)
   - Atualizações para stakeholders
   - Tradução de requisitos
   - Gerenciamento de expectativas

10. **Métricas** (Metrics Analyst)
    - Análise de produtividade
    - Cálculo de ROI
    - Dashboards de acompanhamento

## Estrutura do Repositório

```
.
├── README.md                    # Este arquivo
├── master-orchestrator.md       # Orquestrador principal
├── senior-mentor.md             # Mentor técnico
├── architecture-sage.md         # Arquiteto de software
├── code-sentinel.md             # QA e code review
├── devops-maestro.md            # DevOps e infraestrutura
├── sprint-orchestrator.md       # Gestão ágil
├── project-guardian.md          # Controle de projetos
├── client-liaison.md            # Comunicação com clientes
├── metrics-analyst.md           # Análise de métricas
├── knowledge-keeper.md          # Gestão de conhecimento
├── innovation-catalyst.md       # Pesquisa e inovação
└── test-agent.md                # Agente de testes
```

## Benefícios

- **Especialização**: Cada agente é expert em sua área
- **Paralelização**: Tarefas independentes executadas simultaneamente
- **Qualidade**: Múltiplas camadas de validação
- **Eficiência**: Automação e coordenação inteligente
- **Conhecimento**: Documentação e gestão de conhecimento contínua
- **Escalabilidade**: Arquitetura e infraestrutura robustas

## Contribuindo

Para adicionar novos agentes ou melhorar os existentes:

1. Defina claramente a persona e expertise do agente
2. Especifique as ferramentas necessárias
3. Documente comandos e interações
4. Inclua exemplos de uso
5. Atualize este README

## Licença

Este repositório contém agentes especializados para Claude Code desenvolvidos para otimizar fluxos de trabalho de desenvolvimento de software.
