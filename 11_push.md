# 11) git push — enviar commits ao GitHub

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Envia suas mudanças (commits) da sua branch local para a branch remota no GitHub.

## Como usar
- Primeiro push de uma branch:
```bash
git push -u origin minha-branch
```
O `-u` registra o upstream. Depois, basta:
```bash
git push
```

## Erros comuns
- Rejeitado (non-fast-forward): alguém atualizou o remoto. Faça:
```bash
git pull --rebase
# resolva conflitos se houver, depois
git push
```

## Dicas
- Empurre apenas o que você revisou e testou.
- Evite `--force`. Se precisar, prefira `--force-with-lease` e saiba o impacto.
