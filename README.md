# Portal Nexxo — Gerador de Senhas

Site estático em HTML, CSS e JavaScript. Não precisa de PHP, banco de dados, servidor ou dependências externas.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (público, se essa for sua opção).
2. Envie **todo o conteúdo desta pasta** para a raiz do repositório — incluindo `index.html`, `manifest.webmanifest` e a pasta `assets`.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/(root)` e clique em **Save**.
6. Aguarde a publicação. O GitHub mostrará o endereço do site na própria página Pages.

## Testar localmente

Abra `index.html` diretamente no navegador. Não é necessário executar servidor local.

## Regra de geração

A implementação reproduz a regra hexadecimal usada no portal original:

- `pDia = dia × 8`
- `pMes = mês × 21`
- `pAno = (ano % 100) × 2`
- Dia ímpar: hexadecimal de `pDia + pMes + pAno`, nessa ordem.
- Dia par: hexadecimal de `pMes + pAno + pDia`, nessa ordem.

As parcelas são convertidas individualmente para hexadecimal e exibidas em maiúsculas.

## Atenção sobre segurança

Este é um gerador determinístico: a mesma data sempre produz a mesma senha. Se o repositório for público, qualquer pessoa poderá visualizar o algoritmo e reproduzir as senhas. Não utilize esta regra como único mecanismo de autenticação ou proteção de acesso.
