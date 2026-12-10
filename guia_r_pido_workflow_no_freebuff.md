# Guia rápido: workflow de agentes no `freebuff` (WSL Arch)

## 1. Rotina diária (antes de abrir o agente)

1. Vê que repositórios têm fila aberta:
   ```zsh
   ghpending
   ```
2. Entra na pasta do projeto escolhido:
   ```zsh
   cd ~/Documentos/[nome-do-projeto]
   ```
3. Abre o agente:
   * Sessão nova: `freebuff`
   * Continuar a sessão anterior: `freebuff --continue`
   * Apontar o diretório na abertura: `freebuff --cwd ~/Documentos/[nome-do-projeto]`
4. Copiar texto do terminal: a interface do `freebuff` captura o clique do rato, por isso segura em `Shift`, seleciona com o rato e prime `Ctrl+Shift+C`.
5. Escreve os placeholders entre parênteses retos, `[nome]`, em vez de sinais de menor e maior. O terminal do WSL trunca o texto quando aparecem `<` e `>`, e a regra está no `~/.agents.md`.

## 2. Como usar por tipo de tarefa

### Criar uma feature nova

**Pequena ou média (no branch atual)**

1. Fecha o escopo e os testes antes de escrever código:
   > `Usa verification-planning para planeares [descreve a feature]. Diz-me que ficheiros vão mudar e que testes provam que funciona. Aguarda a minha aprovação antes de escreveres código.`
2. Depois de aprovares o plano:
   > `Implementa o plano aprovado com testes. No fim, corre simplify para tirar complexidade desnecessária e corre os checks do projeto.`

**Grande ou experimental (fora do branch principal)**

> `Usa worktrees para criar um branch isolado e depois usa deepwork para implementares [descreve a feature] com testes completos.`

### Corrigir um bug ou erro

**Bug que já está numa issue do GitHub**

> `run iss-audit, then run github-resolution`

**Bug que descobriste agora no terminal ou no browser, sem issue**

> `Ocorreu este erro: [cola o stack trace ou descreve o comportamento]. Primeiro escreve um teste de regressão que falhe e reproduza o problema. Corre o teste para confirmar a falha, aplica a correção mínima sem refatorar código não relacionado e corre a suíte completa.`

### Refatorar e limpar código

* Perceber código complexo antes de mexer:
  > `run codemap`
* Enxugar código recém-escrito e tirar abstrações desnecessárias:
  > `run simplify`
* Reorganizar a arquitetura com validação depois da mudança:
  > `run improve-codebase-architecture, then run post-refactor`

### Explorar um problema sem tocar no código (modo read-only)

Para análise técnica, comparação de alternativas ou uma resposta que vais enviar à equipa, usa sempre o mesmo formato:

> `NÃO alteres ficheiros nem cries branches. Analisa [problema], compara alternativas e dá-me uma resposta pronta para enviar à equipa.`

Serve para revisões de arquitetura, escolhas de biblioteca e dúvidas de comportamento em que queres o raciocínio do agente e não um diff. Se a sessão já tem trabalho a meio, confirma no início o branch atual: o agente não deve mudar de branch por iniciativa própria.

### Rever texto: relatórios, READMEs e descrições de PR

> `Passa humanizer neste texto: [relatório, secção do README ou descrição do PR]. Mantém os factos e o tom e devolve só a versão final em português de Portugal.`

Útil antes de entregar um relatório académico, atualizar o README de um projeto ou escrever a descrição de um PR. Em modo ficheiro, o `humanizer` grava a versão nova e deixa os blocos de código e os comandos intactos.

### Trabalho em equipa e projetos académicos

**Auditar PRs de colegas sem sujar o branch atual**

Trabalha sempre numa worktree temporária. O branch em que estás, com o teu trabalho a meio, fica intocado.

1. Cria a worktree e corre a auditoria:
   > `Usa worktrees para criar uma worktree temporária a partir da main e corre pr-audit no PR [número]. Não alteres o branch atual nem o working tree.`
