# ImageConverter

**Conversor de imagens gratuito para Windows: arraste suas imagens e transforme-as em JPG · PNG · GIF · WEBP · TIFF com um clique.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · Português (Brasil) · [Français](README.fr.md)

> Este documento é uma tradução. Em caso de divergência, a [versão em coreano](README.ko.md) prevalece.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(64--bit)-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/imageconverter?lang=pt)

![Tela do ImageConverter](images/imageconverter-en.png)

## Visão geral

Uma foto HEIC do iPhone que não abre no PC, um monte de fotos para reduzir para o blog, um PDF que você precisa como uma imagem por página — o ImageConverter resolve.

Arraste arquivos ou pastas para a janela e clique no botão **Converter para**. Pronto. O JPG é salvo menor com o MozJPEG e, se você definir um tamanho, a imagem é ajustada a ele mantendo as proporções. Também dá para converter direto do Explorador de Arquivos com o botão direito.

Os resultados são sempre salvos como **arquivos novos**. O ImageConverter nunca sobrescreve os originais nem qualquer arquivo existente.

## Principais recursos

- **Vários de uma vez** — Adicione vários arquivos ou pastas inteiras (com subpastas) e converta tudo de uma só vez.
- **6 formatos de saída** — JPG · PNG · GIF · WEBP · TIFF · PDF.
- **Muitos formatos de entrada** — JPG, PNG, GIF, BMP, WEBP, TIFF, HEIC, AVIF, PSD, PDF, SVG, TGA, ICO e outros.
- **JPGs menores** — O MozJPEG guarda a mesma qualidade em menos bytes.
- **Redimensionar mantendo a proporção** — Defina só a largura ou a altura; a outra segue a proporção.
- **PDF → imagens** — Salva cada página de um PDF de várias páginas como uma imagem separada.
- **Juntar num só PDF** — Reúne as imagens e os PDFs da lista num único PDF, na ordem da lista.
- **Reconhece sem extensão** — O formato é lido do conteúdo do arquivo, não do nome.
- **Originais protegidos** — Se o nome já existir, salva como `photo (1).jpg`.
- **Renomear** — Salve os resultados com o nome original, ou com número sequencial (`MyImage001`), texto adicionado antes/depois ou um nome aleatório.
- **Reunir sob a pasta original** — Junte os resultados numa pasta como `Converted` dentro da pasta de cada original.
- **Arrumar depois de converter** — Remova da lista os arquivos convertidos e mova os originais convertidos para a Lixeira.
- **Menu de contexto do Explorador** — No Windows 10 e 11, inclusive no menu padrão do Windows 11.
- **Arrastar para converter** — Enquanto arrasta arquivos no Explorador, pressione `Alt`: um menu de formatos aparece em volta do cursor e, ao soltar sobre ele, a conversão é imediata.
- **23 idiomas** — Segue o formato regional do Windows, ou escolha um você mesmo em Configurações.
- **Tema escuro** — Escolha Sistema · Claro · Escuro.

## Download / Instalação

