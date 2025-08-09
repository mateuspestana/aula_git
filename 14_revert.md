# 14) git revert — desfazer um commit já enviado (com histórico limpo)

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Cria um novo commit que desfaz as mudanças de um commit anterior. É a forma segura de desfazer algo que já foi para o GitHub.

## Como usar
1) Pegue o hash do commit (via `git log`).
2) Rode:
```bash
git revert <hash-do-commit>
```
O Git abrirá o editor para mensagem; salve e feche para concluir.

## Reverter merge commits
Quando o commit é um merge, é preciso indicar o “pai” principal:
```bash
git revert -m 1 <hash-do-merge>
```

## Revert x Reset (diferença)
- `revert`: mantém histórico linear, seguro para repositórios compartilhados.
- `reset`: pode reescrever histórico. Evite usar em branches já publicadas.
