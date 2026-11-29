# Vinil Player

Player de música no navegador, com disco de vinil, temas animados e letras sincronizadas.
Roda direto no celular ou no computador, sem instalar nada e sem enviar seus arquivos para a internet.

## Recursos

- **Vinil:** o disco gira enquanto a música toca. A barra de tempo curva em volta dele pode ser arrastada.
- **Temas ao vivo:** Fumaça (segue as cores da música), Neve, Sakura, Aurora, Chuva, Neon e Estrelado.
- **Dock de vidro:** navegação por Player, Fila, Letra, Temas e YouTube. Fica vertical com o celular deitado.
- **Letras:** coloque um arquivo `.lrc` com o mesmo nome da música (ou adicione depois) e a letra sincroniza.
- **Controles:** aleatório, repetir, volume e velocidade (0,75x a 1,5x).
- **YouTube:** aba com o player oficial incorporado. Cole links de vídeos ou de playlists, ou busque por nome (precisa de uma chave da YouTube Data API v3, gratuita). Os anúncios e as regras do YouTube continuam valendo, e o player fica sempre visível enquanto toca.
- **Disco do YouTube:** a capa do vídeo gira num vinil acima do player, com os temas ao fundo.
- **Listas salvas:** salve a fila atual com um nome, no YouTube ou nas músicas locais, e toque depois. Ficam guardadas no navegador. Nas listas locais, os arquivos precisam ser adicionados de novo a cada visita, porque o navegador não guarda os arquivos.
- **Velocidade e timer:** 0,75x a 1,5x nos dois players, e timer para dormir de 15, 30, 45 ou 60 minutos.
- **Privacidade:** as músicas locais são lidas do seu aparelho e não saem dele.

## Como usar

1. Abra `index.html` no navegador (ou use o link do GitHub Pages).
2. Na aba **Fila**, toque em **Adicionar músicas** e escolha seus arquivos de áudio.
3. Para ter letra, selecione também o `.lrc` de mesmo nome, por exemplo `Artista - Musica.mp3` e `Artista - Musica.lrc`.

Nomes no formato `Artista - Título` mostram artista e título separados.

## YouTube

O player do YouTube só funciona em endereço `http` ou `https`. No GitHub Pages funciona direto. No computador, rode `python3 -m http.server 8000` na pasta e abra `http://localhost:8000`.
Playlists sem chave funcionam, mas só as públicas e com títulos carregados aos poucos. Com a chave, a playlist vem completa (até 200 músicas) e com títulos.
Para buscar por nome, toque em **Chave** na aba YouTube e cole sua chave. Ela fica salva só no seu navegador.

## Publicar no GitHub Pages

1. Crie um repositório e envie estes arquivos.
2. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Em alguns minutos o app abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Créditos

Visual e ideias inspirados em [ZYX](https://github.com/henrywizzrd/zyx) (MIT) e [Echo Music](https://github.com/EchoMusicApp/Echo-Music).
Este projeto é uma recriação independente para a web e não usa código desses repositórios.

## Licença

MIT. Veja o arquivo `LICENSE`.