| Tipo | Link |
|---|---|
| Instalador | [Download](https://down.kilho.net/imageconverter?lang=pt) |
| Portátil (ZIP) | [Download](https://down.kilho.net/imageconverter?lang=pt&nosetup) |

Com o instalador, o ImageConverter abre assim que a instalação termina, e a entrada no menu Iniciar e o menu de contexto do Explorador são registrados; além disso, ao iniciar o Windows um ícone é colocado na área de notificação para deixar o arrastar para converter pronto. Na versão portátil, descompacte o ZIP e execute `ImageConverter.exe` — mantenha a pasta `vendor` junto ao executável. **O menu de contexto do Explorador e o arrastar para converter vêm com o instalador.**

## Como usar

### Primeiros passos

1. Abra o ImageConverter. Aparece uma lista de arquivos vazia.
2. Arraste para a lista as imagens ou pastas que quer converter. Só entram os arquivos cujo formato é reconhecido; a coluna **Tipo** mostra o formato de origem e **Status** mostra `Pronto`.
3. Na caixa de tamanho, no canto inferior esquerdo, escolha **Original**, **Largura** ou **Altura**. Com Largura ou Altura, aparece ao lado uma caixa de tamanho (px).
4. Confira o formato de saída. O botão no canto inferior direito o mostra, por exemplo **Converter para JPG**. Para mudar, clique com o **botão direito** no botão e escolha JPG · PNG · GIF · WEBP · TIFF · PDF.
5. Clique no botão. Aparece uma barra de progresso e o status de cada arquivo passa de `Convertendo` para `Sucesso`.
6. Por padrão, os arquivos convertidos são salvos na **mesma pasta do original**, com o mesmo nome e a nova extensão.

### Organização da tela

**Janela principal**

| Elemento | O que faz |
|---|---|
| Lista de arquivos | **Nome do arquivo** · **Tipo** (formato de origem detectado) · **Status** (`Pronto` / `Convertendo` / `Sucesso` / `Falha`) |
| Botão direito na lista | **Remover** · **Remover tudo** |
| Escolha de tamanho | **Original** · **Largura** · **Altura** |
| Caixa de tamanho | Digite um número ou escolha um tamanho comum com o botão `▾` (visível só com Largura ou Altura) |
| Botão **Converter para JPG** | Clique para começar. Botão direito para escolher o formato de saída |
| Botão de engrenagem | À direita da barra de título (à esquerda de Minimizar). Abre a janela **Configurações** |

**Configurações → Geral**

| Elemento | O que faz |
|---|---|
| **Pasta de saída** | **Pasta do arquivo original** · **Subpasta** · uma pasta escolhida (padrão `Área de Trabalho\ImageConverter`). Escolha **Selecionar pasta…** para trocar |
| **Nome da pasta** | Com **Subpasta**, o nome da pasta criada dentro da pasta do original (padrão `Converted`) |
| **Formato** | JPG · PNG · GIF · WEBP · TIFF · PDF (a mesma configuração do menu do botão direito do botão). Com JPG · WEBP · PDF aparece ao lado uma caixa de qualidade (40 a 100, padrão 75); a qualidade é lembrada para cada formato |
| **Tema** | **Sistema** · **Claro** · **Escuro** |
| **Idioma** | **Sistema** (formato regional do Windows) ou um dos 23 idiomas |
| **Executar ao iniciar** | Coloca o ícone na área de notificação ao entrar no Windows, para que o arrastar para converter fique pronto (só na versão instalada) |
| **Segurar e arrastar** | Começar a arrastar com esta tecla pressionada abre o menu de arrastar para converter — **Desativado** (padrão) · Ctrl · Shift · Alt |
| **Pressionar ao arrastar** | Pressionar esta tecla durante o arraste abre o menu de arrastar para converter — padrão Alt |

**Configurações → Conversão**

| Elemento | O que faz |
|---|---|
| **Renomear** | **Nome original** (padrão) · **Número sequencial** · **Adicionar antes/depois** · **Aleatório** |
| **Nome e dígitos** | Com **Número sequencial** — o texto inicial e a quantidade de dígitos (1 a 6). Ex.: `MyImage` + `001` → `MyImage001`, `MyImage002` … |
| **Texto a adicionar** | Com **Adicionar antes/depois** — **Antes** ou **Depois**, e o texto. Ex.: `Fix_photo`, `photo_Fix` |
| **Comprimento** · **Caracteres** | Com **Aleatório** — o comprimento do nome (4 a 64, padrão 8) e os caracteres usados (maiúsculas · minúsculas · números · símbolos, à escolha) |
| **Exemplo** | Mostra o nome que a regra atual vai gerar |
| **Após converter** | **Remover da lista os arquivos convertidos** · **Mover os originais convertidos para a Lixeira** |

As mudanças são salvas na hora; pressione `Esc` para fechar a janela. **Sobre** mostra a versão, o autor, o site e a licença.

### O que fazer quando…

**Converter fotos do iPhone (HEIC) para JPG**
Arraste os arquivos HEIC, ou a pasta com eles, para a lista, deixe o formato em **JPG** e clique. As fotos são salvas **na posição certa** conforme a rotação registrada pelo celular, então não é preciso girar à mão as que saíram deitadas.

**Ajustar o tamanho de fotos para blog ou loja virtual**
Escolha **Largura** na caixa de tamanho e selecione a largura desejada, por exemplo `1280`. A altura segue a proporção, então nada fica distorcido. Para um valor fora da lista, basta digitar o número (1 a 30000). Fotos mais estreitas que essa largura também são levadas a ela.

**Deixar todas as imagens com a mesma altura, como miniaturas**
Escolha **Altura**: todos os resultados ficam com a mesma altura e cada largura segue a própria proporção. Prático para alinhar numa fileira fotos horizontais e verticais misturadas.

**Diminuir arquivos para enviar por e-mail ou mensageiro**
Com **JPG**, o MozJPEG guarda a mesma qualidade num arquivo menor. Para reduzir mais, baixe a caixa de qualidade ao lado de **Configurações → Formato** para cerca de 60 e reduza também o tamanho com **Largura**. Salvar em **WEBP** costuma dar um arquivo menor que o JPG.

**Manter o fundo transparente**
PNG, SVG e outras imagens com transparência a mantêm quando salvas em **PNG** ou **WEBP**. O JPG não comporta transparência, então escolha PNG ou WEBP para logotipos e ícones.

**Exportar um logotipo SVG como PNG no tamanho necessário**
Adicione o SVG, defina **Largura** como `512`, por exemplo, e converta para **PNG**. Em vez de ampliar uma imagem pequena, ele **desenha a imagem de novo nesse tamanho**, então fica nítida mesmo grande.

**Transformar um PDF em uma imagem por página**
Adicione um PDF e converta: cada página é salva num arquivo numerado — `document-001.jpg`, `document-002.jpg` … Com **Original**, as páginas saem no tamanho da tela; com **Largura**, são desenhadas nítidas nessa largura. O fundo é branco. O status mostra `Sucesso` quando todas as páginas foram salvas.

**Juntar várias fotos ou documentos num só PDF**
Clique com o botão direito no botão, escolha **PDF** e clique em **Converter para PDF**: todos os arquivos da lista vão para um único PDF, **na ordem da lista**. Dá para misturar imagens e PDFs; as páginas de um PDF entram como estão.
- Prático para enviar várias fotos de recibos como um só documento, ou juntar imagens digitalizadas com um PDF existente.
- O nome e o local do arquivo seguem o primeiro arquivo da lista, e a regra de **Renomear** também vale. Ex.: se `receipt1.jpg` vem primeiro, você recebe `receipt1.pdf`.
- A configuração de tamanho vale para as imagens, e as áreas transparentes ficam brancas. Deixe em **100** a caixa de qualidade ao lado de **Configurações → Formato** para colocar as imagens sem nenhuma perda de qualidade.

**Trocar um GIF animado por WEBP**
Quando o formato de saída é **GIF** ou **WEBP**, todos os quadros da animação são mantidos. Converter um GIF animado em WEBP mantém o movimento e reduz o tamanho. Ao salvar em JPG · PNG · TIFF, fica salvo o primeiro quadro.

**Salvar em WEBP sem perder qualidade**
Coloque **Configurações → Formato** em **WEBP** e suba a caixa de qualidade ao lado para **100**: ele é salvo sem perdas. Serve para guardar uma cópia idêntica pixel a pixel e menor que um PNG.

**Converter todas as imagens de uma pasta**
Arraste uma pasta inteira: todas as subpastas são percorridas e só as imagens entram na lista. Outros arquivos, como documentos ou vídeos, ficam de fora automaticamente, e o mesmo arquivo nunca entra duas vezes.

**Arquivos sem extensão ou com a extensão errada**
O ImageConverter lê o formato do **conteúdo do arquivo**, não do nome. Arquivos sem extensão, ou um `.jpg` que na verdade é PNG, são reconhecidos corretamente, e o resultado recebe a extensão certa.

**Reunir os resultados numa só pasta**
Em **Configurações → Pasta de saída**, escolha a opção de pasta e todos os resultados irão para lá. O padrão é `Área de Trabalho\ImageConverter`, criada na conversão se ainda não existir. Escolha **Selecionar pasta…** para usar outra pasta. Para deixar os resultados ao lado dos originais, escolha **Pasta do arquivo original**.

**Guardar os resultados numa pasta própria ao lado dos originais**
Escolha **Subpasta** em **Configurações → Pasta de saída** e os resultados se reúnem numa pasta `Converted` dentro da pasta de cada original. A pasta é criada na conversão se ainda não existir; troque o nome na caixa **Nome da pasta**. Mesmo convertendo fotos de várias pastas de uma vez, cada resultado fica dentro da sua própria pasta e não se mistura com os originais. O menu do Explorador e o arrastar para converter também seguem essa configuração.

**Dar nomes sequenciais aos resultados**
Em **Configurações → Conversão → Renomear**, escolha **Número sequencial** e digite `MyImage` e `001` em **Nome e dígitos**: os resultados são salvos como `MyImage001.jpg`, `MyImage002.jpg` … Se um nome já existir na pasta de destino, passa para o número seguinte. A caixa **Exemplo** abaixo mostra o nome antes. Num PDF, o número da página vem depois desse nome, como em `MyImage001-001.jpg`.

**Marcar o nome original ou salvar com um nome aleatório**
Escolha **Adicionar antes/depois** e digite um texto em **Texto a adicionar**: com **Antes** você obtém `Fix_photo.jpg`, com **Depois** `photo_Fix.jpg`. **Aleatório** salva com um nome que não revela o original, usando o **Comprimento** (4 a 64) e os **Caracteres** (maiúsculas · minúsculas · números · símbolos) escolhidos. A renomeação vale igualmente na janela principal, no menu do Explorador e no arrastar para converter.

**Arrumar os originais logo depois de converter**
Em **Configurações → Conversão → Após converter**, ative **Remover da lista os arquivos convertidos** e as linhas convertidas com sucesso saem da lista ao terminar. Ative **Mover os originais convertidos para a Lixeira** e cada original convertido com sucesso vai para a Lixeira. Nada é apagado de vez, então dá para restaurá-los pela Lixeira; originais em locais sem Lixeira, como um compartilhamento de rede, ficam onde estão. Essas configurações valem ao converter pela janela principal e pelo menu do Explorador, não no arrastar para converter.

**Já existe um arquivo com o mesmo nome**
Nada é sobrescrito. Se `photo.jpg` existir, o resultado é salvo como `photo (1).jpg`, `photo (2).jpg` e assim por diante. Mesmo reduzindo um JPG para JPG, o original fica intacto.

**Converter direto do Explorador de Arquivos**
Selecione uma ou mais imagens no Explorador, botão direito → **Conversão de imagem** → **Converter para WebP**, **Converter para PNG**, **Converter para JPG** ou **Converter para PDF**. Abre uma janela com esses arquivos; escolha um tamanho e clique no botão. **Converter para PDF** junta todos os arquivos selecionados num só PDF.
- Os resultados são salvos na **mesma pasta dos originais** (dentro dela quando a **Pasta de saída** é **Subpasta**), e a janela fecha sozinha ao terminar.
- Clique com o botão direito em outros arquivos e converta de novo: cada um abre sua própria janela, então podem rodar ao mesmo tempo.
- O menu aparece quando você seleciona arquivos JPG · PNG · GIF · BMP · WEBP · TIFF · HEIC · AVIF · PSD · PDF · SVG · TGA.

**Converter arrastando, sem abrir a janela**
Enquanto arrasta imagens ou pastas no Explorador, pressione `Alt` uma vez: aparece em volta do cursor um menu redondo com seis espaços — JPG · PNG · GIF · WEBP · TIFF · PDF. Solte o botão do mouse sobre o que quiser e a conversão começa na hora. Soltar sobre **PDF** junta todos os arquivos arrastados num só PDF.
- Os resultados são salvos na **mesma pasta dos originais** (dentro dela quando a **Pasta de saída** é **Subpasta**), com o tamanho, a qualidade e a renomeação salvos no ImageConverter.
- O menu encolhe para um anel de progresso enquanto trabalha e deixa um ✓ ao terminar.
- Soltar no centro do menu não faz nada. Durante uma conversão, clique no anel ou pressione `Esc` para parar.
- As teclas são trocadas em **Configurações**. **Pressionar ao arrastar** (padrão Alt) é a tecla pressionada no meio do arraste; **Segurar e arrastar** (padrão **Desativado**) é a que fica pressionada antes de começar a arrastar. Cada uma pode ser Ctrl · Shift · Alt, ou **Desativado**.

**Abrir rápido pela área de notificação**
A versão instalada coloca um ícone do ImageConverter na área de notificação ao iniciar o Windows. Clique nele para abrir o ImageConverter ou, se já estiver aberto, trazer a janela para a frente. Clique com o botão direito no ícone e escolha **Sair** para fechá-lo; o arrastar para converter fica pausado até ele voltar. Desative **Configurações → Executar ao iniciar** e o ícone deixa de aparecer a partir do próximo login.

**Usar uma tela escura**
Escolha **Escuro** em **Configurações → Tema**. Com **Sistema**, segue o modo claro · escuro do Windows.

**Ver a tela em outro idioma**
Escolha um idioma em **Configurações → Idioma** e a tela muda para ele na hora. Com **Sistema**, segue o formato regional do Windows.

**Fazer as mesmas fotos em vários formatos**
A lista continua lá depois da conversão (a não ser que **Remover da lista os arquivos convertidos** esteja ativado). Clique com o botão direito no botão, troque o formato e clique de novo para gerar os mesmos arquivos em outro formato.

**Organizar a lista**
Selecione as linhas a remover (`Ctrl` · `Shift` para várias), clique com o botão direito na lista e escolha **Remover**. Para limpar tudo, escolha **Remover tudo**. As linhas só saem da lista; os arquivos em si não são apagados.

**Parar no meio de uma conversão**
Feche a janela e aparece a pergunta **Parar a conversão e sair?** Clique em **Sim**: ele termina o arquivo em andamento e então fecha. Os resultados já salvos continuam onde estão.

## Configuração

As mudanças feitas em **Configurações** e a escolha de tamanho na janela principal são lembradas automaticamente para a próxima vez.

| Item | Padrão |
|---|---|
| Formato | JPG |
| Tamanho | Original (Largura 640 / Altura 540) |
| Qualidade | 75 (JPG · WEBP · PDF separadamente) |
| Pasta de saída | Pasta do arquivo original (pasta escolhida padrão: `Área de Trabalho\ImageConverter`) |
| Nome da pasta | `Converted` |
| Renomear | Nome original |
| Após converter | Ambos desativados |
| Tema | Sistema |
| Idioma | Sistema — formato regional do Windows (inglês se o idioma não for suportado) |
| Executar ao iniciar | Ativado (versão instalada) |
| Segurar e arrastar | Desativado |
| Pressionar ao arrastar | Alt |

## Requisitos

- Windows 10 · Windows 11 (64 bits)
- Tudo o que é preciso para converter vem incluído — nada mais para instalar. Não requer permissão de administrador para executar o programa.
- A conexão com a Internet é usada apenas para avisos de nova versão. Todas as conversões acontecem no seu PC.

## Atualizações

O ImageConverter **não** se atualiza sozinho. Ao iniciar (e, na versão instalada, também ao iniciar o Windows), verifica se há uma versão nova e mostra um aviso; ao clicar em **Sim**, a página de download é aberta e o programa é encerrado. As novas versões são publicadas manualmente após verificação interna e anunciadas na [página do ImageConverter](https://kilho.net/imageconverter). Veja o [aviso sobre a política de atualização](https://en.kilho.net/archives/notice/2940).

## Licença

O ImageConverter é **freeware**. Use gratuitamente e sem restrições em qualquer lugar — empresa, casa, órgãos públicos, escola — e redistribua livremente.

## Links

- Site: <https://kilho.net/imageconverter>
- Fórum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
