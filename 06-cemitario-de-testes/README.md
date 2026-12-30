# 06 · Cemitério de Testes e Falhas

> **Regra para pessoas e IA:** consulte este arquivo antes de sugerir qualquer nova estratégia, código ou copy. Repetir um erro já documentado é desperdício de tempo e de dinheiro.

**Como usar**

- **Só adicione, nunca apague.** Se precisar corrigir, acrescente uma nova entrada com data.
- **Toda aposta morta entra aqui** — nicho, técnica, copy ou preço.
- **Toda aposta que deu certo também ganha uma linha** no final, com o aprendizado a replicar.
- **Seja específico:** registre o número, a data e o que realmente foi testado.
- Antes de abrir um novo projeto em [07-projetos](../07-projetos/README.md), faça uma busca por palavras-chave neste arquivo.

---

## 1. Nichos e ideias descartadas

| Data | Nicho / ideia | Motivo do descarte | Evidência | Evitar de novo? |
|---|---|---|---|---|
| *(exemplo)* AAAA-MM-DD | [nicho] | Sem volume de busca ou dor pouco imediata | Score < 12/24 | Sim |

**Perguntas para registrar:** qual foi o score de oportunidade? Houve 3 evidências independentes? O público já gasta dinheiro para resolver?

---

## 2. Falhas técnicas e bloqueios

| Data | Projeto | O que foi tentado | Por que falhou / bloqueou | Contorno encontrado | Status |
|---|---|---|---|---|---|
| *(exemplo)* AAAA-MM-DD | [projeto] | [método/API/script] | [bloqueio] | [alternativa ou "nenhum"] | 🪦 Morto / ⚠️ Contornado |

**Perguntas para registrar:** era limitação de plataforma, de permissão ou de arquitetura? Foi bloqueio definitivo ou só custo alto? Existe alternativa estável?

---

## 3. Falhas de copy, preço e funil

| Data | O que mudou | Hipótese | Métrica antes | Métrica depois | Veredito | Aprendizado |
|---|---|---|---|---|---|---|
| *(exemplo)* AAAA-MM-DD | [preço/CTA/oferta] | [hipótese] | [valor] | [valor] | 🪦 Não deu certo | [lição] |

**Perguntas para registrar:** foi uma variável única? A mudança derrubou Hook Rate, ativação ou conversão? O problema era promessa, oferta ou público?

---

## 4. Riscos, limites e conformidade

Registre aqui práticas descartadas por risco legal, de privacidade ou de termos de plataforma — mesmo que funcionassem tecnicamente.

| Data | Prática | Risco | Decisão |
|---|---|---|---|
| *(exemplo)* AAAA-MM-DD | [prática] | Violação de direitos autorais / ToS / LGPD | Não fazer |

---

## 5. Acertos que merecem ser replicados

| Data | Projeto | O que foi feito | Resultado | Aprendizado para replicar |
|---|---|---|---|---|
| AAAA-MM-DD | [projeto] | Busca de fundo de funil + demo real sem cortes + preço de impulso | [métrica] | Dor imediata + prova visual + ticket acessível converte |

**Perguntas para registrar:** qual foi o gatilho do resultado? É replicável em outro nicho? O que depende do contexto?

---

## 6. Ficha de experimento (template)

Toda aposta deve ser registrada também em [templates/ficha-de-experimento.md](../templates/ficha-de-experimento.md), com hipótese, métrica primária, corte de decisão e aprendizado.

```markdown
### [AAAA-MM-DD] — Teste NN: [nome curto]
- **Projeto / nicho:** 
- **Hipótese:** Se [mudança], então [métrica] vai [direção] porque [razão].
- **Variável testada:** [ ] Hook  [ ] Body  [ ] CTA  [ ] Preço  [ ] Produto  [ ] Outro
- **Corte de decisão:** [meta numérica] em [prazo]
- **Resultado:** 
- **Veredito:** [ ] Deu certo  [ ] Não deu certo  [ ] Inconclusivo
- **Aprendizado para a próxima rodada:** 
- **Onde registrar a próxima ação:** [projeto / cemitério]
```
