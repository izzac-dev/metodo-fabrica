# Convenção de Nomenclatura da Content Farm

> Padrão obrigatório para todo ativo de conteúdo. Nomes são API: automação, busca, edição e análise dependem deles.

## Formato canônico

```text
[BLOCO][NUMERO]_[ANGULO]_[TEMA]_[FORMATO].mp4
```

| Campo | Valores | Regra |
|---|---|---|
| **BLOCO** | `H`, `B`, `C` | H = Hook · B = Body · C = CTA |
| **NUMERO** | `001` a `999` | 3 dígitos, com zeros à esquerda; sequencial por bloco |
| **ANGULO** | código da [matriz](matriz-de-angulos-de-dor.md) | 1 palavra, maiúscula, sem acento |
| **TEMA** | slug do assunto | 1 a 3 palavras unidas por `-`? Ver regra abaixo |
| **FORMATO** | `VERTICAL`, `HORIZONTAL`, `SQUARE` | 9:16, 16:9, 1:1 |

### Regras de ouro

- **Sem acentos, sem espaços, sem cedilha** — apenas `A-Z`, `0-9`, `_`.
- **Sem `final`, `v2`, `novo`, `copy`** no nome do arquivo final. Versão fica no metadado.
- **Nunca reutilize um ID** para conteúdo diferente: IDs são imutáveis.
- **Tema em uma única palavra** ou sigla (ex.: `AULAS`, `RELATORIO`, `LOTE`). Prefira códigos estáveis a frases.
- **Extensão sempre minúscula:** `.mp4`.
- **9:16** é o formato de volume; **16:9** é o formato de SEO e venda.

## Expressão regular de validação

```regex
^(H|B|C)[0-9]{3}_[A-Z0-9]+_[A-Z0-9]+_(VERTICAL|HORIZONTAL|SQUARE)\.mp4$
```

Teste rápido no PowerShell:

```powershell
Get-ChildItem *.mp4 | Where-Object { $_.Name -notmatch '^(H|B|C)[0-9]{3}_[A-Z0-9]+_[A-Z0-9]+_(VERTICAL|HORIZONTAL|SQUARE)\.mp4$' } | Select-Object Name
```

## Exemplos válidos

```text
H001_PERDA_AULAS_VERTICAL.mp4
H002_PRAZO_AULAS_VERTICAL.mp4
H003_TEMPO_AULAS_HORIZONTAL.mp4
B001_DEMO_AULAS_VERTICAL.mp4
B002_DEMO_AULAS_HORIZONTAL.mp4
C001_LICENCA_AULAS_VERTICAL.mp4
C002_URGENCIA_AULAS_HORIZONTAL.mp4
H014_TEMPO_RELATORIO_HORIZONTAL.mp4
```

## Exemplos inválidos

| Nome | Problema |
|---|---|
| `hook 1 - perda de aulas.mp4` | espaços, acento, sem padrão |
| `H1_PERDA_AULAS_VERTICAL.mp4` | número sem 3 dígitos |
| `H001_perda_aulas_vertical.mp4` | minúsculas fora do padrão |
| `H001_PERDA_AULAS_VERTICAL_final.mp4` | sufixo proibido |
| `H001_PERDA_DE_AULAS_VERTICAL.mp4` | tema com múltiplas palavras |
| `H001_PERDA_AULAS.mp4` | formato ausente |

## Metadados (planilha de tracking)

O nome do arquivo identifica o bloco; a planilha carrega o resto. Use [templates/tracking-conteudo.csv](../templates/tracking-conteudo.csv):

| Coluna | Descrição |
|---|---|
| `id` | `H001`, `B001`, `C001`… |
| `bloco` | `H`, `B` ou `C` |
| `angulo` | Código do ângulo |
| `tema` | Tema/slug |
| `formato` | `VERTICAL`, `HORIZONTAL`, `SQUARE` |
| `arquivo` | Nome completo do arquivo |
| `duracao_s` | Duração em segundos |
| `data_publicacao` | `AAAA-MM-DD` |
| `plataforma` | `shorts`, `youtube`, `tiktok`, `reels` |
| `views` | Visualizações no corte |
| `retencao_15s` | Retenção em 15 s (0–1) |
| `hook_rate` | Retenção ÷ views iniciais |
| `cliques` | Cliques no link/CTA |
| `status` | `ativo`, `escalar`, `remixar`, `morto` |
| `proximo_teste` | Próxima variação planejada |

## Versionamento

- O arquivo publicado é **imutável**. Se precisar mudar algo, crie um novo `ID` (ex.: `H002`) ou registre a versão no metadado.
- **Renders** combinam IDs existentes — não geram IDs novos: `R_H001_B001_C001` pode ser usado como nome de render na pasta `renders/` (fora da convenção dos blocos-fonte).
- O histórico de mudanças de padrão desta convenção deve ser registrado aqui, com data e motivo.
