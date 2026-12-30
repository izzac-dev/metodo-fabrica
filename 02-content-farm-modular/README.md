# 02 · Content Farm Modular

> Na FÁBRICA, vídeo não é obra de arte: é software. Modular, versionado, testável e produzido em escala.

## O princípio

Em vez de gravar cada vídeo do zero, o conteúdo é montado a partir de **blocos intercambiáveis**:

| Bloco | Nome | Duração-alvo | Função | Exemplo |
|---|---|---|---|---|
| **H** | Hooks (ganchos) | 5 a 15 s | Quebrar padrão, ativar dor ou aversão à perda | "Se você pagou por esse curso, ele sai do ar em 7 dias." |
| **B** | Bodies (corpos) | 15 a 90 s | Demonstrar a ferramenta resolvendo o problema, de forma real e limpa | Gravação de tela: instalar → executar → resultado |
| **C** | CTAs (chamadas) | 5 a 15 s | Fechar com urgência real e direcionamento claro | "Link na descrição. O teste gratuito sai do ar quando o lote fechar." |

```mermaid
flowchart LR
    subgraph BIB["Biblioteca de blocos"]
        H["H · Hooks<br/>H001…H999"] --> B["B · Bodies<br/>B001…B999"] --> C["C · CTAs<br/>C001…C999"]
    end
    BIB --> COMB["Combinações<br/>3 H × 1 B × 2 C = 6 variações"]
    COMB --> REN["Renderização padronizada<br/>9:16 · 16:9"]
    REN --> DIST["Distribuição<br/>Shorts · YouTube SEO · lojas"]
    DIST --> LER["Leitura<br/>Hook Rate · retenção · cliques"]
    LER -->|"escalar / remixar"| COMB
    LER -->|"matar"| CEM["06 · Cemitério de testes"]
```

**A regra do teste:** uma variável por rodada.

- Teste de **Hook** → troque só o `H`, mantenha `B` e `C`.
- Teste de **Oferta** → troque só o `C`, mantenha `H` e `B`.
- Teste de **Prova** → troque só o `B`, mantenha `H` e `C`.

## Pipeline de produção

1. **Pauta:** a dor vem da [mineração](../04-mineracao-e-espionagem/README.md), já com score aprovado.
2. **Ângulo:** escolha 1 ângulo na [matriz de ângulos de dor](matriz-de-angulos-de-dor.md) e 1 dor por vídeo.
3. **Montagem:** selecione `H` + `B` + `C` da biblioteca (ou grave um bloco novo).
4. **Render:** exporte com a nomenclatura oficial — `[BLOCO][NUMERO]_[ANGULO]_[TEMA]_[FORMATO].mp4`.
5. **Distribuição:** vídeo curto para volume; tutorial horizontal para SEO de fundo de funil.
6. **Leitura:** registre Hook Rate, retenção e cliques no `tracking-conteudo.csv`.
7. **Decisão:** escale as combinações acima do corte, remixe as medianas, enterre as piores.

## Cadência mínima viável

Por dor aprovada, produza:

| Ativo | Quantidade | Objetivo |
|---|---|---|
| Hooks | 3 variações | Testar gatilhos diferentes para a mesma dor |
| Bodies | 1 (reutilizável) | Prova real e limpa |
| CTAs | 2 variações | Testar urgência e ancoragem |
| Vídeos curtos | 6 combinações | Volume e leitura rápida de ângulo |
| Tutorial horizontal | 1 | Capturar busca de fundo de funil e vender |

## Organização dos arquivos

Arquivos de vídeo não entram no Git (ver `.gitignore`). Use uma pasta local ou drive sincronizado:

```text
content/
├── hooks/          H001_…mp4, H002_…mp4
├── bodies/         B001_…mp4, B002_…mp4
├── ctas/           C001_…mp4, C002_…mp4
├── renders/        combinações prontas para publicar
└── tracking/       tracking-conteudo.csv
```

## Documentos desta pasta

- [convencao-de-nomenclatura.md](convencao-de-nomenclatura.md) — padrão obrigatório de nomes e metadados.
- [matriz-de-angulos-de-dor.md](matriz-de-angulos-de-dor.md) — 12 ângulos com gatilho, uso e exemplos.
- [roteiro-padrao-youtube.md](roteiro-padrao-youtube.md) — estrutura do tutorial horizontal e do vídeo curto.
- [templates/roteiro-video-curto.md](../templates/roteiro-video-curto.md) — ficha preenchível de H/B/C.
- [templates/roteiro-tutorial-horizontal.md](../templates/roteiro-tutorial-horizontal.md) — roteiro preenchível de SEO.

## Métricas de saída

| Sinal | Corte | Ação |
|---|---|---|
| Hook Rate (retenção em 15 s) | > 50% | Escalar o hook e produzir variações |
| Hook Rate | 30%–50% | Testar outro ângulo para a mesma dor |
| Hook Rate | < 30% | Matar o hook; revisar a promessa |
| Retenção até o CTA | > 30% | CTA e oferta estão no caminho certo |
| Clique para instalação | Queda brusca | Revisar CTA, link e promessa da landing |
| Instalação → primeiro valor | < 60% | Problema é produto/onboarding, não conteúdo |
