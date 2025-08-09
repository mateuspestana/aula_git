# 6) git log — ver o histórico do repositório

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Mostra os commits: autor, data, hash e mensagem.

## Como usar
```bash
git log
```
Forma mais resumida e visual:
```bash
git log --oneline --graph --decorate --all
```

## Outras opções úteis
- Ver o diff (mudanças) junto:
```bash
git log -p
```
- Estatísticas por arquivo:
```bash
git log --stat
```

## Dica
Use o hash do commit (os primeiros 7 caracteres bastam) para operações como `git revert <hash>`.
