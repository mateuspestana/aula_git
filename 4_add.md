# 4) git add — selecionar o que vai para o próximo commit

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Coloca arquivos na “Staging Area”, que define o que entrará no próximo commit.

## Quando usar?
Depois de editar/criar arquivos e antes de `git commit`.

## Como usar
```bash
git add arquivo.txt          # adiciona um arquivo específico
git add pasta/               # adiciona uma pasta
git add .                    # adiciona todas as mudanças (use com cuidado)
```

## Desfazer um add (tirar do stage)
```bash
git restore --staged arquivo.txt
# alternativa (Git antigo): git reset HEAD arquivo.txt
```

## Boas práticas
- Prefira adicionar arquivos específicos relacionados a uma mesma mudança.
- Revise com `git status` antes e depois do `add`.

## Erros comuns
- Usar `git add .` sem olhar o que será incluído. Pode vazar arquivos indevidos.
