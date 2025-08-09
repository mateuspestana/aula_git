# 8) git switch / git checkout — trocar de branch (e mais)

Digite os comandos no Terminal (Console) do VSCode.

## Qual usar?
- `git switch` é a forma moderna para trocar/criar branches.
- `git checkout` é mais antigo e também serve para restaurar arquivos específicos.

## Como usar `git switch`
- Criar e trocar para nova branch:
```bash
git switch -c minha-feature
```
- Trocar para branch existente:
```bash
git switch main
```

## `git checkout` (alternativa)
- Criar e trocar:
```bash
git checkout -b minha-feature
```
- Trocar:
```bash
git checkout main
```
- Restaurar um arquivo do último commit:
```bash
git checkout -- caminho/arquivo.txt
```

## Dicas e cuidados
- Se houver mudanças não salvas, o Git pode impedir a troca de branch para não perder trabalho. Faça commit ou `git stash`.
