# Padrão de Arquitetura e CLI

> Convenções mínimas para que qualquer projeto do FÁBRICA seja fácil de rodar, testar, empacotar e dar manutenção — inclusive por outra pessoa ou por IA.

## 1. Princípios

1. **Interface antes da função:** mapeie o fluxo de 1 clique (telas, estados, feedback) antes de estruturar funções complexas.
2. **Caminho mais curto e estável:** para interoperar com sistemas de terceiros, prefira APIs públicas, formatos documentados e pontos de extensão oficiais.
3. **Uma responsabilidade por módulo:** entrada/saída, regra de negócio e interface separadas.
4. **Zero configuração inicial:** funciona ao instalar; configuração é opcional.
5. **Observabilidade sem PII:** logs técnicos, sem conteúdo do usuário.

## 2. Estrutura de projeto sugerida

```text
projeto/
├── README.md              # o que é, como instalar, como usar, limites
├── CHANGELOG.md           # versão semântica + mudanças visíveis
├── docs/
│   ├── 01-escopo-e-oferta.md
│   ├── 02-dev-log.md
│   └── 03-testes-e-metricas.md
├── src/                   # código-fonte
│   ├── core/              # regras de negócio puras
│   ├── adapters/          # integrações com navegador, SO, rede
│   └── ui/                # interface (popup, janela, cli)
├── scripts/               # build, empacotamento, release
├── tests/                 # testes automatizados e fixtures
├── assets/                # ícones e imagens leves
└── manifest.json | package.json | pyproject.toml
```

> Extensões: `manifest.json` na raiz. Desktop: instalador gerado em `dist/` (fora do Git). Nunca comite binários, chaves ou dados de usuário.

## 3. Convenções de CLI

Se o projeto tiver linha de comando (ou um utilitário interno), siga:

| Convenção | Regra |
|---|---|
| Comando base | `nome-da-ferramenta <verbo> [opções]` |
| Verbos comuns | `run`, `batch`, `config`, `license`, `doctor` |
| `--dry-run` | Mostra o que faria, sem modificar nada |
| `--json` | Saída legível por máquina (uma linha JSON) |
| `--output <caminho>` | Define destino do resultado |
| `--verbose` | Log detalhado (sem dados sensíveis) |
| `--version` | Versão semântica |
| Códigos de saída | `0` sucesso · `1` erro de uso · `2` erro de execução · `3` licença/limite |
| Ajuda | `--help` em todo verbo, com 1 exemplo real |
| Configuração | Arquivo local + variáveis de ambiente; nunca segredo em texto plano no repositório |

**Contrato de saída:**

- Sucesso: resumo legível em `stderr` (ou stdout em modo humano) e resultado em `--output`; em `--json`, o objeto vai para stdout.
- Erro: mensagem acionável ("o arquivo X não existe; rode `... --dry-run`") — nunca só "erro 1".

## 4. Checklist de arquitetura

- [ ] O fluxo de primeira execução tem no máximo 3 passos.
- [ ] Responsabilidades separadas entre `core`, `adapters` e `ui`.
- [ ] Nenhuma permissão além do necessário (extensão: manifest enxuto).
- [ ] Limites de plano/gratuito centralizados em um único módulo.
- [ ] Eventos de telemetria com nomes da taxonomia oficial.
- [ ] Tratamento de erro com mensagem e recuperação.
- [ ] README com instalação, uso, limites e política de privacidade.

## 5. Registro de decisões (DEV-LOG)

Use este bloco em [07-projetos](../07-projetos/_template/02-dev-log.md) para cada alteração estrutural:

```markdown
### [AAAA-MM-DD] — vX.Y.Z
- **O que mudou:**
- **Por quê:**
- **Impacto no usuário:**
- **Riscos / rollback:**
- **Testado em:** [navegador/SO/versão]
```

## 6. Ética e conformidade

- Não copie código proprietário; reimplemente fluxos por interoperabilidade.
- Não contorne proteções técnicas, paywalls ou termos de uso de terceiros.
- Não colete, armazene ou transmita dados do usuário sem necessidade e consentimento.
- Pedidos de remoção de titulares ou incidentes de privacidade devem ter canal e prazo de resposta.
