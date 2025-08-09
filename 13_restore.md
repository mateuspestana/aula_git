# 13) git restore — desfazer mudanças com segurança

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Ajuda a desfazer mudanças no Working Directory e na Staging Area.

## Como usar
- Tirar arquivo do stage (após `git add`):
```bash
git restore --staged caminho/arquivo.txt
```
- Descartar mudanças locais no arquivo (voltar ao último commit):
```bash
git restore caminho/arquivo.txt
```

## Alternativas (Git mais antigo)
- Para “unstage”:
```bash
git reset HEAD caminho/arquivo.txt
```

## Atenção
`git restore` pode descartar mudanças não salvas. Tenha certeza antes de executar.
