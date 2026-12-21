# Julião

Página única para catalogar os livros de casa. Sem build e sem framework.

**Este repositório contém apenas o aplicativo.** Os livros ficam num Gist secreto;
o ID e o token são guardados só no `localStorage` de cada navegador.

## Configurar

1. O site está em <https://jaykub237.github.io/biblioteca/>, publicado por Settings → Pages com a branch `main` e a pasta `/ (root)`.
2. Abrir o site e tocar em **Sincronizar**.
3. Informar um *fine-grained PAT* com a permissão de conta *Gists: read and write*.
   No navegador que já usa o caderno de fichamentos, um botão copia o token de lá.
4. Deixar o ID do Gist em branco na primeira vez: a página cria o Gist.
   Nos outros aparelhos, colar o mesmo ID.

A chave do Google Books é opcional. Sem ela, o Google costuma recusar parte das buscas.
Restrinja a chave ao endereço do site no console do Google.

## De onde vêm os dados

- **ISBN e código de barras:** BrasilAPI (CBL e outras), Google Books e Open Library.
- **Título e autor:** Google Books e Open Library.

A primeira fonte manda e as outras preenchem os campos vazios. A ficha mostra a origem.

## Sincronização

Cada livro tem a data da última alteração (`mod`). Ao abrir, ao voltar para a página e a
cada mudança, a lista local e a do Gist são unidas livro a livro, e vence a mais recente.
Exclusões ficam como marca `{id, excluido, mod}`. O Gist guarda o histórico de versões.

## Bibliotecas em `lib/`

`barcode-detector` 3.2.4 e `zxing-wasm` 3.1.7, ambas sob licença MIT. Só são carregadas
em navegadores sem leitor de código de barras próprio.
