# Guia de Navegação para Inteligência Artificial (AI README)

Olá! Se você é um agente de Inteligência Artificial analisando este repositório, siga as regras abaixo rigorosamente. Este projeto adota a metologia **Spec-Driven Development (SDD)**, aliando visibilidade técnica com objetivos de negócios.

Este projeto é desenvolvido com **React, Next.js (App Router) e TypeScript**.

## Estrutura Descentralizada (Como Encontrar Contextos)

Nós dividimos os requisitos do sistema baseados no `PRD.md` original, distribuindo as informações técnicas em módulos, utilizando o conceito de **Colocation**.

Quando você for atuar em alguma funcionalidade (Feature), **NÃO** leia todos os arquivos de projeto. Você deve procurar pela pasta específica da "feature" que você quer atuar e ler seus arquivos `README.md` e `SPEC.md`.

A arquitetura do projeto segue o padrão:

```text
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── v1/
│   │   │   │   ├── auth/                 (Autenticação Módulo)
│   │   │   │   ├── planning-weekly/      (Feature 1.1: Last Planner e Restrições)
│   │   │   │   ├── daily-log/            (Feature 1.2: Diário de Obras)
│   │   │   │   ├── costs/                (Feature 2.1: Curva ABC de Custos)
│   │   │   │   └── bim/                  (Feature 3.1: Transparência e Plantas/Modelos)
│   │   ├── (web)/                        (Telas e Componentes Frontend em Next.js)
│   │   │   ├── auth/
│   │   │   ├── planning-weekly/
│   │   │   ├── daily-log/
│   │   │   ├── costs/
│   │   │   └── bim/
```

### 1. Entendendo "Por Quê" e "Como" -> `VERBO/README.md`
Dentro de cada módulo/Feature listado acima (tanto em API quanto em web), existe um `README.md`. Ele contém:
- **O Desafio da Funcionalidade**: Qual problema de negócio ele resolve (Referência Lean Construction/BIM).
- **Critérios Funcionais**: Expectativas para o design ou lógica.

### 2. Entendendo a Burocracia Técnica -> `VERBO/SPEC.md`
Para garantir que as "verdades de negócio" não se quebrem, o projeto possui `SPEC.md` em suas pastas, contendo:
- **Invariantes e Regras de Negócio Invioláveis**.
- **Contratos de API e Endpoints**.
- **Comportamentos Esperados Específicos Gherkin** (Dado que/Quando/Então).

Sempre honre o contrato antes de escrever código.
Se uma spec diz que _"O endpoint ABC retorna XYZ formatado"_, siga restritamente.

---

> **Aviso de Frontend (React)**
> Para o frontend, o ecossistema é baseado em Next.js App Router (Páginas em `page.tsx`). O estilo adotado é Vanilla CSS (ou CSS / Module CSS) focando em **Design Rico, Premium e Interativo**. Evite frameworks estéticos engessados se estiverem em desacordo com interfaces modernas de SaaS a menos que estritamente solicitado.
