# 1) git init — iniciar um repositório

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Cria um repositório Git dentro da pasta atual, adicionando um diretório oculto `.git`.

## Quando usar?
- Você começou um projeto do zero e quer versionar.
- Você baixou arquivos por fora do Git (ex.: ZIP) e quer iniciar o histórico.

## Passo a passo
```bash
# dentro da pasta do seu projeto
git init
```
Opcional (recomendado, feito uma única vez por computador):
```bash
git config --global init.defaultBranch main
```

## Depois do init
- Confira o status:
```bash
git status
```
- Faça seu primeiro commit:
```bash
git add .
git commit -m "primeiro commit"
```
- Conecte ao GitHub (se já criou o repositório lá):
```bash
git branch -M main
git remote add origin https://github.com/usuario/repositorio.git
git push -u origin main
```

## Erros comuns
- Rodar `git init` dentro de um repositório já existente (vira um “nested repo”). Evite. Use `git status` para checar.
- Esquecer de criar o repositório no GitHub ou de adicionar o remoto `origin`.

## Exercício rápido
1) Crie uma pasta de teste.
2) Rode `git init`, crie um arquivo `README.md`.
3) Faça `git add README.md && git commit -m "primeiro commit"`.
