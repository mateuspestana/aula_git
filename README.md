# Git para Iniciantes (usando o Console do VSCode)

Guia simples para começar com Git. Todos os comandos abaixo devem ser digitados no Terminal (Console) do VSCode.

Como abrir o Terminal no VSCode:
- Menu: Terminal → New Terminal (Novo Terminal)
- Atalho: Ctrl+` (Windows/Linux) ou Ctrl+`/Cmd+` (macOS)

---

## O que é Git?
- Git salva o histórico do seu projeto (cada versão do seu código).
- Você pode trabalhar em equipe, experimentar em branches e voltar no tempo se algo der errado.

---

## Antes de começar (uma vez por computador)
No Terminal do VSCode, configure seu nome e email:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@exemplo.com"
# opcional: define a branch principal como main por padrão
git config --global init.defaultBranch main
```

---

## Cenários de início de projeto

### Cenário 1: O repositório JÁ existe no GitHub (quero clonar)
1) No site do GitHub, abra o repositório e copie a URL HTTPS (botão verde "Code" → HTTPS).
2) No VSCode, escolha/abra a pasta onde você quer salvar o projeto.
3) No Terminal do VSCode, digite:

```bash
git clone https://github.com/usuario/repositorio.git
cd repositorio
```

4) Pronto. Você já tem o projeto localmente. Use:

```bash
git status      # ver mudanças
```

Quando editar arquivos, o fluxo básico será `git add` → `git commit` → `git push`.

---

### Cenário 2: O repositório AINDA NÃO existe no GitHub (quero criar)
1) No site do GitHub, clique em "New" (novo repositório) e crie seu repositório. Você verá instruções prontas na página do repositório ("…or create a new repository on the command line" ou "…or push an existing repository from the command line").
2) No VSCode, abra a pasta do seu projeto. No Terminal do VSCode, copie e cole os comandos sugeridos pelo GitHub. Eles são parecidos com estes:

- Novo projeto (sem repositório local ainda):

```bash
echo "# nome-do-projeto" > README.md
git init
git add .
git commit -m "primeiro commit"
git branch -M main
git remote add origin https://github.com/usuario/repositorio.git
git push -u origin main
```

- Já tenho um projeto local e só quero enviar ao GitHub:

```bash
git init
git add .
git commit -m "primeiro commit"
git branch -M main
git remote add origin https://github.com/usuario/repositorio.git
git push -u origin main
```

Dica: Sempre substitua a URL pelo endereço do seu repositório no GitHub.

---

## Comandos essenciais (sempre no Terminal do VSCode)

- Ver o que mudou:
```bash
git status
```

- Adicionar arquivos ao próximo commit:
```bash
git add caminho/arquivo.txt   # adiciona um arquivo específico
git add .                      # adiciona tudo que mudou (use com cuidado)
```

- Registrar a mudança (commit) com mensagem:
```bash
git commit -m "Mensagem clara explicando o porquê da mudança"
```

Exemplos de boas mensagens:
- "Adiciona leitura de CSV para notas dos alunos"
- "Corrige cálculo de média quando há notas faltantes"
- "Atualiza README com instruções de execução"

- Ver histórico de commits:
```bash
git log
# forma resumida e visual
git log --oneline --graph --decorate --all
```

---

## Branches (linhas de desenvolvimento)
- Listar branches:
```bash
git branch
```

- Criar e trocar para uma nova branch:
```bash
git switch -c minha-feature
# (alternativa antiga) git checkout -b minha-feature
```

- Trocar para outra branch existente:
```bash
git switch main
```

- Juntar mudanças de uma branch na outra (merge):
```bash
# estando em main
git merge minha-feature
```

Bons casos de uso:
- Crie uma branch para cada tarefa: `feature/login`, `fix/erro-media`, `docs/atualiza-readme`.
- Faça merge quando terminar e tudo estiver testado.

---

## Conectar com o GitHub (remoto)
- Ver remotos configurados:
```bash
git remote -v
```

- Adicionar o remoto `origin` (se você começou com `git init`):
```bash
git remote add origin https://github.com/usuario/repositorio.git
```

- Enviar sua branch para o GitHub:
```bash
git push -u origin main
# depois, nas próximas vezes, basta: git push
```

- Baixar atualizações do GitHub:
```bash
git pull
```

Boas práticas em equipe:
- Antes de começar o dia, rode `git pull` na `main`.
- Atualize sua branch de trabalho com a `main` antes de fazer merge.

---

## Ignorando arquivos com `.gitignore`
Crie um arquivo `.gitignore` para não versionar arquivos temporários ou sensíveis:
```
# Python
__pycache__/
*.pyc

# Ambiente
.env

# Node
node_modules/
```

---

## Desfazer com segurança (básico)
- Tirar arquivo do stage (após `git add`):
```bash
git restore --staged caminho/arquivo.txt
```

- Descartar mudanças no arquivo (voltar ao último commit):
```bash
git restore caminho/arquivo.txt
```

- Corrigir a mensagem do último commit (não use se já fez push):
```bash
git commit --amend -m "Nova mensagem"
```

- Reverter um commit já enviado (cria outro commit que desfaz):
```bash
git revert <hash-do-commit>
```

Se tiver dúvida, peça ajuda antes de usar comandos que apagam coisas.

---

## Fluxo rápido (solo)
```bash
git status
git add arquivo1.py arquivo2.py
git commit -m "Implementa cálculo de média e testes"
git push
```

## Fluxo com branches (equipe)
```bash
git switch main
git pull
git switch -c feature/csv

# trabalhe, depois

git add leitor_csv.py
git commit -m "Adiciona leitor de CSV e validações"
git push -u origin feature/csv
# abra um Pull Request no GitHub
```

---

## TL;DR (resumo)
- Abra o Terminal do VSCode e digite os comandos.
- Se o repositório já existe no GitHub: `git clone <url>`.
- Se ainda não existe: crie no GitHub e copie os comandos mostrados na página do repositório para o seu Terminal do VSCode.
- No dia a dia: `git status` → `git add` → `git commit` → `git push`.

---

Material complementar (aulas por comando):
- `0_entendendogit.md`
- `1_init.md`, `2_clone.md`, `3_status.md`, `4_add.md`, `5_commit.md`, `6_log.md`
- `7_branch.md`, `8_switch_checkout.md`, `9_merge.md`
- `10_remote.md`, `11_push.md`, `12_pull.md`
- `13_restore.md`, `14_revert.md`, `15_config.md`, `16_gitignore.md`
