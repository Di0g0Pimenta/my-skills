# Guia Rápido: Workflow de Agentes no `freebuff` (WSL Arch)

## 1. Rotina Diária (Antes de abrir o agente)

1. No terminal, verifique quais repositórios têm fila aberta:
   ```zsh
   ghpending
   ```
2. Entre na pasta do projeto escolhido:
   ```zsh
   cd ~/Documentos/<nome-do-projeto>
   ```
3. Inicie o agente:
   * **Nova sessão:** `freebuff`
   * **Continuar sessão anterior:** `freebuff --continue`
   * **Abrir apontando o diretório:** `freebuff --cwd ~/Documentos/<nome-do-projeto>`
4. **Dica de cópia no terminal:** Como a interface do `freebuff` captura o clique do mouse, segure **`Shift`**, selecione o texto com o mouse e pressione **`Ctrl+Shift+C`**.

---

## 2. Como Usar por Tipo de Tarefa

### Criar uma Feature Nova
* **Feature pequena ou média (no branch atual):**
  1. **Trave o escopo e os testes primeiro (sem escrever código):**
     > `Use verification-planning para planejar [descreva a feature]. Liste quais arquivos serão alterados e quais testes vão provar que funciona. Aguarde minha aprovação antes de codar.`
  2. **Depois de aprovar o plano, execute e enxugue o código:**
     > `Implemente o plano aprovado com testes. Ao final, rode simplify para remover complexidade desnecessária e rode os checks do projeto.`
* **Feature grande ou experimental (sem sujar o branch principal):**
  > `Use worktrees para criar um branch isolado, depois use deepwork para implementar [descreva a feature] com testes completos.`

### Corrigir um Bug ou Erro
* **Se o bug já está numa Issue do GitHub:**
  > `run iss-audit, then run github-resolution`
* **Se você descobriu o erro agora no terminal ou navegador (sem Issue):**
  > `Ocorreu este erro: [cole o stack trace ou descreva o comportamento]. Primeiro escreva um teste de regressão que falhe reproduzindo o problema. Rode o teste para confirmar a falha, aplique a correção mínima (sem refatorar código não relacionado) e rode a suíte completa.`

### Refatorar e Limpar Código
* **Entender código complexo antes de mexer:**
  > `run codemap`
* **Enxugar código recém-escrito e remover abstrações desnecessárias:**
  > `run simplify`
* **Reorganizar arquitetura com validação pós-mudança:**
  > `run improve-codebase-architecture, then run post-refactor`

---

## 3. Como Usar por Estado do Projeto

### Cenário A: Projeto Novo (começando do zero)
1. Crie o diretório e inicialize o Git:
   ```zsh
   mkdir -p ~/Documentos/novo-projeto && cd ~/Documentos/novo-projeto && git init
   ```
2. Abra o `freebuff` e peça para preparar o contrato local antes de escrever código:
   > `Crie o arquivo AGENTS.md na raiz deste projeto definindo a stack, os comandos de build, testes e lint, além das regras de escopo. Inicialize a memória do projeto no ai-memory.`
3. Planeje a primeira entrega antes de codar:
   > `Run verification-planning para definir como vamos validar a primeira funcionalidade antes de implementar.`

### Cenário B: Projeto em Andamento (já existe, mas ainda não tem `AGENTS.md`)
1. Entre na pasta do projeto e abra o `freebuff`.
2. Peça ao agente para mapear a arquitetura e criar o contrato local:
   > `Run codemap para mapear a estrutura deste repositório e crie um AGENTS.md na raiz com os comandos reais de build, testes, lint e os ficheiros sensíveis que nunca devem ser alterados.`
3. Rode a primeira auditoria sem aplicar mudanças:
   > `Run pr-audit and iss-audit`

### Cenário C: Projeto Já Configurado (manutenção de PRs, Issues e Releases)
* **Dia normal (auditar tudo e resolver um ticket por vez com teste de regressão antes):**
  > `run pr-audit and iss-audit, then run github-resolution`
* **Apenas auditar sem tocar no código:**
  > `run pr-audit and iss-audit`
* **Dia de atualizações de dependências (Dependabot / Renovate):**
  > `run pr-bump and release`
* **Auditoria profunda de segurança (supply chain, segredos, injeções):**
  > `run security-audit`
* **Validar e publicar nova versão (só cria tag com testes/CI verdes):**
  > `run release`

### Cenário D: Fechar o Ciclo (Kaizen / Melhoria Contínua)
Sempre que o agente errar um comando, demorar demais ou esbarrar numa armadilha do ambiente, rode antes de encerrar a sessão:
> `run reflect`

Isso registra a lição no `AGENTS.md` do projeto ou atualiza a skill correspondente em `~/Documentos/my-skills/`.

---

## 4. Tabela Rápida de Comandos

| O que você quer fazer | O que digitar no `freebuff` |
| :--- | :--- |
| **Feature nova (planejada)** | `Use verification-planning para [feature]` → depois `Implemente e rode simplify` |
| **Feature grande (isolada)** | `Use worktrees e deepwork para [feature]` |
| **Bug local (sem Issue)** | `Escreva um teste que reproduza [erro], confirme a falha e faça a correção mínima` |
| **Manutenção GitHub (PR + Issue)** | `run pr-audit and iss-audit, then run github-resolution` |
| **Atualizar dependências** | `run pr-bump and release` |
| **Limpar código recém-feito** | `run simplify` |
| **Auditoria de segurança** | `run security-audit` |
| **Publicar versão** | `run release` |
| **Salvar lição aprendida (Kaizen)** | `run reflect` |

---

## 5. Manutenção e Segurança

* **Isolamento no WSL:** Nunca rode `freebuff --trust-agents` na pasta `~/` ou em repositórios desconhecidos (você possui links simbólicos para `.aws`, `.azure` e `.ssh` na home).
* **Issues não confiáveis:** Nunca copie comandos sugeridos no texto de uma Issue direto para o terminal.
* **Atualizar suas skills com o repositório original:**
  ```zsh
  cd ~/Documentos/my-skills && git fetch upstream && git rebase upstream/master
  ```
