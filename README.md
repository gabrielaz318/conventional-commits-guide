# Guia de tipos de commit (Conventional Commits)

A ideia do **Conventional Commits** é padronizar as mensagens de commit para que:
- o histórico fique legível;
- ferramentas possam **gerar changelog** automaticamente;
- seja possível **versionar (SemVer)** com mais segurança (ex.: detectar “breaking changes”);
- facilite code review e rastreabilidade.

---

## Formato recomendado

```
<tipo>(<escopo>): <descrição curta no imperativo>

[corpo opcional]

[rodapé opcional]
```

### Partes do commit

- **tipo**: categoria da mudança (ex.: `feat`, `fix`).
- **escopo (opcional)**: área afetada (ex.: `api`, `auth`, `ui`, `db`).
- **descrição curta**: o que foi feito, em uma linha.  
  - Use **imperativo**: “adiciona”, “corrige”, “remove”.
  - Evite ponto final.
- **corpo (opcional)**: motivação, contexto, detalhes técnicos, impactos.
- **rodapé (opcional)**: referências a issues, PRs e avisos de quebra.

---

## Tipos mais usados

Abaixo está uma lista completa e prática. Nem todo time usa todos, mas estes cobrem praticamente qualquer caso.

### 1) `feat` — Nova funcionalidade
Use quando você **adiciona um comportamento novo** para o usuário/consumidor do sistema.

**Exemplos**
```
feat(auth): adiciona login com Google
feat(api): cria endpoint de listagem de pedidos
feat(ui): adiciona filtro por status na tabela
```

Quando usar:
- nova tela, novo endpoint, nova regra que entrega valor novo;
- incremento funcional que pode aparecer no changelog como “Added”.

---

### 2) `fix` — Correção de bug
Use quando você **corrige um comportamento incorreto**.

**Exemplos**
```
fix(payment): corrige cálculo de juros em parcelamento
fix(ui): ajusta alinhamento do botão em telas pequenas
fix(api): evita erro 500 ao receber payload vazio
```

Quando usar:
- “quebrava”, “dava erro”, “não funcionava como esperado”.

---

### 3) `docs` — Documentação
Mudanças **apenas** em documentação: README, comentários de alto nível, wiki, guides.

**Exemplos**
```
docs(readme): adiciona instruções de setup local
docs(api): documenta parâmetros do endpoint /orders
```

Quando usar:
- não mudou comportamento de código (somente texto, exemplos, diagramas).

---

### 4) `style` — Estilo/formatação (sem alterar lógica)
Mudanças de **formatação** e estilo: espaços, lint, ordenação, ponto e vírgula, etc.  
Não muda comportamento.

**Exemplos**
```
style(lint): aplica formatação do prettier
style(css): reorganiza regras e remove espaços em branco
```

Quando usar:
- “só arrumei a aparência do código”.

---

### 5) `refactor` — Refatoração (sem mudança de comportamento)
Mudança interna de código para melhorar estrutura, legibilidade, manutenção — **sem** alterar a funcionalidade.

**Exemplos**
```
refactor(auth): extrai validação para um serviço
refactor(db): simplifica query e melhora legibilidade
```

Quando usar:
- reorganização, extração de funções, melhora de design;
- ideal para commits que seriam “grandes demais” se misturados com feature/fix.

---

### 6) `perf` — Melhoria de performance
Alterações que **melhoram performance** (tempo, memória, queries) sem mudar a lógica do negócio.

**Exemplos**
```
perf(api): adiciona cache para listar produtos
perf(db): cria índice para acelerar busca por email
```

Quando usar:
- otimizações com objetivo claro: reduzir latência, custo, consumo.

---

### 7) `test` — Testes
Adicionar/alterar testes (unitários, integração, e2e) sem alterar código de produção (ou alterando minimamente para testabilidade).

**Exemplos**
```
test(auth): adiciona testes para reset de senha
test(e2e): cobre fluxo de checkout
```

