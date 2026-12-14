# Lunify

Player de música no navegador, com capa da música, temas animados e letras sincronizadas.
Toca as músicas do seu aparelho e vídeos do YouTube (player oficial) na mesma fila.

## Telas

- **Início:** chips de humor (Para treinar, Relax, Energia, Foco, Festa) e um carrossel de destaques grandes no topo. As músicas para ouvir, já prontas: Tocadas recentemente, Suas curtidas, Para você e Em alta na música (com chave), o catálogo embutido (Hits populares e Clássicos do rock e do pop) e todas as Suas músicas do aparelho, com Tocar tudo e Embaralhar.
- **Buscar:** filtra as músicas do aparelho e busca no YouTube. Também aceita link de vídeo ou de playlist.
- **Biblioteca:** Fila, Celular (suas músicas salvas), Curtidas, Listas, Recentes e **Resumo** (reproduções, minutos ouvidos, músicas e artistas mais ouvidos). Em cada música, o botão ⋯ permite tocar a seguir, adicionar à fila, curtir, adicionar a uma lista e remover.
- **Balão do player:** quando há música tocando, um balão flutua em cima do dock, com a capa, o título, o artista, play/pausa, próxima e uma barrinha de progresso. Toque nele para abrir o player em tela cheia.
- **Player (tela cheia):** capa em destaque, barra de tempo, curtir, aleatório, repetir (todas ou uma), volume, velocidade (0,75x a 1,5x) e timer para dormir. Três visualizações: **Música**, **Vídeo** (só para faixas do YouTube) e **Letra**. Para fechar, toque na seta no topo, arraste o topo para baixo ou aperte Esc.
- **Temas e ajustes:** Fumaça (segue as cores da música), Neve, Sakura, Aurora, Chuva, Neon e Estrelado.

## Músicas já prontas (sem colar ID nem link)

O app já vem com um **catálogo embutido** de músicas famosas, que aparece no Início e na busca. Elas tocam dentro do app, pelo player oficial do YouTube, sem chave e sem digitar nada.
- **Conferência automática:** ao abrir, o app confere cada vídeo (a cada 24 horas) e corrige título e artista. Vídeos que não existem mais ou que não podem ser tocados fora do YouTube saem da lista sozinhos.
- **Trocar as músicas:** edite a lista `CATALOGO` no começo do código, no formato `'ID do vídeo|Artista|Título'`. O ID é o trecho depois de `v=` no link do vídeo.
- Se um vídeo não puder ser tocado, o app avisa e pula para o próximo.

## Configurar uma vez (para quem publica o site)

No começo do `index.html`, em `CONFIG`, cole a sua chave da YouTube Data API v3 em `CHAVE_YOUTUBE`. Assim **todo mundo** que abrir o app já vê **Em alta** e **Para você** e pode buscar por nome, sem digitar chave nenhuma.
- **Restrinja a chave:** como o código é público, no Google Cloud vá em Credenciais, abra a chave e em Restrições de aplicativo escolha Sites, colocando o endereço do seu GitHub Pages. Assim ninguém consegue usar a chave em outro lugar.
- **Cota compartilhada:** a cota gratuita (10.000 unidades por dia) é de todos os visitantes juntos. Cada busca por nome custa 100 unidades, ou seja, cerca de 100 buscas por dia no total. Em alta custa 1 unidade e fica guardado por 6 horas em cada navegador. As sugestões Para você são as que mais gastam: com `PARA_VOCE:false` elas ficam desligadas. Se precisar de mais, o Google permite pedir aumento de cota.
- Cada pessoa ainda pode colocar a própria chave no botão **Chave**, que tem prioridade sobre a do código.

## Letras

