# Player de Música

Player de música no navegador, com capa da música, temas animados e letras sincronizadas.
Toca as músicas do seu aparelho e vídeos do YouTube (player oficial) na mesma fila.

## Telas

- **Início:** as músicas para ouvir: Tocadas recentemente, Suas curtidas, Para você, Em alta na música e todas as Suas músicas do aparelho, com Tocar tudo e Embaralhar.
- **Buscar:** filtra as músicas do aparelho e busca no YouTube. Também aceita link de vídeo ou de playlist.
- **Biblioteca:** Fila, Curtidas, Listas e Recentes. Em cada música, o botão ⋯ permite tocar a seguir, adicionar à fila, curtir, adicionar a uma lista e remover.
- **Balão do player:** quando há música tocando, um balão flutua em cima do dock, com a capa, o título, o artista, play/pausa, próxima e uma barrinha de progresso. Toque nele para abrir o player em tela cheia.
- **Player (tela cheia):** capa em destaque, barra de tempo, curtir, aleatório, repetir (todas ou uma), volume, velocidade (0,75x a 1,5x) e timer para dormir. Três visualizações: **Música**, **Vídeo** (só para faixas do YouTube) e **Letra**. Para fechar, toque na seta no topo, arraste o topo para baixo ou aperte Esc.
- **Temas:** Fumaça (segue as cores da música), Neve, Sakura, Aurora, Chuva, Neon e Estrelado.

## Letras

- **Busca automática:** para cada música, o app procura a letra no [LRCLIB](https://lrclib.net), um serviço aberto de letras. Ele limpa o título (tira "Official Video" e parecidos), separa artista e música quando o título do YouTube vem como "Artista - Música" e confere a duração antes de aceitar.
- **Rolagem sincronizada:** quando a letra é sincronizada, a linha atual fica destacada e a tela rola junto com a música. Tocar numa linha pula para aquele momento. Se você rolar com o dedo, a rolagem automática espera 5 segundos.
- **Sem sincronização:** se só existir letra em texto, ela aparece assim mesmo e a rolagem acompanha o tempo da música de forma aproximada.
- **Trocar letra:** na aba Letra, o botão **Trocar letra** abre uma lista de letras candidatas (com a busca editável) para você escolher a certa. Também dá para remover a letra ou adicionar um arquivo `.lrc`.
- **Memória:** a letra escolhida fica guardada no navegador, então não precisa buscar de novo.
- Um arquivo `.lrc` com o mesmo nome da música (`Artista - Titulo.mp3` e `Artista - Titulo.lrc`) é usado automaticamente.

## Capas

- **YouTube:** usa a imagem do próprio vídeo.
- **MP3 do aparelho:** mostra a capa embutida no arquivo (ID3v2). Outros formatos, como M4A e FLAC, e arquivos sem capa mostram um quadrado colorido com a inicial.

## Músicas do aparelho

Toque em **Adicionar músicas** (no Início ou em Buscar) e escolha os arquivos. Nomes no formato `Artista - Título` separam artista e título. Os arquivos não saem do seu aparelho.

## YouTube

Usa o player oficial incorporado: os anúncios e as regras do YouTube continuam valendo. Por regra do YouTube, o player não pode ser escondido nem tocar só o áudio. Por isso, no modo **Música** a capa fica em destaque e o player aparece em tamanho reduzido (mínimo de 200 px de altura) logo abaixo. No modo **Vídeo** ele aparece grande, com botão de tela cheia. O vídeo **pausa quando você fecha o player em tela cheia**. Ao tocar numa faixa do YouTube, o player abre sozinho.

- Só funciona em endereço `http` ou `https`. No GitHub Pages funciona direto. No computador, rode `python3 -m http.server 8000` na pasta e abra `http://localhost:8000`.
- **Links:** cole o link de um vídeo ou de uma playlist na tela Buscar.
- **Chave da API:** para buscar por nome e ter as sugestões do Início, crie uma chave da YouTube Data API v3 (gratuita): no Google Cloud Console, crie um projeto, ative a YouTube Data API v3 e crie uma Chave de API. Toque em **Ativar sugestões** no Início (ou em **Chave** em Buscar) e cole. Ela fica salva só no seu navegador. Se quiser, restrinja a chave ao endereço do seu site.
- **Playlists:** com a chave, vêm completas (até 200 músicas) e com títulos. Sem chave, funcionam se forem públicas, e os títulos aparecem aos poucos. Playlists privadas e as automáticas (Mix) não funcionam.

## Sugestões do Início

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
