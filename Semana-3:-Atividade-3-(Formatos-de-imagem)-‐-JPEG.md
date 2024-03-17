**Henrique Lee Amorim - 10389994**

O JPEG é um tipo de imagem rasterizada, ou seja, é formado por blocos de pontos, com cada ponto representando um pixel.<br />
A principal característica do formato é o suporte a compressão, que permite ao arquivo ter tamanho em bytes muito menor do que se não houvesse nenhum tipo de compactação.

A descrição do conteúdo do arquivo de uma imagem JPEG se dá pela estruturação a seguir:

**Cabeçalho**: Todo arquivo JPEG começa com um cabeçalho que contém informações específicas do formato. Isso inclui a assinatura do arquivo e metadados sobre a imagem, como sua largura e altura em pixels.

**Segmentos**: Um arquivo JPEG é composto por vários segmentos. Cada segmento começa com um marcador que consiste em dois bytes. O primeiro byte é sempre 0xFF, e o segundo byte indica o tipo de segmento. Alguns dos segmentos mais comuns incluem:<br />
<br />> Start Of Image (SOI): Marca o início da imagem.<br />
<br />> Quantization Tables (DQT): Define as tabelas de quantização usadas na compressão.<br />
<br />> Start Of Frame (SOF): Contém informações sobre a imagem, como suas dimensões e o número de componentes de cor.<br />
<br />> Huffman Tables (DHT): Define as tabelas de Huffman usadas na compressão.<br />
<br />>  Start Of Scan (SOS): Indica o início dos dados da imagem.<br />
<br />>  End Of Image (EOI): Marca o final da imagem.<br />

**Dados da imagem**: Os dados da imagem são armazenados após os segmentos de cabeçalho. Esses dados são comprimidos usando a codificação Huffman e a transformada discreta de cosseno (DCT). A compressão JPEG é uma forma de compressão com perdas, o que significa que alguma informação é perdida durante a compressão para reduzir o tamanho do arquivo.

**Final do arquivo**: O arquivo termina com um marcador End Of Image (EOI) para indicar que não há mais dados.

<br />REFERÊNCIAS:<br />
https://en.wikipedia.org/wiki/JPEG#JPEG_compression

https://docs.fileformat.com/image/jpeg/

https://metacpan.org/dist/Image-MetaData-JPEG/view/lib/Image/MetaData/JPEG/Structures.pod

https://tecnoblog.net/responde/o-que-e-jpeg/#:~:text=O%20JPEG%20%C3%A9%20um%20tipo,houvesse%20nenhum%20tipo%20de%20compacta%C3%A7%C3%A3o.

https://www.lcs.poli.usp.br/~gstolfi/PPT/APTV0616.pdf