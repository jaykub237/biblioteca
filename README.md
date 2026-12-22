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

A chave do Google Books é opcional. Sem ela, a página usa o endereço antigo de feeds do Google Books, que responde sem chave mas pode ser desligado um dia.
Restrinja a chave ao endereço do site no console do Google.

## De onde vêm os dados

- **ISBN e código de barras:** BrasilAPI (CBL e outras), Google Books e Open Library.
- **Título e autor:** Google Books e Open Library. Uma basta: se a outra cair, a busca continua.

A primeira fonte manda e as outras preenchem os campos vazios. A ficha mostra a origem.

## Notas, sinopses e sugestões

- **Notas:** de 0,5 a 5, com meia estrela, uma por pessoa. Só valem quando a pessoa marcou "Leu".
- **Sinopses:** vêm da CBL (BrasilAPI) e, se faltar, do Google Books, que recusa rajadas; por isso as pausas.
- **O que ler agora:** compara sinopse, gênero e autoria com os livros lidos, no próprio navegador, sem IA.
  Nota alta pesa a favor; livro abandonado pesa contra e exclui a mesma autoria.
  As descobertas vêm do Google Books, só de editoras da lista `CASAS` no código.

## Capas

A capa é procurada pelo ISBN nos endereços de imagem da Amazon e, se faltar, na Open Library.
O endereço da Amazon não é uma API oficial e pode mudar; nesse caso a segunda fonte assume.
Na ficha dá para enviar uma foto, procurar outra capa pelo título ou tirar a capa.

Fotos enviadas são reduzidas (até 480×720) e vão para um segundo Gist secreto,
"Julião, capas", um arquivo por foto. Cada aparelho guarda uma cópia no IndexedDB.

## Sincronização

Cada livro tem a data da última alteração (`mod`). Ao abrir, ao voltar para a página e a
cada mudança, a lista local e a do Gist são unidas livro a livro, e vence a mais recente.
Exclusões ficam como marca `{id, excluido, mod}`. O Gist guarda o histórico de versões.

## Bibliotecas em `lib/`

`barcode-detector` 3.2.4 e `zxing-wasm` 3.1.7, ambas sob licença MIT. Só são carregadas
em navegadores sem leitor de código de barras próprio.
