# 9) git merge — juntar branches

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Combina o histórico de uma branch em outra. Pode criar um commit de merge ou fazer “fast-forward” (adiantar o ponteiro sem commit extra).

## Como usar (exemplo)
1) Volte para a branch que receberá as mudanças (ex.: `main`):
```bash
git switch main
```
2) Faça o merge da branch de trabalho (ex.: `minha-feature`):
```bash
git merge minha-feature
```

## Conflitos
- Se arquivos foram editados nas duas branches, o Git pede para você resolver conflitos.
- Abra os arquivos marcados, escolha o conteúdo correto, salve, faça `git add` e finalize o merge com `git commit` (se necessário).
- Para desistir do merge em andamento:
```bash
git merge --abort
```

## Boas práticas
- Atualize `main` antes do merge: `git pull`.
- Mantenha suas branches curtas e com commits pequenos para reduzir conflitos.
