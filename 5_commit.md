# 5) git commit — registrar a mudança com mensagem

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Cria um “snapshot” das mudanças que estão na Staging Area, com uma mensagem de explicação.

## Quando usar?
Depois de `git add`, quando uma unidade de trabalho está pronta (pequena e coesa).

## Como usar
```bash
git commit -m "Mensagem clara explicando o porquê da mudança"
```

## Mensagens boas (exemplos)
- "Adiciona leitura de CSV para notas dos alunos"
- "Corrige cálculo de média quando há notas faltantes"
- "Atualiza README com instruções de execução"

## Dicas úteis
- Esqueceu de incluir um arquivo? (ainda sem push):
```bash
git add arquivo-faltante
git commit --amend --no-edit
```
- Quer reescrever apenas a mensagem do último commit (sem push ainda):
```bash
git commit --amend -m "Nova mensagem"
```

## Atenção
Evite `--amend` se você já fez push. Prefira `git revert` para desfazer algo que já foi enviado.