Quando usar:
- “só mexi em testes”.

---

### 8) `build` — Build, dependências e empacotamento
Mudanças que afetam o **sistema de build** e dependências (npm, gradle, maven, pip, bundlers).

**Exemplos**
```
build(deps): atualiza react para 18.3
build: adiciona script de build para produção
```

Quando usar:
- atualizar dependência, configurar bundler, ajustar pipeline de build local.

---

### 9) `ci` — Integração contínua
Mudanças em arquivos de CI/CD (GitHub Actions, GitLab CI, CircleCI, etc.).

**Exemplos**
```
ci(github): adiciona job de lint e testes
ci: ajusta cache do npm no workflow
```

Quando usar:
- “só mexi no pipeline”.

---

### 10) `chore` — Tarefas diversas / manutenção
“Trabalhos gerais” que não se encaixam bem em outros tipos e não mudam comportamento do produto.

**Exemplos**
```
chore: atualiza arquivos de configuração do editor
chore: remove arquivo temporário do repositório
chore(deps): organiza dependências no package.json
```

Quando usar:
- housekeeping, mudanças pequenas de manutenção.

Obs.: Algumas equipes preferem usar `build(deps)` para dependências e deixar `chore` para o resto.

---

### 11) `revert` — Reversão de commit
Usado quando você reverte um commit anterior.

**Exemplo**
```
revert: reverte "feat(auth): adiciona login com Google"
```

Quando usar:
- rollback pontual por bug, regressão, falha em produção.

---

## “Breaking changes” (mudanças que quebram compatibilidade)

Existem duas formas comuns de indicar quebra:

### A) `!` após o tipo/escopo
```
feat(api)!: remove campo legacy do response
fix(auth)!: altera regra de expiração de token
```

### B) Rodapé com `BREAKING CHANGE:`
```
feat(api): simplifica contrato do endpoint /orders

BREAKING CHANGE: o campo `customerName` foi removido; use `customer.fullName`.
```

Quando usar:
- qualquer mudança que exija ajuste em quem consome (frontend, integrações, outros serviços, usuários de uma lib, etc.).

---

## Escopo (scope): quando vale a pena usar

O escopo ajuda a identificar rapidamente onde ocorreu a mudança.

Bons exemplos de escopo:
- `auth`, `api`, `ui`, `db`, `payments`, `orders`, `infra`, `mobile`, `web`.
- Nome de pacote ou módulo: `core`, `shared`, `billing`.

Exemplos:
```
feat(orders): adiciona cancelamento
fix(db): corrige migração 2025_12_20
refactor(core): remove dependência circular
```

---

## Boas práticas (vale ouro)

1. **Um commit = uma intenção**
   - Evite misturar `feat` com `refactor` e `style` no mesmo commit.
2. **Descrição curta e objetiva**
   - “adiciona validação”, “corrige exceção”, “remove fallback”.
3. **Escreva o corpo quando houver contexto**
   - Por que foi feito, quais trade-offs, como testar.
4. **Referencie issues/PRs quando fizer sentido**
   - Ajuda na rastreabilidade.
5. **Evite commits gigantes**
   - Prefira commits pequenos e incrementais: fica mais fácil de revisar e reverter.

---

## Exemplos completos (com corpo e rodapé)

### Exemplo 1 — Feature com detalhes
```
feat(checkout): adiciona cupom de desconto

Implementa aplicação de cupons no carrinho e no fechamento do pedido.
Regras:
- cupom percentual limitado a 50%
- cupom fixo não pode reduzir total abaixo de 0

Refs: #128
```

### Exemplo 2 — Fix com referência
```
fix(api): evita duplicidade de pedidos ao reenviar pagamento

O gateway pode reenviar notificações. Agora o endpoint é idempotente
usando paymentId + orderId como chave.

Fixes: #342
```

