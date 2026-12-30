# 01 · Arquitetura de Produto — PLG Híbrido

> Como dividir a ferramenta em duas camadas para capturar o usuário com o menor atrito possível e monetizar onde existe trabalho pesado.

## A tese

**Extensão = aquisição e hábito. Desktop = performance e receita.**

| Camada | Papel | Preço | Canal de distribuição |
|---|---|---|---|
| **Extensão de navegador** | Resolver o caso unitário em 1 clique, dentro do contexto do usuário | Free | Chrome Web Store, Firefox AMO, GitHub, vídeos de SEO |
| **Software desktop** | Processamento em lote, paralelismo, automação, organização local e volume | Licença única / Modo Turbo | Deep link da extensão, tutoriais horizontais, checkout próprio |

```mermaid
flowchart LR
    U["Usuário com dor imediata"] -->|"busca no YouTube/Google"| V["Vídeo de SEO<br/>Search-to-Sale"]
    V -->|"instala em 1 clique"| E["Extensão<br/>Free · resolve o caso unitário"]
    E -->|"atinge o limite ou precisa de lote"| G["Gate de upgrade<br/>mensagem clara e contextual"]
    G --> D["Desktop<br/>Licença · Modo Turbo"]
    D -->|"deep link + licença"| E
    E --> K["KPIs: ativação · uso · conversão"]
    D --> K
```

## Fronteira das camadas

**A extensão deve:**
- resolver uma tarefa útil de ponta a ponta em poucos cliques;
- funcionar no contexto onde a dor acontece (a aba aberta, a página do conteúdo);
- dar feedback visual imediato de progresso e conclusão;
- ter limite de uso claro e visível — sem surpresa, sem letra miúda;
- funcionar como canal de distribuição orgânica nas lojas de extensões.

**O desktop deve:**
- assumir o que o navegador não faz bem: lotes grandes, paralelismo, filas longas, retomada e manipulação de arquivos locais;
- sobreviver a fechamento de aba, suspensão do navegador e quedas de conexão;
- entregar o resultado final no sistema operacional do usuário (pastas organizadas, arquivos prontos);
- concentrar a proposta de valor paga: **volume, automação e recorrência**.

**Nunca coloque na extensão:**
- processamento que dependa de manter uma aba aberta por muito tempo;
- acesso amplo e desnecessário ao sistema de arquivos;
- coleta de dados que não sejam estritamente necessários para a tarefa;
- a experiência completa que deveria ser o motivo de pagar pelo desktop.

## Contrato entre as camadas

| Ponto de contato | Regra |
|---|---|
| **Handoff** | A extensão abre o desktop por deep link com um resumo da tarefa; nunca pede para o usuário repetir passos. |
| **Licença** | Uma compra vale para as duas camadas, com ativação simples (chave ou login) e recuperação sem atrito. |
| **Limite** | O gate aparece no momento da dor (tentou fazer em lote), não na instalação. |
| **Telemetria** | Extensão e desktop usam os mesmos nomes de evento e propriedades ([taxonomia](telemetria-e-metricas.md)). |
| **Preço** | A extensão é gratuita para sempre no uso unitário; o desktop vende volume e automação. |

## Decisões rápidas

| Se a tarefa... | Então... |
|---|---|
| Resolve em menos de 1 minuto e acontece dentro do navegador | Extensão |
| Precisa de lote, paralelismo ou fila longa | Desktop |
| Precisa do resultado salvo e organizado em pastas locais | Desktop |
| Depende de uma aba aberta e de contexto da página | Extensão |
| É feita uma vez e resolve para sempre | Licença única (Lifetime) |
| É feita toda semana e cresce com o uso | Assinatura / SaaS com limite de instâncias |

## Anti-padrões

- **Extensão-invólucro:** obrigar o usuário a instalar o desktop para obter o primeiro valor.
- **Paywall cedo demais:** cobrar antes de o usuário sentir que a ferramenta funciona.
- **Dois produtos desconectados:** extensão e desktop com contas, licenças e dados diferentes.
- **Limite invisível:** o usuário descobre o limite só quando é bloqueado.
- **Feature-paridade:** repetir no desktop exatamente o que a extensão já faz, em vez de vender volume.

## Leia também

- [extensao-vs-desktop.md](extensao-vs-desktop.md) — checklist completo de decisão e matriz de capacidades.
- [telemetria-e-metricas.md](telemetria-e-metricas.md) — taxonomia de eventos, privacidade e North Star.
- [03-metricas](../03-metricas/README.md) — metas e regras de decisão.
