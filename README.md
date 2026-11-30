# Player de Música

Player de música no navegador, com capa da música, temas animados e letras sincronizadas.
Toca as músicas do seu aparelho e vídeos do YouTube (player oficial) na mesma fila.

## Telas

- **Player:** capa da música em destaque, barra de tempo, curtir, aleatório, repetir (todas ou uma), volume, velocidade (0,75x a 1,5x) e timer para dormir. Três visualizações: **Música** (capa), **Vídeo** (só para faixas do YouTube) e **Letra**.
- **Buscar:** com a caixa vazia, mostra a tela inicial: Tocadas recentemente, Para você e Em alta na música. Digitando, filtra as músicas do aparelho e busca no YouTube. Também aceita link de vídeo ou de playlist.
- **Biblioteca:** Fila, Curtidas, Listas e Recentes. Em cada música, o botão de opções permite tocar a seguir, adicionar à fila, curtir, adicionar a uma lista e remover.
- **Temas:** Fumaça (segue as cores da música), Neve, Sakura, Aurora, Chuva, Neon e Estrelado.
- **Mini player:** aparece embaixo quando você sai da tela do Player.

## Capas

- **YouTube:** usa a imagem do próprio vídeo.
- **MP3 do aparelho:** mostra a capa embutida no arquivo (ID3v2). Outros formatos, como M4A e FLAC, e arquivos sem capa mostram um quadrado colorido com a inicial.

## Músicas do aparelho

Toque em **Adicionar músicas** na tela Buscar e escolha os arquivos. Nomes no formato `Artista - Título` separam artista e título.
Para letra sincronizada, selecione também o `.lrc` de mesmo nome (`Artista - Titulo.mp3` e `Artista - Titulo.lrc`). Para as demais músicas, o app tenta achar a letra no [LRCLIB](https://lrclib.net), um serviço aberto de letras. Pode não achar ou errar, e você sempre pode adicionar um `.lrc`.
Os arquivos não saem do seu aparelho.

## YouTube

Usa o player oficial incorporado: os anúncios e as regras do YouTube continuam valendo. Por regra do YouTube, o player não pode ser escondido nem tocar só o áudio. Por isso, no modo **Música** a capa fica em destaque e o player aparece em tamanho reduzido (mínimo de 200 px de altura) logo abaixo. No modo **Vídeo** ele aparece grande, com botão de tela cheia. O vídeo **pausa quando você sai da tela do Player**.

- Só funciona em endereço `http` ou `https`. No GitHub Pages funciona direto. No computador, rode `python3 -m http.server 8000` na pasta e abra `http://localhost:8000`.
- **Links:** cole o link de um vídeo ou de uma playlist na tela Buscar.
- **Busca por nome:** toque em **Chave** e cole uma chave da YouTube Data API v3 (gratuita, criada no Google Cloud Console). Ela fica salva só no seu navegador. Com a chave, as playlists vêm completas (até 200 músicas) e com títulos.
- Playlists sem chave funcionam se forem públicas, e os títulos aparecem aos poucos. Playlists privadas e as automáticas (Mix) não funcionam.

## Tela inicial

Precisa da chave da YouTube Data API (sem ela, aparecem só as tocadas recentemente).

- **Em alta na música:** a lista oficial de músicas mais populares do seu país, pelo idioma do navegador.
- **Para você:** vídeos de música dos artistas das suas curtidas e recentes, sem repetir o que você já ouviu. É uma sugestão simples, não o algoritmo do YouTube Music.
- **Cota:** as listas ficam guardadas por 6 horas no navegador. Cada atualização usa cerca de 300 das 10.000 unidades gratuitas diárias da chave. O botão **Atualizar sugestões** força uma nova busca.

## Listas, curtidas e recentes

Ficam salvas no navegador. Músicas do YouTube tocam sempre. Para músicas do aparelho, o navegador não guarda os arquivos: adicione os arquivos de novo a cada visita e as listas voltam a tocar. A fila atual não é salva.

## Publicar no GitHub Pages

1. Crie um repositório e envie estes arquivos.
2. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Em alguns minutos o app abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Créditos

Visual e ideias (temas e dock) inspirados em [ZYX](https://github.com/henrywizzrd/zyx) (MIT) e [Echo Music](https://github.com/EchoMusicApp/Echo-Music).
Este projeto é uma recriação independente para a web e não usa código desses repositórios.

## Licença

MIT. Veja o arquivo `LICENSE`.