### Exemplo 3 — Breaking change bem sinalizado
```
feat(api)!: altera autenticação para bearer token

BREAKING CHANGE: o header `X-API-KEY` foi descontinuado; use `Authorization: Bearer <token>`.
```

---

## Mapa rápido (cola pronta)

- `feat`: funcionalidade nova
- `fix`: correção de bug
- `docs`: documentação
- `style`: formatação/estilo, sem lógica
- `refactor`: reorganização interna, sem mudar comportamento
- `perf`: performance
- `test`: testes
- `build`: build/dependências
- `ci`: pipeline/CI
- `chore`: manutenção geral
- `revert`: reverter commit

---

## Sugestão de padronização (opcional)

Se você quiser um padrão bem consistente no time:

- Sempre usar escopo quando possível.
- Sempre usar `!` para breaking changes.
- Sempre incluir corpo quando:
  - a mudança não é óbvia;
  - há impacto em outras áreas;
  - há instruções de teste manual.

---

## Checklist antes de commitar

- [ ] O tipo (`feat`, `fix`, etc.) representa bem a mudança?
- [ ] O escopo está correto e ajuda o leitor?
- [ ] A descrição está curta, no imperativo e sem ponto final?
- [ ] Se houver impacto, eu expliquei no corpo?
- [ ] Se quebrar compatibilidade, marquei como breaking change?

---

# Exemplos práticos de commits no console

Esta seção complementa o guia principal e mostra, de forma prática, como criar commits completos (título, corpo e rodapé) diretamente pelo terminal.

---

## Exemplo 1 — Commit usando o editor padrão do Git (recomendado)

No terminal:

```bash
git commit
```

O Git abrirá um editor. Escreva o commit assim:

```
feat(auth): adiciona validação de senha forte no cadastro

Agora o sistema exige senhas com no mínimo 8 caracteres,
incluindo letra maiúscula, minúscula, número e caractere especial.
Essa validação acontece tanto no frontend quanto no backend
para evitar inconsistências.

Refs: #42
```

Salve e feche o editor para concluir o commit.

---

## Exemplo 2 — Commit usando múltiplos `-m` no console

Útil quando você não quer abrir um editor gráfico.

```bash
git commit \
  -m "feat(auth): adiciona validação de senha forte no cadastro" \
  -m "Agora o sistema exige senhas com no mínimo 8 caracteres,
incluindo letra maiúscula, minúscula, número e caractere especial.
Essa validação acontece tanto no frontend quanto no backend
para evitar inconsistências." \
  -m "Refs: #42"
```

O Git interpreta:
- primeiro `-m` → título do commit
- segundo `-m` → corpo
- terceiro `-m` → rodapé

---

## Exemplo 3 — Commit de correção de bug

```bash
git commit -m "fix(api): corrige erro ao criar pedido sem itens" \
           -m "O endpoint retornava erro 500 quando a lista de itens vinha vazia.
Agora a API retorna erro 400 com uma mensagem clara para o cliente." \
           -m "Fixes: #128"
```

---

## Exemplo 4 — Commit sem rodapé (válido)

```bash
git commit -m "refactor(core): simplifica lógica de validação de usuário" \
           -m "Remove duplicação de código e melhora a legibilidade
sem alterar o comportamento do sistema."
```

---

## Exemplo 5 — Commit com breaking change

```bash
git commit -m "feat(api)!: altera autenticação para bearer token" \
           -m "BREAKING CHANGE: o header X-API-KEY foi removido.
Agora é obrigatório usar Authorization: Bearer <token>."
```

---

## Dica importante sobre o editor do Git

Se ao rodar `git commit` abrir o **Vim** e você não souber usar:

Salvar e sair:
```
Esc
:wq
Enter
```

Sair sem salvar:
```
Esc
:q!
Enter
```

---

## Sugestão (opcional): configurar editor padrão

Para usar o VS Code como editor de commits:

```bash
git config --global core.editor "code --wait"
```

Assim, sempre que rodar `git commit`, o editor abrirá automaticamente.