- **Busca automática:** para cada música, o app procura a letra no [LRCLIB](https://lrclib.net), um serviço aberto de letras. Ele limpa o título (tira "Official Video" e parecidos), separa artista e música quando o título do YouTube vem como "Artista - Música" e confere a duração antes de aceitar.
- **Rolagem sincronizada:** quando a letra é sincronizada, a linha atual fica destacada e a tela rola junto com a música. Tocar numa linha pula para aquele momento. Se você rolar com o dedo, a rolagem automática espera 5 segundos.
- **Sem sincronização:** se só existir letra em texto, ela aparece assim mesmo e a rolagem acompanha o tempo da música de forma aproximada.
- **Trocar letra:** na aba Letra, o botão **Trocar letra** abre uma lista de letras candidatas (com a busca editável) para você escolher a certa. Também dá para remover a letra ou adicionar um arquivo `.lrc`.
- **Memória:** a letra escolhida fica guardada no navegador, então não precisa buscar de novo.
- Um arquivo `.lrc` com o mesmo nome da música (`Artista - Titulo.mp3` e `Artista - Titulo.lrc`) é usado automaticamente.

## Ajustes e extras

Na aba **Temas e ajustes**:
- **Equalizador** (Mais graves, Mais agudos, Voz, Rock, Eletrônica): vale só para as músicas do celular, não para o vídeo do YouTube.
- **Capa do player:** preencher o quadrado ou mostrar a imagem inteira. **Interface compacta:** listas e cartões menores.
- **Backup e restauração:** copia ou baixa um texto com curtidas, listas, recentes, letras escolhidas e ajustes (sem as músicas do celular e sem a sua chave do YouTube) e restaura depois. No app Android, use **Copiar**, porque baixar arquivo não funciona dentro dele.
- **Compartilhar:** no ⋯ de uma música do YouTube, envia o link do vídeo.
- No player, o ⋯ do topo abre as opções da música que está tocando.

## Capas

- **YouTube:** usa a imagem do próprio vídeo.
- **MP3 do aparelho:** lê as etiquetas do arquivo (ID3v2): título, artista, álbum e a capa embutida. Sem etiquetas, usa o nome do arquivo no formato `Artista - Título`. Outros formatos, como M4A e FLAC, e arquivos sem capa mostram um quadrado colorido com a inicial.

## Músicas do celular (ficam salvas no app)

Toque em **Adicionar músicas** (no Início, em Buscar ou na aba **Celular** da Biblioteca) e escolha os arquivos de áudio que você baixou. Nomes no formato `Artista - Título` separam artista e título. Se escolher junto um arquivo `.lrc` de mesmo nome, a letra vem junto.

- **Ficam salvas:** o app guarda uma cópia dos arquivos no armazenamento do próprio navegador (IndexedDB), junto com capa, letra e duração. Da próxima vez que você abrir, as músicas já estão lá, sem adicionar de novo. Curtidas e listas com essas músicas também voltam a tocar sozinhas.
- **Aba Celular (Biblioteca):** lista tudo o que está salvo, mostra o espaço usado e tem **Tocar tudo** e **Remover todas**. No botão ⋯ de cada música há **Remover do aplicativo**. Isso apaga só a cópia do app, nunca o arquivo original do celular.
- **Não sai do aparelho:** nada é enviado para a internet.
- **Limites:** como é uma cópia, cada música ocupa espaço no app além do arquivo original. O navegador decide quanto espaço o site pode usar (costuma ser muito, em gigabytes). Se você limpar os dados do site, as músicas salvas somem. No iPhone, o Safari pode apagar os dados de sites que ficam muito tempo sem uso, a menos que o app seja adicionado à Tela de Início (Compartilhar > Adicionar à Tela de Início). Em navegadores que não permitem salvar (como algumas janelas privadas), as músicas tocam só até fechar a página, e o app avisa.

## YouTube

Usa o player oficial incorporado: os anúncios e as regras do YouTube continuam valendo. Por regra do YouTube, o player não pode ser escondido nem tocar só o áudio. Por isso, no modo **Música** a capa fica em destaque e o player aparece em tamanho reduzido (mínimo de 200 px de altura) logo abaixo. No modo **Vídeo** ele aparece grande, com botão de tela cheia. O vídeo **pausa quando você fecha o player em tela cheia**. Ao tocar numa faixa do YouTube, o player abre sozinho.

- Só funciona em endereço `http` ou `https`. No GitHub Pages funciona direto. No computador, rode `python3 -m http.server 8000` na pasta e abra `http://localhost:8000`.
- **Links:** cole o link de um vídeo ou de uma playlist na tela Buscar.
- **Chave da API:** para buscar por nome e ter as sugestões do Início (veja "Configurar uma vez" acima para deixar isso pronto para todos), crie uma chave da YouTube Data API v3 (gratuita): no Google Cloud Console, crie um projeto, ative a YouTube Data API v3 e crie uma Chave de API. Toque em **Ativar sugestões** no Início (ou em **Chave** em Buscar) e cole. Ela fica salva só no seu navegador. Se quiser, restrinja a chave ao endereço do seu site.
- **Playlists:** com a chave, vêm completas (até 200 músicas) e com títulos. Sem chave, funcionam se forem públicas, e os títulos aparecem aos poucos. Playlists privadas e as automáticas (Mix) não funcionam.

## Sugestões do Início

- **Em alta na música:** a lista oficial de músicas mais populares do seu país, pelo idioma do navegador.
- **Para você:** vídeos de música dos artistas das suas curtidas e recentes, sem repetir o que você já ouviu. É uma sugestão simples, não o algoritmo do YouTube Music.
- **Cota:** as listas ficam guardadas por 6 horas no navegador. Cada atualização usa cerca de 300 das 10.000 unidades gratuitas diárias da chave. O botão **Atualizar sugestões** força uma nova busca.

## Listas, curtidas e recentes

Ficam salvas no navegador. As músicas do YouTube e as do celular (que ficam salvas no app) tocam sempre. A fila atual não é salva.

## Publicar no GitHub Pages

1. Crie um repositório e envie **todos** os arquivos desta pasta: `index.html`, `manifest.webmanifest`, `sw.js`, os três `icon-*.png`, o `README.md` e o `LICENSE`.
2. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Em alguns minutos o app abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Instalar como app no celular (PWA)

O site já é um app instalável, sem loja e sem baixar arquivo:
- **Android (Chrome):** abra o endereço do site, vá na aba **Temas** e toque em **Instalar app** (ou use o menu ⋮ > Instalar app).
- **iPhone/iPad (Safari):** abra o endereço, toque em Compartilhar e escolha **Adicionar à Tela de Início**.

Depois de instalado, ele abre em tela cheia com o ícone na tela inicial, e **abre sem internet**: as músicas salvas no app, as telas e os temas continuam funcionando. O YouTube, as sugestões e as letras novas precisam de internet. No iPhone, instalar também protege as músicas salvas de serem apagadas por falta de uso.

Se você publicar uma versão nova do `index.html`, quem usa o app recebe a atualização na próxima vez que abrir com internet.

## Gerar o app Android (.apk)

Dentro da pasta `apk` está o necessário para gerar um app Android de verdade (`.apk`) pela nuvem gratuita do GitHub, só criando um arquivo no repositório. O app usa o ícone `icon-192.png` do repositório, abre o seu site dentro dele, usa o seletor de arquivos do Android para adicionar músicas e se atualiza junto com o site. O fluxo guarda uma chave de assinatura fixa (`lunify-debug.keystore`) para que as próximas versões do `.apk` possam ser instaladas por cima, sem perder as músicas salvas. Veja o passo a passo em `apk/COMO-GERAR-O-APK.md`.

Para a App Store da Apple é preciso um Mac, uma conta de desenvolvedor paga e um projeto nativo, e a Apple costuma recusar apps que são só um site embrulhado. No iPhone, a instalação pela Tela de Início (acima) é o caminho prático.

## Créditos

Visual e ideias (temas e dock) inspirados em [ZYX](https://github.com/henrywizzrd/zyx) (MIT) e [Echo Music](https://github.com/EchoMusicApp/Echo-Music).
Este projeto é uma recriação independente para a web e não usa código desses repositórios.

## Licença

MIT. Veja o arquivo `LICENSE`.
