# 16) .gitignore — evitando arquivos indesejados no repositório

Edite e crie este arquivo na raiz do projeto. Os comandos de Git devem ser digitados no Terminal do VSCode.

## O que é?
Um arquivo de texto que lista padrões de arquivos/pastas que o Git deve ignorar (não versionar).

## Por que usar?
- Evita subir arquivos temporários, segredos e dependências.
- Deixa o repositório limpo e leve.

## Exemplo de `.gitignore`
```
# Python
__pycache__/
*.pyc

# Ambiente
.env

# Node
node_modules/
```

## Como aplicar
1) Crie/edite o arquivo `.gitignore`.
2) Verifique com `git status`.
3) Adicione e faça commit:
```bash
git add .gitignore
git commit -m "Adiciona .gitignore"
```

## Dicas
- Use modelos prontos do GitHub para diferentes linguagens (GitHub: Add .gitignore template).
- Arquivos já versionados não são removidos automaticamente ao entrar no `.gitignore`. É preciso removê-los do histórico se necessário.
