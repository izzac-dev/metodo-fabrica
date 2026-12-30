# 05 · Engenharia e Desenvolvimento

> Velocidade sem padrão vira dívida. O objetivo é sair da dor validada para um MVP que resolve em 1 clique, com demo real e telemetria mínima.

## Fluxo padrão

```mermaid
flowchart LR
    A["1 · Observar<br/>interface e fluxo"] --> B["2 · Mapear<br/>requisições · DOM · atalhos"]
    B --> C["3 · Prototipar<br/>caminho mais curto"]
    C --> D["4 · MVP<br/>resolve a dor principal"]
    D --> E["5 · Instrumentar<br/>eventos mínimos"]
    E --> F["6 · Demo real<br/>sem cortes"]
    F --> G["7 · Registrar<br/>DEV-LOG + testes"]
    G -->|"aprendizado"| A
```

### 1. Observação visual primeiro

Antes de pensar em arquitetura, mapeie a interface e o fluxo do usuário. O produto precisa parecer **1 clique**: instalar, apertar, resolver. Se o fluxo exigir mais de 3 decisões, simplifique antes de codar.

### 2. Engenharia reversa do fluxo

Para interoperar com sistemas existentes, analise requisições de rede, estrutura da página e scripts de referência para encontrar o caminho mais curto e estável. O objetivo é **interoperabilidade e eficiência**, não cópia.

- Nunca copie código proprietário de terceiros.
- Respeite licenças, termos de uso e a legislação aplicável.
- Prefira APIs públicas e extensões oficiais quando existirem.
- Registre no DEV-LOG qualquer limitação técnica ou bloqueio encontrado (e leve para o [cemitério](../06-cemitario-de-testes/README.md) se for estrutural).

### 3. Protótipo do caminho mais curto

- Escolha a solução com menos dependências e menos permissões.
- Valide a viabilidade em 1 dia de trabalho; se não der, o escopo está grande demais.
- Faça um spike descartável se a tecnologia for incerta — mas não o chame de produto.

### 4. MVP funcional

Construa só o que resolve a **dor principal**. Nada de configurações avançadas, temas, i18n ou integrações que ninguém pediu.

Critérios de escopo:

- [ ] O usuário entende o que fazer sem tutorial.
- [ ] A primeira tarefa conclui em menos de 30 segundos.
- [ ] O resultado é visível e utilizável (arquivo, pasta, download, relatório).
- [ ] Erros mostram o que fazer, não apenas "falhou".
- [ ] Limite gratuito e caminho de upgrade estão claros.

### 5. Instrumentação

Instale os eventos mínimos de [telemetria](../01-arquitetura-produto/telemetria-e-metricas.md) antes de divulgar: `install`, `first_value_done`, `task_completed`, `limit_reached`, `upgrade_view`, `purchase`. Sem isso, o lançamento é um chute.

### 6. Demo real sem cortes

Se a gravação da ferramenta resolvendo o problema quebra, não está pronto. Grave a tela inteira no momento crítico, com cursor visível. Use aceleração só em etapas repetitivas e óbvias.

### 7. Registro obrigatório

- Toda alteração estrutural ou correção de bug vai para o `02-dev-log.md` do projeto.
- Todo experimento vai para o `03-testes-e-metricas.md` do projeto.
- Toda hipótese que falhou vai para o [cemitério](../06-cemitario-de-testes/README.md).

## Padrões técnicos essenciais

### Segurança e privacidade

- **Menor privilégio:** peça apenas as permissões necessárias para a tarefa.
- **Processamento local por padrão:** dados do usuário não saem da máquina sem necessidade declarada.
- **Sem segredos no código:** chaves de licença e APIs em armazenamento seguro do SO ou variáveis de ambiente.
- **Atualizações assinadas** no desktop e revisão de permissões na extensão.

### Qualidade mínima

- Uma tarefa = um teste manual documentado no DEV-LOG.
- Logs sem dados sensíveis (nada de URL visitada, nome de arquivo ou conteúdo).
- Versão semântica: `MAJOR.MINOR.PATCH`.
- Release só quando o checklist de [extensão vs. desktop](../01-arquitetura-produto/extensao-vs-desktop.md) estiver completo.

## Definition of Done

- [ ] Ativação: instalar → primeiro valor em < 30 s.
- [ ] Demo real executa sem cortes.
- [ ] Eventos mínimos disparando corretamente.
- [ ] Limite gratuito e upgrade descritos com honestidade.
- [ ] DEV-LOG atualizado.
- [ ] Experimento registrado com hipótese e métrica.
- [ ] Nenhum dado sensível coletado ou logado.

## Leia também

- [padrao-arquitetura-e-cli.md](padrao-arquitetura-e-cli.md) — estrutura de projeto, convenções de CLI e registro de decisões.
- [01-arquitetura-produto](../01-arquitetura-produto/README.md) — fronteira entre extensão e desktop.
