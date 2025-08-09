# 7) git branch — gerenciar branches

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Lista, cria, renomeia e remove branches. Para trocar de branch, use `git switch` (arquivo 8).

## Como usar
- Listar branches:
```bash
git branch
```
- Criar uma branch (não troca para ela):
```bash
git branch minha-feature
```
- Renomear a branch atual:
```bash
git branch -m novo-nome
```
- Apagar branch já mesclada:
```bash
git branch -d minha-feature
```
- Forçar apagar (cuidado):
```bash
git branch -D minha-feature
```

## Convenções de nome
- Use prefixos: `feature/…`, `fix/…`, `docs/…`.
- Use nomes descritivos: `feature/importa-csv`, `fix/bug-media`.

## Dica
Para criar e já trocar para a nova branch, prefira `git switch -c minha-feature`.
