<p align="center"><img src="imagens/logo.png" alt="Art Game – Manutenção em Vídeo Games" width="420"></p>

# ARTGAMEtorrents para PS4

Aplicativo para PS4 desbloqueado que **baixa arquivos por torrent direto no console** e, quando o download
termina, **instala o .pkg sozinho**. Você envia o `.torrent` ou o link magnet pelo celular, apontando a câmera
para o QR Code da tela.

Feito pela **Art Game – Manutenção em Vídeo Games**.

## ⬇️ Download

**[Baixar ARTGAMEtorrents v1.19 (.pkg)](https://github.com/artgamecell/ARTGAMEtorrents-PS4/raw/main/download/ARTGAMEtorrents-v1.19.pkg)**

O nome do arquivo traz o número da versão. Quando sair uma versão nova, ela aparece aqui no lugar desta.

## O que você precisa

- PS4 **desbloqueado** (HEN), com o menu *Debug Settings* e o *Package Installer*;
- PS4 e celular **na mesma rede Wi-Fi**;
- um jeito de copiar o .pkg para o PS4: **FTP** (FileZilla, por exemplo) ou pendrive;
- espaço livre: mais ou menos **o dobro do tamanho** do que você vai baixar e instalar.

## Como instalar o app

1. Baixe o arquivo `ARTGAMEtorrents-v1.19.pkg` pelo link acima.
2. Copie para o PS4, na pasta **`/data/pkg`**:
   - **Pelo FileZilla (FTP):** conecte no IP do PS4 (porta do FTP do seu desbloqueio, normalmente 2121),
     abra a pasta `/data/pkg` (crie se não existir) e arraste o arquivo para lá.
   - **Pelo pendrive:** coloque o arquivo na raiz do pendrive (formatado em exFAT ou FAT32).
3. No PS4: **Settings → Debug Settings → Game → Package Installer** e escolha o `ARTGAMEtorrents`.
4. O app aparece na tela inicial do PS4.

Para **atualizar**, faça o mesmo com o .pkg da versão nova; ela instala por cima.

## Como usar

<p align="center"><img src="imagens/lista.png" alt="Tela principal com a lista e o QR Code" width="720"></p>

### 1. Envie o torrent pelo celular

<img src="imagens/celular.png" alt="Página de envio no celular" width="240" align="right">

1. Abra o app no PS4.
2. Aponte a **câmera do celular para o QR Code** da tela. A página de envio abre sozinha no navegador.
   (Se preferir, digite no navegador o endereço que aparece no topo da tela, por exemplo `http://192.168.0.15:8080`.)
3. Toque na caixa **"Toque aqui para escolher os arquivos .torrent"** e escolha um ou mais arquivos,
   **ou** cole um **link magnet** no campo de baixo.
4. Toque em **Enviar**. O item aparece na lista do PS4 na hora.

Também funciona por FTP: coloque os `.torrent` em `/data/artgametorrents/torrents` e aperte □ no app.

<br clear="right">

### 2. Baixe

Escolha o item na lista e aperte **✕**. A tela mostra a velocidade, os peers e o tempo restante.

> ⚠️ **Não saia do app enquanto baixa.** O PS4 não deixa bloquear o botão PS. Se o app sair da tela
> (botão PS, abrir outro jogo, descanso), o download é **cancelado** para não corromper nada.
> O que já baixou fica salvo: abra o mesmo item de novo e ele continua de onde parou.

### 3. Instalação automática

<p align="center"><img src="imagens/concluido.png" alt="Download concluído e instalado" width="720"></p>

Quando o download termina, o app:

1. pega o `.pkg` baixado e coloca em `/data/pkg`;
2. manda o PS4 instalar. O andamento aparece em **Notificações → Downloads**;
3. apaga as sobras do download (textos, imagens, a pasta do torrent);
4. **deixe o app aberto** até a instalação acabar: aí ele apaga o `.pkg` sozinho para liberar espaço.

O jogo aparece na tela inicial do PS4. Se a instalação não começar, aperte **△** para tentar de novo,
ou instale pelo *Package Installer* a partir de `/data/pkg`.

Downloads que **não** têm `.pkg` (ferramentas, arquivos .zip etc.) **nunca são apagados**. Eles ficam na
pasta de destino.

## Configurações

Aperte **OPTIONS** na lista. As escolhas ficam salvas.

<p align="center"><img src="imagens/config.png" alt="Tela de Configurações" width="720"></p>

| Opção | Padrão | O que faz |
|---|---|---|
| Onde salvar os downloads | Pasta de instalação (`/data/pkg`) | Também pode ser o HD interno (`/data/artgametorrents/downloads`) ou o pendrive, quando o desbloqueio deixa o app ver o pendrive. |
| Instalar o .pkg automaticamente ao terminar | ☑ ligado | Desligado: aperte △ na tela do download para instalar quando quiser. |
| Apagar o .pkg de /data/pkg depois de instalar | ☑ ligado | Desligue se quiser guardar o .pkg, por exemplo para copiar para um HD externo. |
| Apagar as sobras do download depois de instalar | ☑ ligado | Remove textos, imagens e a pasta do torrent depois que o .pkg sai dela. |
| Ocultar IP na tela | ☐ desligado | Esconde o IP e o QR Code, para tirar foto ou gravar vídeo da tela. |

## Botões

| Botão | Na lista | Durante o download |
|---|---|---|
| ✕ | baixar o item selecionado | voltar (depois que terminar) |
| ○ | apagar o item da lista | cancelar o download (pede confirmação) |
| △ | trocar o destino | instalar o .pkg de novo (depois que terminar) |
| □ | atualizar a lista | |
| L1 / R1 | página anterior / próxima | |
| OPTIONS | abrir as Configurações | ocultar / mostrar o IP |

## Perguntas comuns

**O download fica parado em 0 ou muito lento.**
A velocidade depende de quantas pessoas estão compartilhando o arquivo. Se ninguém está compartilhando,
não tem de onde baixar. Isso não é defeito do app. Tente outro torrent do mesmo conteúdo, com mais
"seeds" no site de onde você pegou.

**Preciso mesmo do dobro do espaço?**
Durante a instalação existem o `.pkg` e o jogo instalado ao mesmo tempo. Depois que a instalação termina,
o `.pkg` é apagado (se a opção estiver ligada) e o espaço volta.

**Posso apagar o .pkg depois de instalar?**
Pode, depois que o jogo aparece na tela inicial e abre. Com o app aberto até o fim, ele mesmo apaga.

**O app não vê meu pendrive.**
Alguns desbloqueios não deixam apps verem o pendrive. Use o celular (QR Code) ou o FTP para enviar os
torrents, e baixe no HD interno ou em `/data/pkg`.

**A página do celular não abre.**
Confira se o celular está no **mesmo Wi-Fi** do PS4 (não nos dados móveis) e use o endereço que aparece
no topo da tela do app.

**Onde fica o registro (log) para pedir ajuda?**
No navegador do celular: `http://IP-do-PS4:8080/log`. Também fica em `/data/artgametorrents/log.txt`.

## Aviso

Use o app somente com conteúdo que você tem direito de baixar. A Art Game não fornece nem indica torrents.
O app é distribuído como está, sem garantia, para consoles desbloqueados por conta e risco do usuário.
