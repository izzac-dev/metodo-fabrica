# Telemetria e Métricas de Produto

> Meça o mínimo que permite decidir. Telemetria demais atrasa o lançamento; telemetria de menos deixa o produto cego.

## North Star Metric

**Tarefas de valor concluídas por semana (WAU × tarefas concluídas).**

Ela captura valor real entregue — não instalações, não logins, não cliques. Se essa métrica cresce, aquisição, ativação, produto e monetização estão, no mínimo, conversando entre si.

```mermaid
flowchart LR
    I["Instalações"] --> A["Primeiro valor concluído<br/>Ativação"]
    A --> U["Uso recorrente<br/>WAU"]
    U --> T["Tarefas de valor / semana<br/>North Star"]
    U --> L["Limite atingido"]
    L --> G["Upgrade / checkout"]
    G --> P["Compra"]
    P --> R["Retenção e expansão"]
```

## Taxonomia mínima de eventos

| Evento | Quando dispara | Propriedades | Alimenta |
|---|---|---|---|
| `install` | Primeira execução após instalar | `version`, `source`, `browser`, `os` | Instalações, atribuição |
| `onboarding_step` | Cada passo do onboarding | `step`, `completed` | Ativação, fricção |
| `first_value_done` | Usuário conclui a tarefa principal pela 1ª vez | `task_type`, `duration_s`, `mode` | **Ativação** |
| `task_completed` | Cada tarefa concluída | `task_type`, `mode`, `items`, `duration_s` | Engajamento, North Star |
| `task_failed` | Falha de execução | `task_type`, `error_code`, `stage` | Qualidade, suporte |
| `limit_reached` | Usuário atinge o limite gratuito | `limit_type`, `used`, `plan` | Paywall, conversão |
| `upgrade_view` | Tela/popup de upgrade exibido | `trigger`, `plan`, `price` | Intenção de compra |
| `checkout_started` | Usuário vai para o checkout | `plan`, `trigger`, `method` | Conversão de checkout |
| `purchase` | Pagamento confirmado | `plan`, `price`, `method`, `currency` | Receita, free → pago |
| `licence_activated` | Licença ativada no app | `plan`, `device_platform` | Ativação de pago |
| `weekly_active` | 1 evento por usuário ativo na semana | `week` | **WAU**, retenção |

> Regra: **um evento por acontecimento de valor**. Não crie eventos para microcliques de interface.

## Fórmulas principais

| Métrica | Fórmula | Meta |
|---|---|---|
| Ativação | `first_value_done` ÷ `install` | > 60% |
| Free → Pago | `purchase` ÷ usuários ativos no período | 3% a 8% |
| Conversão de checkout | `purchase` ÷ `checkout_started` | > 50% |
| Intenção de upgrade | `upgrade_view` ÷ `limit_reached` | > 40% |
| Retenção semanal | usuários ativos na semana N ÷ ativos na semana 0 | Crescente nas 4 primeiras semanas |
| North Star | `task_completed` (usuários únicos) / semana | Crescente |

## Princípios de privacidade e confiança

- **Sem PII:** nunca envie URLs visitadas, nomes de arquivos, conteúdo baixado, e-mails ou identificadores de conteúdo.
- **Identificador de instalação:** aleatório e rotativo; não derive de dados do dispositivo.
- **Opt-in claro:** telemetria explicada em 1 frase na instalação e desativável nas configurações.
- **Minimização:** se a métrica não tem regra de decisão em [03-metricas](../03-metricas/README.md), não colete.
- **LGPD:** informe a finalidade, o responsável e o canal de contato; mantenha os dados pelo menor prazo necessário.
- **Agregação:** relatórios só com dados agregados; nunca exponha eventos individuais.

## Stack sugerida (independente de fornecedor)

| Necessidade | Opção leve | Por quê |
|---|---|---|
| Eventos de produto | Endpoint próprio + banco analítico ou ferramenta self-hosted | Custo baixo e controle dos dados |
| Erros | Crash reporting com opt-in | Qualidade sem violar privacidade |
| Receita | Planilha/BI simples conectado ao checkout | Decisão semanal, sem overengineering |
| Dashboard | Uma página com funil, WAU, conversão e North Star | Menos vaidade, mais ação |

## Ritual de leitura

1. **Diário (5 min):** instalações, primeiras tarefas concluídas, falhas, caixa do dia.
2. **Semanal (30 min):** funil completo, Hook Rate dos vídeos, experimentos ativos, decisão escalar/iterar/matar.
3. **Mensal (60 min):** poda do que não gerou aprendizado, atualização do [cemitério](../06-cemitario-de-testes/README.md), revisão de preço e limites.
