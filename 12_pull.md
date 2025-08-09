# 12) git pull — baixar e integrar mudanças do GitHub

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
`git pull` = `git fetch` + `git merge` (traz do remoto e mescla na sua branch atual).

## Como usar
```bash
git pull
```

## Variações úteis
- Aceitar apenas avanço rápido (sem commit de merge automático):
```bash
git pull --ff-only
```
- Alternativa mais controlada (duas etapas):
```bash
git fetch
git merge origin/main
```

## Conflitos
Se houver conflitos durante o `pull`, resolva nos arquivos, faça `git add` e finalize com `git commit` (se solicitado).

## Boa prática
Faça `git pull` na `main` no começo do dia e antes de abrir Pull Requests.
