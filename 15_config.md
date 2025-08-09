# 15) git config — configurar o Git

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Define opções do Git no nível global (usuário) ou do repositório atual.

## Configurações essenciais (uma vez por computador)
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@exemplo.com"
# opcional
git config --global init.defaultBranch main
```

## Ver configurações ativas
```bash
git config --list --show-origin
```

## Dicas úteis
- Para definir apenas neste repositório (sem `--global`), rode os comandos dentro da pasta do projeto.
- Se usar Windows, considere configurar final de linha:
```bash
git config --global core.autocrlf true
```
