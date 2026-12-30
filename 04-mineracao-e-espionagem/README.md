# 04 · Mineração e Espionagem de Demanda

> O FÁBRICA não cria demanda: encontra a demanda que já existe, mede a intenção e decide se vale construir.

## Onde procurar

| Fonte | O que extrair | Sinal de fundo de funil |
|---|---|---|
| **YouTube (autocomplete e busca)** | Perguntas digitadas, vídeos ordenados por relevância | "como", "grátis", "sem", "offline", "em lote", "antes que expire" |
| **Google (autocomplete e "as pessoas também perguntam")** | Variações de linguagem e objeções | Perguntas com "como fazer", "qual melhor", "alternativa a" |
| **Canais concorrentes** | Vídeos com muitas views em canais pequenos ou recentes | Views altas ÷ idade do vídeo e poucos inscritos = demanda sem oferta |
| **Comentários dos concorrentes** | Dores repetidas, pedidos de função, reclamações de preço | Mesma pergunta aparecendo em vídeos diferentes |
| **Lojas de extensões (reviews)** | O que falta, o que quebra, o que irrita | Reviews negativas de 1 a 2 estrelas de concorrentes pagos |
| **Comunidades e fóruns públicos** | Vocabulário real do usuário | "Alguém conhece uma ferramenta que..." |
| **Termos de busca do próprio produto** | Consultas internas e dúvidas de suporte | Pedidos de "fazer em lote", "automatizar", "exportar" |

**Regras de coleta:** apenas dados públicos, sem scraping agressivo, respeitando os termos de uso de cada plataforma. Nunca colete dados privados de usuários.

## Filtro de intenção (Search-to-Sale)

Priorize buscas com **intenção de ação**, não de informação:

| Tipo de busca | Exemplo genérico | Prioridade |
|---|---|---|
| **Transacional / ferramenta** | "baixar aulas offline", "organizar relatórios em lote" | 🔥 Máxima |
| **Comparação** | "alternativa a [ferramenta]", "[ferramenta] grátis" | 🔥 Alta |
| **Urgência / risco** | "curso expira, como salvar", "recuperar arquivos antes de..." | 🔥 Alta |
| **Como fazer manual** | "como fazer isso sem programa" | Média |
| **Informacional** | "o que é [tema]" | Baixa — não converta orçamento aqui |

## Score de Oportunidade (0 a 24)

Pontue cada critério de **0 a 4**. A pontuação deve ser feita antes de qualquer linha de código ou roteiro.

| Critério | 0 | 2 | 4 |
|---|---|---|---|
| **Demanda de busca** | Sem resultados | Autocomplete aparece | Autocomplete + vídeos recentes com volume |
| **Intenção de compra** | Curiosidade | Interesse | Pessoa já paga ou já gastou caro para resolver |
| **Dor imediata** | Pode esperar | Incômodo | Precisa resolver nesta semana / risco concreto |
| **Viabilidade em 1 clique** | Processo complexo | Alguns passos | Instalar → resolver |
| **Concorrência fraca** | Líder forte e barato | Concorrentes caros/limitados | Inexistente ou experiência ruim |
| **Potencial de recorrência / upsell** | Uso único | Uso mensal | Uso semanal → desktop/SaaS |

### Decisão

| Score | Decisão | Próximo passo |
|---|---|---|
| **18–24** | ✅ Aprovado para Dev | Abrir projeto em [07-projetos](../07-projetos/) e construir MVP |
| **12–17** | 🧪 Validar barato | 1 vídeo curto + landing simples; medir intenção antes de codar |
| **0–11** | 🪦 Descartar | Registrar no [cemitério](../06-cemitario-de-testes/README.md) o motivo |

## Evidência mínima

Antes de pontuar, junte **3 sinais independentes** de demanda, por exemplo:

1. A palavra-chave aparece no autocomplete do YouTube ou do Google.
2. Existe ao menos um vídeo recente de concorrente com tração desproporcional ao canal.
3. Comentários ou reviews recentes pedem exatamente essa solução.
4. A persona já gasta dinheiro com algo mais caro no mesmo problema.

Sem 3 sinais, o score máximo possível é 17 — ou seja, no máximo "validar barato".

## Espionagem de concorrente

Para cada concorrente aprovado, preencha [modelo-analise-concorrente.md](modelo-analise-concorrente.md). O objetivo não é copiar: é achar o **caminho mais curto para resolver em 1 clique** e onde a oferta atual deixa dinheiro na mesa.

```mermaid
flowchart LR
    S1["Sinais públicos<br/>autocomplete · vídeos · reviews"] --> EV["3 evidências independentes"]
    EV --> SC["Score 0–24"]
    SC -->|"18+"| DEV["Abrir projeto<br/>07 · MVP"]
    SC -->|"12–17"| TEST["1 vídeo + landing<br/>validar intenção"]
    SC -->|"0–11"| CEM["06 · Cemitério"]
    TEST -->|"passou"| DEV
    TEST -->|"não passou"| CEM
```

## Anti-padrões

- **Paixão do fundador:** "eu acho legal" não é demanda.
- **Mercado grande demais:** "qualquer pessoa que usa computador" não tem dor específica.
- **Copiar concorrente forte de frente:** se ele já é barato, grátis e bom, só entre com um ângulo de 10×.
- **Pular a evidência:** score alto sem 3 sinais reais é só wishful thinking.
- **Ignorar prazo:** demanda sazonal (fim de período de curso, fechamento de mês) é oportunidade, mas precisa ser prevista.
