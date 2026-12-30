# 03 · Métricas e Regras de Decisão

> O funil do FÁBRICA mede uma coisa: quantas pessoas saem de uma busca por uma dor até o valor entregue — e quantas pagam para continuar.

## Funil completo

```mermaid
flowchart TD
    A["Impressões<br/>YouTube · Google · lojas"] --> B["Cliques / visitas"]
    B --> C["Instalações"]
    C --> D["Primeiro valor concluído<br/>Ativação"]
    D --> E["Uso recorrente<br/>WAU"]
    E --> F["Limite atingido"]
    F --> G["Upgrade view / checkout"]
    G --> H["Compra"]
    H --> I["Licença ativada<br/>Retenção"]
```

## North Star

**Tarefas de valor concluídas por semana** (usuários únicos que concluíram ao menos uma tarefa de valor × total de tarefas). Ela é a única métrica que não pode cair enquanto as outras sobem.

## KPIs de validação

| Etapa | Métrica principal | Fórmula | Meta | Dono da decisão |
|---|---|---|---|---|
| **Aquisição** | Hook Rate | retenção em 15 s ÷ plays | **> 50%** | Conteúdo |
| **Aquisição** | CTR de thumbnail/busca | cliques ÷ impressões | > 6% | Conteúdo |
| **Ativação** | Instalação → primeiro uso | `first_value_done` ÷ `install` | **> 60%** | Produto/onboarding |
| **Monetização** | Free → Licença / Modo Turbo | `purchase` ÷ ativos no período | **3% a 8%** | Oferta/gate |
| **Monetização** | Checkout → pago | `purchase` ÷ `checkout_started` | > 50% | Checkout |
| **Retenção** | WAU | ativos na semana ÷ instalados ativos | Crescente por 4 semanas | Produto |
| **Retenção** | Recorrência de tarefa | usuários com ≥ 2 tarefas/semana ÷ ativos | Validar Lifetime → SaaS | Produto |

## Regras de decisão

| Se a métrica... | Não faça | Faça |
|---|---|---|
| Hook Rate < 50% | Trocar o body ou a oferta | Trocar o **hook/ângulo**; testar 3 novos H para a mesma dor |
| Retenção até o CTA < 30% | Aumentar duração do vídeo | Encurtar o body, cortar introdução, antecipar a prova |
| CTR < 6% | Mudar o produto | Revisar título, thumbnail e palavra-chave |
| Ativação < 60% | Adicionar features | Remover passos do onboarding; medir onde o usuário para |
| Free → Pago < 3% | Baixar o preço | Revisar **gate**: o limite aparece na dor certa? A oferta é clara? |
| Checkout < 50% | Trocar de plataforma | Simplificar formas de pagamento (Pix), reduzir campos, testar preço |
| WAU baixo | Aumentar volume de conteúdo | Criar hábito: notificação útil, tarefa recorrente, lembrete de valor |
| North Star em queda com instalações subindo | Comemorar instalações | Investigar ativação e qualidade do tráfego; apertar o filtro de dor |

**Cortes de segurança:**

- Três ciclos consecutivos abaixo do corte → **matar** o experimento e registrar no [cemitério](../06-cemitario-de-testes/README.md).
- Um ciclo acima de 2× a meta → **escalar** (produzir variações e aumentar distribuição).
- Sem dado suficiente → **não decidir**; primeiro conserte a instrumentação.

## Ritual e cadência

| Frequência | Duração | O que fazer | Saída |
|---|---|---|---|
| **Diário** | 5 min | Instalações, primeiras tarefas, falhas, caixa | Alerta se algum KPI cair abaixo do corte |
| **Semanal** | 30 min | Funil, Hook Rate dos vídeos, experimentos ativos | Decisão: escalar / iterar / matar |
| **Mensal** | 60 min | Poda, revisão de preço e limites, atualização do cemitério | 1 aposta nova + lições registradas |

## Como preencher

Use [kpis.csv](kpis.csv) como planilha semanal. Uma linha por semana e canal. Calcule as métricas derivadas na própria planilha:

```text
hook_rate        = retencao_15s / views
ctr              = cliques / impressoes
ativacao         = primeiro_valor / instalacoes
conversao_free   = upgrades / usuarios_semanais
receita_por_ativo = receita / usuarios_semanais
```

## Unit economics para micro-SaaS

| Indicador | Fórmula simples | Leitura |
|---|---|---|
| Ticket médio | receita ÷ upgrades | Define o teto de CAC |
| Receita por usuário ativo | receita ÷ usuários semanais | Compara canais e semanas |
| CAC orgânico | custo de produção de conteúdo ÷ aquisições | Deve ser próximo de zero em regime |
| Payback | ticket ÷ receita semanal incremental | Para Lifetime, olhe margem, não payback |
| LTV simples | ticket × compras por usuário × retenção | Só faz sentido com recorrência real |

> Em micro-SaaS com tráfego orgânico, o canal é o ativo. Meça o custo por aquisição mesmo quando o custo é só o seu tempo.
