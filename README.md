# FÁBRICA

### Framework de Aquisição Baseado em Replicação Industrial de Conteúdo e Aplicativos

> **O playbook open-source para transformar micro-ferramentas utilitárias em um negócio replicável** — unindo Product-Led Growth (PLG) híbrido, Content Farm modular e conversão por intenção de busca (Search-to-Sale).

**FÁBRICA** é um framework operacional para criar e escalar micro-SaaS utilitários: extensões de navegador que resolvem uma dor em 1 clique, aplicativos desktop que assumem o processamento pesado e conteúdo produzido como software para capturar demanda que já existe.

Não é teoria de growth. É a arquitetura completa: **mineração de demanda, produto, produção de conteúdo, métricas e cemitério de testes**.

---

## O problema que o FÁBRICA resolve

A maioria dos produtos morre por um destes motivos:

- **Não tem demanda:** constrói primeiro, procura comprador depois.
- **Tem atrito:** exige cadastro, configuração ou processo manual para provar valor.
- **Depende de mídia paga:** o CAC come o lucro antes de a operação aprender.
- **Não escala conteúdo:** cada vídeo é uma obra-prima única, impossível de testar em volume.

O FÁBRICA ataca os quatro com um sistema só: **dor já buscada + resultado em 1 clique + conteúdo modular + leitura semanal de métricas**.

---

## Os 3 motores do sistema

| Motor | Papel | Onde vive |
|---|---|---|
| **1. Content Farm Modular** | Aquisição orgânica em escala | [02-content-farm-modular](02-content-farm-modular/) |
| **2. PLG Híbrido** | Produto: extensão gratuita + desktop licenciado | [01-arquitetura-produto](01-arquitetura-produto/) |
| **3. Search-to-Sale** | Conversão de quem já busca a solução | [03-metricas](03-metricas/) + [04-mineracao-e-espionagem](04-mineracao-e-espionagem/) |

```mermaid
flowchart LR
    subgraph MIN["04 · Mineração de demanda"]
        Q["Buscas de fundo de funil<br/>YouTube + Google"] --> SC["Score de oportunidade"]
    end

    subgraph PROD["01 · Produto híbrido PLG"]
        EXT["Extensão<br/>1 clique · grátis"]
        DESK["Desktop<br/>lote · automação · licença"]
        EXT -->|"limite atingido"| DESK
    end

    subgraph CF["02 · Content Farm modular"]
        H["H · Hooks 5–15s"] --> B["B · Bodies · demo real"] --> C["C · CTAs"]
    end

    SC -->|"aprovado"| EXT
    EXT --> CF
    CF --> DIST["YouTube SEO + Lojas<br/>Search-to-Sale"]
    DIST -->|"tráfego de intenção"| EXT
    DIST -->|"tutorial horizontal"| DESK
    EXT --> REV["Receita<br/>licença · modo turbo"]
    DESK --> REV
    REV --> KPI["03 · KPIs e aprendizado"]
    KPI -->|"feedback"| MIN
    KPI -->|"feedback"| CF
```

---

## A lógica do sistema em 7 passos

1. **Minere** uma dor que as pessoas já estão buscando agora (não invente demanda).
2. **Valide a viabilidade** de resolver em 1 clique com um score objetivo.
3. **Entregue a extensão gratuita** como menor atrito possível: instalar → resolver.
4. **Produza conteúdo modular** (Hooks + Bodies + CTAs) e teste ângulos como variáveis.
5. **Capture busca de fundo de funil** com tutoriais horizontais e prova visual imediata.
6. **Monetize o trabalho pesado** no desktop: lote, automação, volume e recorrência.
7. **Leia as métricas semanalmente**, escale o que passou do corte e enterre o resto no [cemitério de testes](06-cemitario-de-testes/).

---

## KPIs-chave de validação

| Etapa | Métrica principal | Objetivo | Onde medir |
|---|---|---|---|
| **Aquisição** | Retenção nos primeiros 15s (Hook Rate) | > 50% | [03-metricas](03-metricas/) |
| **Ativação** | Instalação → primeiro uso concluído | > 60% | [telemetria](01-arquitetura-produto/telemetria-e-metricas.md) |
| **Monetização** | Conversão Free → Licença / Modo Turbo | 3% a 8% | [03-metricas](03-metricas/) |
| **Retenção** | Uso recorrente semanal (WAU) | Validar transição Lifetime → SaaS | [03-metricas](03-metricas/) |