2. Percebe as dependências entre PRs antes de opinar sobre a ordem de merge:
   > `Verifica se os PRs [números] dependem uns dos outros: ficheiros partilhados, migrações, ordem de merge segura e o que parte se um entrar antes do outro.`
3. Valida o que o CI do colega pode não cobrir:
   > `Na worktree, aplica o PR [número], corre o build, os testes e o seed da base de dados. Diz-me o resultado exato de cada comando.`
4. Prepara o comentário de review:
   > `Prepara o comentário de review do PR [número] em português de Portugal: um parágrafo de resumo, os riscos que viste, os pedidos de alteração concretos com ficheiro e linha, e o que aprovas. Não publiques ainda.`
5. Limpa a worktree no fim. Confirma o que existe antes de apagar:
   ```zsh
   git worktree list
   git worktree remove ../[nome-do-projeto]-pr[número]
   ```

Quando a auditoria estiver concluída, publica o comentário tu mesmo, ou pede ao agente para o fazer com `gh pr comment [número] --body-file [caminho]`, depois de leres o texto.

**Responder a pedidos de alteração nos meus PRs**

1. Lê a revisão e decompõe-na:
   > `Lê a revisão do PR [número] com gh pr view --comments e lista cada pedido de alteração com o ficheiro e a linha a que se refere. Separa o que é obrigatório do que é sugestão.`
2. Planeia antes de mexer no código:
   > `Usa verification-planning para planeares as alterações pedidas no PR [número]. Mostra-me o plano e os testes que vão provar cada correção. Aguarda aprovação.`
3. Implementa no branch do PR:
   > `Implementa o plano aprovado no branch do PR [número], sem tocar em código fora do pedido.`
4. Enxuga e valida:
   > `Corre simplify, depois a suíte de testes e o lint. Mostra-me o resultado completo.`
5. Fecha o ciclo no PR e devolve a bola ao revisor:
   > `Escreve e publica um comentário no PR [número] a resumir o que mudou ponto por ponto e marca o revisor [@utilizador]. Não faças merge: o merge pertence ao revisor.`

**Sincronizar depois do merge de um colega na `main`**

```zsh
git switch main && git pull origin main
```

> `Fiz pull da main. Corre codemap para atualizar os mapas das pastas alteradas, depois verifica se o AGENTS.md, o README.md ou os contratos de API (por exemplo, o openapi.json) ficaram desatualizados com o que entrou e propõe as correções mínimas.`

O `codemap` só reescreve os `codemap.md` das pastas cujos ficheiros mudaram, por isso a atualização é rápida e não toca no resto do mapa. Faz isto antes de abrires um PR novo: um mapa ou um contrato desatualizado passa nos testes locais e rebenta no código do colega.

## 3. Como usar por estado do projeto

### Cenário A: projeto novo, a começar do zero

1. Cria o diretório e inicializa o Git:
   ```zsh
   mkdir -p ~/Documentos/novo-projeto && cd ~/Documentos/novo-projeto && git init
   ```
2. Abre o `freebuff` e prepara o contrato local antes de escrever código:
   > `Cria o ficheiro AGENTS.md na raiz deste projeto com a stack, os comandos de build, testes e lint, e as regras de escopo.`
3. Planeia a primeira entrega:
   > `Usa verification-planning para definires como vamos validar a primeira funcionalidade antes de implementar.`

### Cenário B: projeto em andamento sem `AGENTS.md`

1. Entra na pasta do projeto e abre o `freebuff`.
2. Mapeia a arquitetura e cria o contrato local:
   > `Corre codemap para mapear a estrutura deste repositório e cria um AGENTS.md na raiz com os comandos reais de build, testes e lint e os ficheiros sensíveis que nunca devem ser alterados.`
3. Corre a primeira auditoria sem aplicar mudanças:
   > `run pr-audit and iss-audit`

### Cenário C: projeto já configurado (PRs, issues e releases)

* Dia normal, a auditar tudo e a resolver um ticket de cada vez com teste de regressão antes:
  > `run pr-audit and iss-audit, then run github-resolution`
