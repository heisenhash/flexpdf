# FlexPDF

**Ferramentas de PDF que não mandam seus arquivos pra ninguém.**

👉 **[Baixar o FlexPDF (arquivo .html)](https://github.com/heisenhash/flexpdf/releases/latest/download/flexpdf.html)**

Depois de baixar, é só abrir o arquivo no navegador. Não precisa instalar nada.

![Tela inicial do FlexPDF com as ferramentas](imagens/inicio.png)

## A proposta

Quase todo site de "juntar PDF" ou "comprimir PDF" funciona do mesmo jeito: você envia o arquivo pro servidor deles, eles processam lá e devolvem. No meio do caminho, o seu documento passou pela máquina de outra pessoa. Pode ser um RG, um comprovante de residência, um contrato, um laudo, um histórico escolar.

E isso acontece justamente com os documentos mais sensíveis. Órgãos públicos, universidades e o Judiciário costumam pedir **um PDF único com todos os anexos**, muitas vezes com limite de tamanho: inscrição em edital, auxílio estudantil, processo judicial, pedido no gov.br. Pra montar esse arquivo, a pessoa acaba subindo RG, comprovante de renda, laudo e contrato num site qualquer.

O FlexPDF faz o contrário. Tudo acontece dentro do seu navegador, no seu aparelho. O arquivo nunca sai dali. Dá pra juntar os anexos na ordem certa, numerar as páginas, comprimir pra caber no limite e limpar os metadados antes de enviar.

- **sem envio:** nenhum PDF é mandado pra servidor nenhum
- **sem conta:** não tem cadastro, login nem e-mail
- **sem rastreio:** não tem anúncio, analytics nem cookie de terceiros
- **funciona offline:** não precisa de internet nenhuma, nem pra abrir
- **dá pra conferir:** o código é aberto e está todo num arquivo só

### Como conferir sozinho

1. abra o FlexPDF e aperte `F12`, aba **Rede** (Network)
2. use qualquer ferramenta com um PDF seu
3. veja que nenhum pedido sai pra internet

Ou mais simples ainda: desligue o Wi-Fi e use normalmente.

### É seguro baixar?

O FlexPDF não é um programa instalável (não é `.exe`, `.apk` nem nada parecido). É uma página HTML, que abre e roda dentro do navegador, com as mesmas restrições de qualquer site: não consegue mexer nos seus arquivos sozinho, só nos que você escolher enviar pra ele, e não tem acesso ao resto do sistema.

O código está todo aberto aqui no repositório e não tem nada escondido nem baixado de fora. Se quiser uma segunda opinião, dá pra enviar o arquivo pro [VirusTotal](https://www.virustotal.com) antes de abrir.

## Como usar

1. baixe o `flexpdf.html` (link no topo ou em **Releases**) e abra no navegador
2. escolha a ferramenta
3. envie os arquivos, ajuste o que quiser e clique em **Gerar PDF**

No computador dá pra instalar como app pelo botão **Instalar** da barra do navegador. Tem tema claro e escuro no botão do topo.

## Telas

| Montando um PDF com prévia ao vivo | Tema escuro |
|---|---|
| ![Ferramenta Montar PDF com a prévia das páginas](imagens/montar-pdf.png) | ![FlexPDF no tema escuro](imagens/tema-escuro.png) |

## O que dá pra fazer

- montar um PDF com imagens, textos e outros PDFs
- juntar e reorganizar páginas
- dividir PDF
- comprimir
- marca d'água e numeração de páginas
- assinar
- apagar ou cobrir trechos e escrever por cima
- limpar metadados (autor, programa, datas), útil antes de compartilhar um arquivo
- PDF para imagens (PNG ou JPG)

## Sobre o código

É um arquivo HTML só, com tudo dentro, inclusive as bibliotecas. Não precisa instalar nada nem rodar servidor. O arquivo de download e o código são o mesmo `flexpdf.html`.

A estrutura do site foi feita com ajuda de IA.

## Bibliotecas usadas

O FlexPDF só existe por causa destes projetos abertos. Eles vão embutidos no arquivo com os avisos de licença originais:

- [pdf-lib](https://github.com/Hopding/pdf-lib), licença MIT (inclui trecho da tslib, da Microsoft, licença Apache 2.0)
- [PDF.js](https://github.com/mozilla/pdf.js), da Mozilla, licença Apache 2.0
- [JSZip](https://github.com/Stuk/jszip), licença MIT ou GPLv3 (usa a [pako](https://github.com/nodeca/pako), licença MIT)
- [core-js](https://github.com/zloirock/core-js), licença MIT

## Licença

MIT. Veja o arquivo `LICENSE`.
