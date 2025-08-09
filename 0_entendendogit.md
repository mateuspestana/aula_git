# 0) Entendendo o Git: visão geral, razões de uso e boas práticas

Todos os comandos desta série devem ser digitados no Terminal (Console) do VSCode.

## O que é Git?
- Git é um sistema de controle de versão. Ele guarda “fotografias” do seu projeto ao longo do tempo.
- Com Git você pode:
  - Voltar para versões anteriores.
  - Trabalhar em equipe sem sobrescrever o trabalho dos colegas.
  - Criar “linhas de desenvolvimento” separadas (branches) para experimentar com segurança.

## Por que usar Git?
- Organização: histórico claro das mudanças.
- Segurança: fácil desfazer erros sem perder tudo.
- Colaboração: trabalho paralelo em equipe, integração por Pull Requests.
- Rastreabilidade: saber quem mudou o quê e por quê.

## Conceitos-chave (em linguagem simples)
- Repositório: a “base de dados” do Git para o seu projeto (pasta com o subdiretório oculto `.git`).
- Commit: um ponto no tempo do seu código, com mensagem explicando a mudança.
- Branch: uma linha de desenvolvimento; permite trabalhar em uma feature sem mexer na principal.
- Staging Area (index): a “lista” do que vai entrar no próximo commit. Você controla com `git add`.
- Remoto: um repositório na nuvem (ex.: GitHub) que você envia com `git push` e atualiza com `git pull`.

## Como o fluxo básico funciona
1) Editar arquivos (Working Directory).
2) Selecionar o que vai no próximo commit: `git add` (Staging Area).
3) Registrar a mudança: `git commit` (Repositório local).
4) Compartilhar com a equipe: `git push` (Repositório remoto, ex.: GitHub).

## Comandos que você usará o tempo todo
- `git status`: mostra o que mudou e o que está pronto para commit.
- `git add`: seleciona arquivos para o próximo commit.
- `git commit`: cria o registro da mudança com mensagem.
- `git pull` e `git push`: traz e envia mudanças ao GitHub.
- `git branch` e `git switch`: gerenciam e trocam de branch.

## Boas práticas essenciais
- Faça commits pequenos e frequentes, cada um com uma ideia clara.
- Escreva mensagens objetivas e explicativas (o que/por quê), não genéricas.
- Use branches por tarefa: `feature/…`, `fix/…`, `docs/…`.
- Sempre rode `git status` antes de `git add` e `git commit`.
- Use `.gitignore` para não versionar arquivos temporários e segredos.
- Antes de começar o dia, `git pull` na branch principal (`main`).

## Fluxo recomendado (solo)
```bash
git status
git add arquivo1 arquivo2
git commit -m "Mensagem clara"
git push
```

## Fluxo recomendado (equipe)
```bash
git switch main
git pull
git switch -c feature/minha-tarefa
# trabalhe, depois

git add .
git commit -m "Implementa X"
git push -u origin feature/minha-tarefa
# abra um Pull Request no GitHub
```

## Dicas finais
- Em dúvida? `git status`.
- Com medo de perder algo? Faça commits mais frequentes.
- Precisa desfazer com segurança? Prefira `git restore` (arquivos) e `git revert` (commits) ao invés de comandos destrutivos.
