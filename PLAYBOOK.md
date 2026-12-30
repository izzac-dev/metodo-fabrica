# PLAYBOOK MESTRE — MÉTODO FÁBRICA

> Documento-fonte do método. Leia este arquivo e o [cemitério de testes](06-cemitario-de-testes/README.md) antes de propor qualquer ideia, código, oferta ou copy.

## 1. Diretriz principal de negócio

- **Objetivo:** criar e escalar micro-ferramentas utilitárias (extensões de navegador e softwares leves) com alto potencial de venda e custo de aquisição próximo de zero.
- **Público:** pessoas que já investiram dinheiro em algo caro (curso, mentoria, software) e precisam de uma solução rápida para destravar, automatizar ou proteger esse investimento.
- **Canal de aquisição:** tráfego orgânico de fundo de funil — SEO no YouTube e no Google — capturando buscas de intenção imediata.
- **Proposta de valor:** resolver em 1 clique o que o concorrente cobra caro ou faz de forma complexa.

## 2. Padrão de conversão e oferta

- **Vídeo de vendas (SEO):** direto ao ponto, focado na dor imediata, seguido de demonstração prática na tela **sem cortes** no momento do funcionamento real.
- **Prova visual imediata:** mostrar o resultado final nos primeiros segundos, antes de explicar o processo.
- **Monetização:** ticket de entrada acessível com foco em conversão rápida (Pix / pagamento único) ou planos competitivos baseados em limite de uso e instâncias.
- **Urgência real:** ancorar a decisão de compra em um risco concreto do usuário (prazo expirando, arquivos perdidos, tarefa inviável de fazer à mão).
- **Ancoragem de preço:** comparar com o valor já gasto pelo público e com o custo/hora da solução manual — nunca com o concorrente mais barato.

## 3. Regras de operação

- **Consultar o cemitério primeiro:** nenhuma nova aposta é proposta sem checar o que já falhou em [06-cemitario-de-testes](06-cemitario-de-testes/README.md).
- **Registrar tudo:** todo experimento entra com hipótese, resultado, veredito e aprendizado. O que deu certo também é registrado.
- **Velocidade com padrão:** código limpo, escopo mínimo e zero desperdício de tempo. O MVP precisa provar a dor principal, não impressionar.
- **1 variável por teste:** nunca mude hook, body e oferta na mesma rodada.
- **Demo é o produto:** se a demonstração real quebra ou precisa de cortes, o produto ainda não está pronto.
- **Decisão por métrica:** escalar, iterar ou matar seguindo as regras de [03-metricas](03-metricas/README.md), não por opinião.

## 4. Regra de operação para IA

- Sempre ler `PLAYBOOK.md` e `06-cemitario-de-testes/README.md` antes de propor ideia, código ou copy.
- Manter histórico rigoroso do que foi testado, separando claramente acertos de falhas.
- Sugerir sempre o próximo passo mais curto e barato que gere aprendizado.
- Nunca sugerir caminhos que violem direitos autorais, termos de plataformas ou privacidade de usuários.

## 5. Definição de "pronto"

Um projeto só avança de fase quando cumpre os critérios da fase atual em [07-projetos](07-projetos/README.md):

| Fase | Critério de saída |
|---|---|
| Descoberta | Score de oportunidade ≥ 18/24 em [04-mineracao-e-espionagem](04-mineracao-e-espionagem/README.md) |
| Validação | 1 vídeo de SEO com Hook Rate > 50% ou sinal claro de compra |
| Construção | MVP em 1 clique, demo real sem cortes, telemetria mínima instalada |
| Escala | Conversão Free → Pago ≥ 3% e uso recorrente semanal |
| Aposentadoria | Sem sinal de tração após 2 ciclos de experimento — registrar no cemitério |
