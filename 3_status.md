# 3) git status — ver o que mudou

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Mostra:
- Arquivos novos (untracked),
- Arquivos modificados (modified),
- Arquivos prontos para commit (staged).

## Quando usar?
Sempre. Antes de `add`, `commit`, `push`… é o seu “radar”.

## Como usar
```bash
git status
```
Forma curta:
```bash
git status -s   # ou --short
```

## Leia o resultado
- Untracked: o Git ainda não está versionando esse arquivo.
- Changes not staged: mudou, mas você ainda não deu `add`.
- Changes to be committed: pronto para ir ao próximo commit.

## Boa prática
- Rode `git status` frequentemente. Evita adicionar/commitar coisas sem querer.
