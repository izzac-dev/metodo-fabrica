# Extensão vs. Desktop — Critérios de Decisão

> Use este checklist antes de escrever a primeira linha de código. A camada errada destrói a ativação ou inviabiliza a monetização.

## 1. Perguntas de triagem

Responda em ordem. A primeira resposta "sim" define a camada principal:

1. **O usuário precisa do resultado em lote, com muitos itens ou em paralelo?** → Desktop.
2. **O resultado precisa ficar salvo/organizado fora do navegador?** → Desktop.
3. **A tarefa exige mais de 1 minuto de processamento contínuo ou retomada após fechar a aba?** → Desktop.
4. **A tarefa acontece em 1 página e resolve em poucos cliques?** → Extensão.
5. **O usuário já está com a aba aberta e quer resolver ali mesmo?** → Extensão.
6. **A tarefa é feita semanalmente e cresce com o volume?** → Desktop (assinatura) ou híbrido com gate.

## 2. Matriz de capacidades

| Capacidade | Extensão | Desktop | Observação |
|---|---|---|---|
| Ação em 1 clique no contexto da página | ✅ | ⚠️ | Extensão vence em atrito |
| Instalação em segundos, sem cadastro | ✅ | ❌ | Ativação imediata |
| Distribuição orgânica na loja | ✅ | ⚠️ | Loja = canal de busca |
| Lote grande e paralelismo | ⚠️ | ✅ | Motor do desktop |
| Fila com pausa e retomada | ⚠️ | ✅ | Independe da aba |
| Manipulação de pastas e arquivos locais | ⚠️ | ✅ | Precisa de permissão do SO |
| Atualização silenciosa e assinada | ⚠️ | ✅ | Canal próprio |
| Licenciamento e modo trial | ⚠️ | ✅ | Checkout próprio |
| Uso offline pleno | ❌ | ✅ | Dependência do navegador |

> ✅ nativo · ⚠️ possível com limitações · ❌ inadequado

## 3. Limitações reais da extensão

- O ciclo de vida do service worker é controlado pelo navegador — não conte com processos longos em segundo plano.
- O armazenamento local é limitado e pode ser limpo pelo usuário.
- Acesso ao sistema de arquivos é restrito e exige gesto explícito do usuário.
- Permissões amplas assustam na instalação e podem atrasar a revisão da loja.
- Regras de cada loja mudam: valide a política antes de apostar o produto inteiro na camada gratuita.

## 4. Quando criar o desktop

Crie o desktop quando **pelo menos dois** sinais aparecerem:

- [ ] Usuários pedindo "fazer vários de uma vez" ou "em lote".
- [ ] Tarefas abandonadas por fechamento de aba ou tempo esgotado.
- [ ] Usuários criando planilhas ou processos manuais ao redor da extensão.
- [ ] Demanda por automação recorrente (agendamento, fila, retomada).
- [ ] Volume de uso gratuito alto, mas sem disposição de pagar pelo caso unitário.

Enquanto os sinais não existirem, o desktop é desperdício de foco.

## 5. Design do gate (Free → Pago)

O gate precisa ser **contextual, previsível e honesto**:

| Elemento | Regra |
|---|---|
| Onde aparece | No momento em que o usuário tenta exceder o limite ou pede lote/automação |
| O que diz | "O plano gratuito resolve 3 tarefas por dia. Para processar em lote, use o Modo Turbo." |
| O que não faz | Não bloqueia o primeiro valor; não esconde o limite; não usa contagem regressiva falsa |
| Urgência | Só real: prazo do usuário, risco de perda do trabalho, custo de continuar manual |
| Preço | Ticket de impulso para o caso unitário; plano maior só se houver uso recorrente |
| Caminho de volta | Usuário pode continuar no gratuito e entender exatamente o que ganha pagando |

## 6. Checklist de lançamento

- [ ] Usuário instala e conclui a primeira tarefa sem criar conta.
- [ ] O resultado aparece na tela em menos de 30 segundos no caso unitário.
- [ ] O limite gratuito está descrito na loja, na extensão e no site.
- [ ] O handoff extensão → desktop não pede que o usuário repita a configuração.
- [ ] A licença funciona nas duas camadas e pode ser recuperada por e-mail.
- [ ] Os eventos mínimos de telemetria estão disparando ([taxonomia](telemetria-e-metricas.md)).
- [ ] A demo real roda sem cortes no vídeo de vendas.
