# 10) git remote — gerenciar repositórios remotos

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Lista, adiciona, remove e renomeia remotos (como GitHub).

## Como usar
- Ver remotos configurados:
```bash
git remote -v
```
- Adicionar o remoto `origin`:
```bash
git remote add origin https://github.com/usuario/repositorio.git
```
- Trocar a URL do remoto:
```bash
git remote set-url origin https://github.com/usuario/novo.git
```
- Renomear um remoto:
```bash
git remote rename origin upstream
```
- Remover um remoto:
```bash
git remote remove origin
```

## Conceito útil
- `origin`: normalmente seu fork/repo principal.
- `upstream`: repositório original de onde você fez fork (se houver).

## Dica
Use `git fetch` para baixar referências do remoto sem mesclar automaticamente (diferente de `git pull`).