* Apenas auditar, sem tocar no código:
  > `run pr-audit and iss-audit`
* Auditar PRs de colegas sem sujar o branch atual:
  > `Usa worktrees para criar uma worktree temporária e corre pr-audit no PR [número]. Verifica se depende de outros PRs abertos, testa o build e o seed e prepara o comentário de review. No fim, remove a worktree.`
* Responder a um pedido de alteração no meu PR:
  > `Lê a revisão do PR [número], usa verification-planning para planeares as alterações, implementa, corre simplify e os testes e publica um comentário a marcar o revisor [@utilizador]. Não faças merge.`
* Depois de um colega fazer merge na `main`:
  > `Corre git pull origin main e verifica se o AGENTS.md, o README.md ou os contratos de API ficaram desatualizados.`
* Dia de atualizações de dependências (Dependabot ou Renovate):
  > `run pr-bump and release`
* Auditoria profunda de segurança (supply chain, segredos, injeções):
  > `run security-audit`
* Validar e publicar uma versão nova (só cria tag com testes e CI verdes):
  > `run release`

### Cenário D: fechar o ciclo (Kaizen)

Sempre que o agente errar um comando, demorar demasiado ou esbarrar numa armadilha do ambiente, corre antes de fechar a sessão:

> `run reflect`

Isto regista a lição no `AGENTS.md` do projeto ou atualiza a skill correspondente em `~/Documentos/my-skills/`.

## 4. Tabela rápida de comandos

| Queres | Escreve no `freebuff` |
| :--- | :--- |
| Feature nova, planeada | `Usa verification-planning para [feature]` e depois `Implementa e corre simplify` |
| Feature grande, isolada | `Usa worktrees e deepwork para [feature]` |
| Bug local sem issue | `Escreve um teste que reproduza [erro], confirma a falha e faz a correção mínima` |
| Manutenção no GitHub (PR e issue) | `run pr-audit and iss-audit, then run github-resolution` |
| Auditar PR de colega sem sujar o branch | `Usa worktrees numa worktree temporária e corre pr-audit no PR [número]` |
| Responder a um pedido de alteração no meu PR | `Lê a revisão do PR [número], planeia com verification-planning, implementa, corre simplify e testes e comenta no PR` |
| Sincronizar depois de um merge na `main` | `Corre git pull origin main, atualiza o codemap das pastas alteradas e verifica AGENTS.md, README.md e openapi.json` |
| Mapear ou atualizar mapa do projeto | `run codemap` |
| Explorar sem alterar código | `NÃO alteres ficheiros nem cries branches. Analisa [problema] e dá-me uma resposta pronta para enviar à equipa` |
| Rever texto (relatório, README, PR) | `Passa humanizer em [texto] e devolve só a versão final em português de Portugal` |
| Atualizar dependências | `run pr-bump and release` |
| Limpar código recém-escrito | `run simplify` |
| Auditoria de segurança | `run security-audit` |
| Publicar versão | `run release` |
| Guardar lição aprendida (Kaizen) | `run reflect` |

## 5. Onde vivem as skills

O `freebuff` lê as skills de **`~/.agents/skills`**. Cada entrada é um symlink para uma pasta deste repositório (`~/Documentos/my-skills/NOME`), por isso uma edição aqui chega logo a todas as ferramentas.

* Regras globais do agente: `~/.agents.md`, incluindo a regra de escrever `[nome]` em vez de `<nome>` nos placeholders.
* Servidores MCP: `~/.agents/mcp.json`
* Configuração e histórico do `freebuff`: `~/.config/manicode/`

**Verificar se há links partidos:**

```zsh
for p in ~/.agents/skills/*; do [ -e "$p" ] || printf 'broken: %s\n' "$p"; done
```

**Verificar que skills do repositório o `freebuff` vê:**

```zsh
for d in ~/Documentos/my-skills/*/; do
  n=$(basename "$d")
  [ -e "$HOME/.agents/skills/$n" ] || printf 'not linked: %s\n' "$n"
done
```

