# 07 · Projetos

> Cada produto ativo tem uma pasta própria com três documentos vivos: escopo/oferta, DEV-LOG e histórico de testes. Sem burocracia, sem exceção.

## Ciclo de vida

```mermaid
flowchart LR
    D["Descoberta<br/>score ≥ 18/24"] --> V["Validação<br/>1 vídeo + sinal de compra"]
    V --> C["Construção<br/>MVP em 1 clique"]
    C --> E["Escala<br/>conversão ≥ 3% · WAU"]
    E --> R["Revisão<br/>mensal"]
    V -->|"sem sinal"| X["🪦 Cemitério"]
    C -->|"bloqueio estrutural"| X
    E -->|"sem tração em 2 ciclos"| X
    R --> E
```

| Status | Critério | Foco |
|---|---|---|
| 🧪 **Validando** | Score aprovado, landing/vídeo no ar | Medir intenção antes de codar |
| 🔧 **Construindo** | Sinal de compra ou dor urgente confirmada | MVP e demo real |
| 📈 **Escalando** | Conversão Free → Pago ≥ 3% e WAU crescente | Volume de conteúdo e otimização |
| 📉 **Revisando** | Métricas em queda | Diagnóstico e 1 variável por teste |
| 🪦 **Aposentado** | Sem tração após 2 ciclos | Registrar no cemitério e liberar foco |

## Estrutura de cada projeto

Copie a pasta [`_template`](_template/) para `07-projetos/<slug-do-projeto>/`:

```text
07-projetos/
└── nome-do-projeto/
    ├── 01-escopo-e-oferta.md      # o que é, para quem, dor, preço, status
    ├── 02-dev-log.md              # decisões técnicas e mudanças versionadas
    └── 03-testes-e-metricas.md    # experimentos, resultados e KPIs
```

**Regras:**

- Abra o projeto somente após o score de oportunidade em [04-mineracao-e-espionagem](../04-mineracao-e-espionagem/README.md).
- Atualize o DEV-LOG a cada mudança estrutural ou correção de bug relevante.
- Registre todo experimento em `03-testes-e-metricas.md` e na [ficha de experimento](../templates/ficha-de-experimento.md).
- O que falhar vai também para o [cemitério](../06-cemitario-de-testes/README.md).
- **Privacidade:** não publique dados pessoais de clientes, chaves, segredos ou informações comerciais sensíveis.

## Caso validado 01 — Extensão utilitária de acesso offline

> Registro de referência para calibrar o método. Detalhes de implementação, marcas de terceiros e dados de clientes ficam fora do repositório público.

| Campo | Resultado |
|---|---|
| **Produto** | Extensão de navegador para backup e uso offline de conteúdos adquiridos |
| **Dor atacada** | Perda de acesso ao conteúdo após o prazo de expiração |
| **Público** | Pessoas que já pagaram caro por cursos e não querem perder o investimento |
| **Canal** | YouTube SEO — tutorial horizontal com demonstração real sem cortes |
| **Tráfego** | 100% orgânico |
| **Resultado** | **R$ 30.000,00 em 3 meses** |
| **Ticket** | R$ 47,90 (pagamento único) |
| **Veredito** | ✅ Deu certo |

**O que replicar:**

1. Busca de fundo de funil ("como salvar…", "antes que expire") em vez de conteúdo genérico.
2. Demonstração real, sem cortes, do produto resolvendo a dor.
3. Prova visual nos primeiros segundos: resultado final antes do processo.
4. Preço de impulso, pagamento único via Pix, com urgência real ancorada no prazo do usuário.
5. Extensão gratuita como porta de entrada e canal de distribuição orgânica.

**Uso responsável:** ao replicar, verifique a legalidade, os termos de uso das plataformas envolvidas e os direitos autorais. O framework não endossa violação de direitos de terceiros.

## Projetos ativos

| Projeto | Status | Dor | Canal | Resultado | Pasta |
|---|---|---|---|---|---|
| *(preencha ao abrir um novo projeto)* | | | | | |
