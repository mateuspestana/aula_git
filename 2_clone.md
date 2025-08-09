# 2) git clone — baixar um repositório do GitHub

Digite os comandos no Terminal (Console) do VSCode.

## O que faz?
Baixa um repositório existente do GitHub (ou outro remoto) para sua máquina e configura o remoto `origin`.

## Quando usar?
- Quando o repositório já existe no GitHub e você quer começar a trabalhar nele.

## Passo a passo
1) No GitHub, copie a URL (HTTPS) do repositório.
2) No Terminal do VSCode, na pasta onde deseja salvar:
```bash
git clone https://github.com/usuario/repositorio.git
cd repositorio
```

## Dicas úteis
- Clonar uma branch específica:
```bash
git clone -b minha-branch https://github.com/usuario/repositorio.git
```
- Clone raso (histórico mais curto, baixa mais rápido):
```bash
git clone --depth 1 https://github.com/usuario/repositorio.git
```

## Erros comuns
- URL errada ou sem permissão de acesso (private repo). Verifique login/permissões.
- Clonar dentro da pasta errada. Confirme com `pwd` (Linux/macOS) ou `cd` no Windows.