> Métricas sem ação são vaidade. Cada KPI deste framework tem uma regra de decisão correspondente em [03-metricas/README.md](03-metricas/README.md).

---

## Mapa do repositório

```text
metodo-fabrica/
├── PLAYBOOK.md                      # Constituição do método: regras de negócio e operação
├── 01-arquitetura-produto/          # PLG híbrido: extensão vs. desktop + telemetria
├── 02-content-farm-modular/         # Content Farm: nomenclatura, ângulos de dor, roteiros
├── 03-metricas/                     # KPIs, funil, regras de decisão e cadência
├── 04-mineracao-e-espionagem/       # Como achar demanda reprimida e pontuar oportunidades
├── 05-engenharia-e-dev/             # Fluxo de engenharia reversa, MVP e padrões técnicos
├── 06-cemitario-de-testes/          # Registro obrigatório de hipóteses que falharam
├── 07-projetos/                     # Pasta-modelo para gerir cada produto ativo
└── templates/                       # Fichas e roteiros prontos para copiar e preencher
```

| Pasta | O que você encontra | Comece por |
|---|---|---|
| [01-arquitetura-produto](01-arquitetura-produto/README.md) | Divisão de camadas, critérios de gate, taxonomia de eventos | `README.md` |
| [02-content-farm-modular](02-content-farm-modular/README.md) | Convenção de nomenclatura, matriz de ângulos, roteiro SEO | `convencao-de-nomenclatura.md` |
| [03-metricas](03-metricas/README.md) | Árvore de KPIs, fórmulas, regras de ação e `kpis.csv` | `README.md` |
| [04-mineracao-e-espionagem](04-mineracao-e-espionagem/README.md) | Fontes de demanda, score de oportunidade, análise de concorrente | `README.md` |
| [05-engenharia-e-dev](05-engenharia-e-dev/README.md) | Fluxo visual → engenharia reversa → MVP → log | `padrao-arquitetura-e-cli.md` |
| [06-cemitario-de-testes](06-cemitario-de-testes/README.md) | Regra de consulta obrigatória e taxonomia de falhas | `README.md` |
| [07-projetos](07-projetos/README.md) | Ciclo de vida, caso validado e pasta `_template` | `README.md` |
| [templates](templates/) | Roteiro de vídeo curto, tutorial horizontal, ficha de experimento, tracking | `roteiro-video-curto.md` |

---

## Comece por aqui

1. Leia o [PLAYBOOK.md](PLAYBOOK.md) — são as regras que valem acima de qualquer ideia.
2. Entenda o produto em [01-arquitetura-produto/README.md](01-arquitetura-produto/README.md).
3. Aprenda a produzir em escala em [02-content-farm-modular/README.md](02-content-farm-modular/README.md).
4. Configure a leitura de resultados em [03-metricas/README.md](03-metricas/README.md).
5. Copie um template de [templates/](templates/) e publique o primeiro teste hoje.

---

## Como replicar e contribuir

1. Faça um **Fork** deste repositório.
2. Adapte os [templates](templates/) para o seu nicho de micro-SaaS ou ferramenta utilitária.
3. Preencha sua pasta em [07-projetos](07-projetos/) seguindo o `_template`.
4. Registre cada aposta em [06-cemitario-de-testes](06-cemitario-de-testes/) — inclusive as que deram certo.
5. Abra uma **Issue** ou **Pull Request** com novos ângulos de gancho, melhorias de estrutura ou correções.

**Regra de ouro:** conteúdo é software — versionado, modular e testável. A dor paga o produto; o conteúdo captura a busca; o desktop cobra pelo volume.

---

## Uso responsável

Este framework é para produtos legítimos. Respeite direitos autorais, os termos de uso das plataformas e a LGPD. Não colete dados privados sem consentimento e não use as técnicas aqui descritas para contornar proteções ou violar contratos de terceiros.

---

## Licença

Distribuído sob a licença [MIT](LICENSE). Use, adapte, publique e ensine — apenas mantenha o crédito.