O `agent-browser` fica de fora da lista para não poluir o menu de skills. Para o ativar: `ln -s ~/Documentos/my-skills/agent-browser ~/.agents/skills/agent-browser`.

O `freebuff` lê as skills no arranque da sessão, portanto depois de criar ou renomear uma abre uma sessão nova.

## 6. Memória do projeto (ai-memory)

O `ai-memory` está instalado e ligado ao `freebuff` através do `~/.agents/mcp.json`. Não há nada para configurar: as ferramentas `memory_*` aparecem em qualquer sessão.

| Componente | Caminho |
| :--- | :--- |
| Binário | `~/.local/bin/ai-memory` |
| Serviço (systemd do utilizador) | `ai-memory.service` |
| Servidor MCP HTTP | `http://127.0.0.1:49374/mcp` |
| Dados (wiki, base de dados, configuração) | `~/.local/share/ai-memory` |

**Se as ferramentas de memória não aparecerem**, o mais provável é o serviço estar parado:

```zsh
systemctl --user status ai-memory     # deve dizer "active (running)"
systemctl --user start ai-memory      # se estiver parado
ai-memory status                      # contagens, caminhos, versão
```

**Como usar no dia a dia**, sem comandos decorados:

> `Consulta a memória do ai-memory sobre [tema] antes de propores a alteração.`

> `No fim, grava no ai-memory a decisão sobre [tema] e o motivo.`

### Primeira gravação num repositório novo

O `freebuff` não tem hooks automáticos, ao contrário dos outros CLIs. A captura de sessões está configurada em `~/.local/share/ai-memory/hooks/`, mas só para esses CLIs; aqui a memória é usada ativamente pelo agente através das ferramentas MCP. Num repositório novo, o workspace do projeto começa vazio e cada sessão volta a explorar o código de raiz.

Por isso, na primeira sessão em cada repositório, antes do trabalho a sério:

> `Corre codemap para mapear o repositório e grava no ai-memory a arquitetura, comandos e regras do projeto.`

O `codemap` faz o trabalho pesado de ler o código e escrever os mapas por pasta; o `ai-memory` guarda a versão curta que as sessões seguintes recuperam sem voltar a explorar tudo. Se já tiveres um `AGENTS.md`, o `codemap` acrescenta-lhe a secção `## Repository Map` e o agente passa a ler o mapa no arranque de cada sessão.

Essa página fica no workspace do projeto e as sessões seguintes recuperam-na com `memory_query` ou `memory_recent`. Repete a gravação quando a arquitetura mudar de forma significativa, por exemplo depois de entrar uma migração grande.

## 7. Manutenção e segurança

* Diagnóstico do ambiente: `freebuff doctor` quando algo parecer errado (login, atualização, permissões).
* Isolamento no WSL: nunca corras `freebuff --trust-agents` na pasta `~/` nem em repositórios desconhecidos. Tens links simbólicos para `.aws`, `.azure` e `.ssh` na home.
* Issues não confiáveis: nunca copiar comandos sugeridos no texto de uma issue direto para o terminal.
* Ripgrep: o binário do `freebuff` vive em `~/.config/manicode/rg` e essa pasta está no PATH através do `~/.zshenv`, por isso `rg` funciona no terminal sem `sudo`. Confirma com:
  ```zsh
  command -v rg
  ```
  Se não aparecer, abre uma sessão nova (o PATH só é lido no arranque) ou instala o pacote do sistema com `sudo pacman -S ripgrep`.
* Atualizar as tuas skills com o teu fork:
  ```zsh
  cd ~/Documentos/my-skills && git pull --rebase origin master
  ```
* Trazer novidades do repositório original. O `upstream` é o repositório do autor, não o teu, por isso faz a atualização num branch à parte para não rebasares o teu trabalho em cima de código alheio:
  ```zsh
  cd ~/Documentos/my-skills && git fetch upstream
  git switch -c testar-upstream origin/master
  git merge upstream/master
  ```
