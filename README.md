# Moriya Hero Setlist

Página estática para o GitHub Pages que reúne as setlists da **Moriya Music Stations**, créditos do projeto, temas de cores e um mini player de músicas.

Não há build, framework ou dependências: tudo fica em `index.html` (CSS e JS inline) e em arquivos JSON.

## Funcionalidades

- **Setlists à esquerda** com scroll próprio, cards recolhidos por padrão, botão de expandir/recolher individual e "Expandir tudo / Recolher tudo".
- **Créditos à direita** com scroll próprio, divididos em labels: Criadores, Participantes e Criadores e Origem de Setlist.
- **Tela de carregamento/entrada** com emoji no topo (placeholder para a logo), escolha de tema e botão **Entrar**. O clique em "Entrar" é o gesto que libera o autoplay do navegador.
- **Temas de cores** definidos em `temas.json`: **Vermelho — Atual** e **Azul — Alternativo**, cada um com sua paleta e seu fundo (`BC.png` / `BC-Blue.png`).
- **Mini iPod** flutuante no canto inferior esquerdo: toca músicas de `musicas.json`, sorteia uma faixa ao carregar a página, tenta iniciar automaticamente após entrar, tem play/pause, anterior/próxima com loop nas pontas, barra de progresso clicável, volume padrão de **25%** e botão de mudo.
- **Botões circulares** ao lado do painel de setlists: Clone Hero (`images/Ch.png` → site oficial) e Highway (`images/Highway.png` → release de download).
- **Botão flutuante "Em desenvolvimento"** no canto inferior direito, que abre um popover com o roadmap.
- Layout responsivo (desktop, tablet e celular).
- Cache-busting nos JSON (`?v=timestamp` + `no-store`) para evitar versões antigas no GitHub Pages.

## Estrutura

| Caminho | Função |
|---|---|
| `index.html` | Página única com HTML, CSS e JavaScript |
| `eventos.json` | Índice com os arquivos de setlist exibidos (na ordem em que aparecem) |
| `setlist/` | Arquivos de setlist (`Setlist-parte-1.json` até `Setlist-parte-5.json`, `Setlist-GTAVI.json`) |
| `creditos/criadores.json` | Créditos — label **Criadores** |
| `creditos/participantes.json` | Créditos — label **Participantes** |
| `creditos/setlist.json` | Créditos — label **Criadores e Origem de Setlist** |
| `musicas.json` | Playlist do mini iPod |
| `musicas/` | Arquivos de áudio (`.ogg`, `.opus`, etc.) usados pelo mini iPod |
| `temas.json` | Temas de cores e fundos (Vermelho / Azul) |
| `backgrounds.json` | Fallback antigo de fundos; usado se `temas.json` falhar |
| `images/` | Fotos dos créditos, fundos (`BC.png`, `BC-Blue.png`) e logos (`Ch.png`, `Highway.png`) |

As pastas `.vscode/` e `.github/` são apenas configurações de ferramentas e não fazem parte do funcionamento do site.

## Setlists

O `eventos.json` **não contém músicas**: ele só lista os caminhos dos arquivos. Exemplo atual:

```json
[
    "setlist/Setlist-parte-5.json",
    "setlist/Setlist-parte-4.json",
    "setlist/Setlist-parte-3.json",
    "setlist/Setlist-parte-2.json",
    "setlist/Setlist-parte-1.json",
    "setlist/Setlist-GTAVI.json"
]
```

Cada arquivo é uma lista com um objeto de setlist:

```json
[
    {
        "nome": "Moriya Music Stations - Parte 5 (Saaborr muisca)",
        "dataInicio": "",
        "dataFim": "",
        "linkDownload": "https://github.com/JJMAGame/Moriya-Music-Stations/releases/tag/setlistmms5",
        "mapas": [
            {
                "nome": "Artista - Música",
                "base": 3,
                "dificuldade": "1,2,3,4"
            }
        ],
        "videoId": "",
        "rainbow": true
    }
]
```

### Campos

- **nome** — título da setlist, sempre visível mesmo com o card recolhido.
- **dataInicio / dataFim** — opcionais; se preenchidos com datas válidas, mostram o status (AO VIVO / EM BREVE / ENCERRADO). Vazios = sem selo de status.
- **linkDownload** — URL do `.zip`/release; se vazio, o botão de download não aparece.
- **mapas** — músicas da setlist:
  - **nome** — `Artista - Música`;
  - **base** — nível de 1 a 99 (define a cor do selo "Nível X"); se ausente, assume 1;
  - **dificuldade** — `"1,2,3,4"` para Fácil/Médio/Difícil/Expert, ou apenas `"4"` para só Expert.
- **videoId** — ID de vídeo do YouTube (opcional; incorpora um player).
- **rainbow** — `true` deixa o título da setlist com o efeito arco-íris.

Cada card mostra a contagem de músicas, o botão de download (quando houver) e o botão de expandir/recolher. O contador do topo soma todas as setlists e músicas carregadas.

### Adicionar uma nova setlist

1. Copie um arquivo de `setlist/` (ex.: `Setlist-parte-5.json`) para o novo nome.
2. Altere `nome`, `linkDownload`, `mapas` etc.
3. Acrescente o caminho em `eventos.json`.
4. Suba os arquivos e force a atualização com **Ctrl + Shift + R**.

Se um arquivo listado não existir ou tiver JSON inválido, a página mostra um aviso vermelho só naquele item e continua exibindo os outros.

## Créditos

Os créditos ficam no painel à direita, com scroll próprio. Cada arquivo vira uma label, na ordem definida no JavaScript (`FONTES_CREDITOS`):

- `creditos/criadores.json` → **Criadores**
- `creditos/participantes.json` → **Participantes**
- `creditos/setlist.json` → **Criadores e Origem de Setlist**

Cada arquivo é uma lista de pessoas:

```json
[
    {
        "foto": "images/nome.png",
        "nome": "Nome da pessoa",
        "descricao": "O que fez",
        "link": "https://link.da.pessoa"
    }
]
```

- **foto** — caminho relativo (ex.: `images/Joao.png`) ou URL http(s). Se a imagem faltar, aparece um avatar com a inicial do nome.
- **nome** — nome exibido.
- **descricao** — texto opcional.
- **link** — URL opcional (também aceita `href` ou `Link`). Vazio ou `#` = sem link clicável.

Os campos também funcionam com as grafias `Foto`, `Nome`, `Descrição`, `Link` e `imagem`. Um arquivo com erro mostra um aviso somente na sua label.

## Mini iPod (músicas)

O player usa `musicas.json`:

```json
[
    { "titulo": "Porter Robinson - Look at the Sky", "arquivo": "musicas/Look at the Sky.opus" },
    { "titulo": "Minecraft - pigstep (Silvagunner)", "arquivo": "musicas/pigsi.ogg" }
]
```

Também aceita apenas os caminhos (o título é extraído do nome do arquivo):

```json
[
    "musicas/minha-musica.ogg",
    "musicas/outra.ogg"
]
```

### Comportamento

- Ao carregar a página, escolhe uma música **aleatória** da playlist.
- O autoplay é tentado depois do clique em **Entrar**; se o navegador bloquear, aparece "Toque para tocar" e o primeiro clique fora do iPod inicia a reprodução.
- **⏮ anterior** e **⏭ próxima** seguem a ordem da playlist e fazem **loop**: na última volta para a primeira, e na primeira volta para a última. Ao terminar uma faixa, avança sozinho.
- **Barra de progresso** clicável/arrastável para buscar um ponto da música.
- **Volume padrão de 25%** (`VOLUME_PADRAO = 0.25` no `index.html`). O controle tem slider e botão de mudo (🔊/🔉/🔇), que guarda o volume anterior.
- O volume é mantido ao trocar de faixa.

Os arquivos de áudio devem suportar o formato usado pelo navegador (`.ogg` funciona em Chrome, Edge e Firefox; `.opus` idem). Na página pública, o GitHub Pages precisa servir os arquivos de áudio na pasta indicada.

### Mini iPod: obs. sobre o volume

No `index.html`, procure:

```js
const VOLUME_PADRAO = 0.25;
```

`0.25` equivale a 25%.

## Tela de carregamento e entrada

Antes de mostrar o site, aparece uma tela de entrada (`.loading-screen`) com:

- um **emoji no topo** como placeholder da logo (atualmente 🎸);
- título "Moriya Hero Setlist";
- texto "Carregando..." + spinner;
- seção **"Escolha o tema"** com as opções de tema;
- botão **Entrar**.

O botão Entrar só é habilitado depois que a playlist e os temas terminam de carregar. Ao clicar em qualquer lugar fora da área de escolha de tema, a tela some com fade e tenta iniciar o mini iPod.

O clique em Entrar é necessário porque navegadores bloqueiam autoplay com som sem interação do usuário.

### Trocar o emoji pela logo

No `index.html`:

```html
<div class="loading-logo" aria-hidden="true">🎸</div>
<!-- Troque o emoji acima pela logo do site quando estiver pronta -->
```

Substitua o emoji por uma imagem, por exemplo:

```html
<img src="images/logo.png" alt="Moriya Hero Setlist">
```

O CSS já está preparado para imagens dentro de `.loading-logo` (72×72, `object-fit: contain`).

## Temas

Os temas ficam em `temas.json`. A estrutura é:

```json
{
    "padrao": "vermelho",
    "temas": [
        {
            "id": "vermelho",
            "nome": "Vermelho",
            "descricao": "Atual",
            "cor": "#e94560",
            "fundos": ["images/BC.png"],
            "cores": {
                "fundo": "#1a0f12",
                "header-bg": "rgba(62, 20, 30, 0.65)",
                "painel": "rgba(62, 20, 30, 0.75)",
                "borda": "rgba(110, 38, 52, 0.8)",
                "destaque": "#e94560"
            }
        },
        {
            "id": "azul",
            "nome": "Azul",
            "descricao": "Alternativo",
            "cor": "#38bdf8",
            "fundos": ["images/BC-Blue.png"],
            "cores": { "...": "..." }
        }
    ]
}
```

- **padrao** — ID do tema inicial quando não há tema salvo no navegador (hoje: `vermelho`).
- **id** — identificador usado no `localStorage` e no atributo `data-tema` da página.
- **nome / descricao** — textos exibidos no botão do tema na tela de entrada.
- **cor** — cor de amostra (bolinha) do botão do tema.
- **fundos** — lista de imagens de fundo do tema. A primeira é usada ao aplicar o tema; se houver mais de uma, elas alternam automaticamente a cada 12 s.
- **cores** — objeto com nomes de variáveis CSS **sem o `--`**. Ex.: `"header-bg"` vira `--header-bg`, `"destaque"` vira `--destaque`. Todos os valores são aplicados em `:root` pelo JavaScript.

O tema escolhido fica salvo no `localStorage` com a chave `temaMoriya`; ao recarregar, ele já vem selecionado. Ainda é possível trocar antes de clicar em Entrar.

### O que o tema controla

As variáveis de `temas.json` controlam:

- fundo da página (`fundo`);
- cabeçalho e painéis (`header-bg`, `painel`, `painel-escuro`, `borda`, `borda-forte`, `borda-suave`);
- cards e itens (`card-bg`, `item-bg`, `mapa-hover`);
- botões, chips e hover (`destaque`, `destaque-escuro`, `destaque-claro`, `destaque-borda`, `chip-bg`, `chip-texto`, `hover-bg`, `glow`, `glow-forte`);
- créditos e avatares (`avatar-borda`, `label-bg`, `label-border`, `label-texto`, `descr`, `link`);
- download, vídeo e mini iPod (`download-*`, `video-bg`, `ipod-screen`, `ipod-screen-border`, `ipod-track`);
- tela de carregamento (`loading-*`).

Os selos de dificuldade mantêm as cores originais (Fácil verde, Médio amarelo, Difícil vermelho, Expert roxo). O botão **"Em desenvolvimento"** e seu popover continuam roxos.

### Adicionar um novo tema

Acrescente um objeto ao array `temas` em `temas.json`:

```json
{
    "id": "verde",
    "nome": "Verde",
    "descricao": "Alternativo",
    "cor": "#4ade80",
    "fundos": ["images/BC-Verde.png"],
    "cores": {
        "fundo": "#06140d",
        "header-bg": "rgba(14, 46, 30, 0.68)",
        "painel": "rgba(14, 46, 30, 0.78)",
        "borda": "rgba(60, 130, 90, 0.8)",
        "destaque": "#4ade80"
    }
}
```

O botão do novo tema aparece automaticamente na tela de entrada. Os valores que não forem definidos nele continuam com o padrão vermelho do CSS.

### Fundo e fallback

- O fundo do site é uma camada fixa (`.site-background`) com 45% de opacidade; para mudar a opacidade procure `opacity: 0.45` no bloco `.site-background` do `index.html`.
- Se `temas.json` não carregar, o site continua no tema vermelho padrão e usa o `backgrounds.json` como fallback.
- O `backgrounds.json` é uma lista de caminhos, por exemplo `["images/BC.png"]`; ele é mantido por compatibilidade.

## Botões circulares

No lado esquerdo do painel de setlists existem dois botões circulares, posicionados de forma absoluta (não empurram o layout):

- **Clone Hero** — imagem `images/Ch.png`, link para `https://clonehero.net/`.
- **Highway** — imagem `images/Highway.png`, link para o release de download (`https://github.com/JJMAGame/Moriya-Music-Stations/releases/tag/M-highways`).

Eles usam `border-radius: 50%` e `object-fit: cover` (sem distorcer a imagem). No desktop ficam empilhados na lateral; em telas menores viram selos no topo do painel, lado a lado. As posições e tamanhos podem ser ajustados no CSS em `.btn-clone-hero`, `.btn-clone-hero.btn-highway` e nas media queries de 1320px e 600px.

## Botão "Em desenvolvimento"

É um botão fixo no canto inferior direito (`#btnDev`). Ao clicar, abre o popover `#devPopover` com o roadmap; clicar fora fecha. As cores roxas foram mantidas propositalmente para diferenciar essa área.

## Responsividade

Principais breakpoints do `index.html`:

- **> 1320px**: duas colunas (setlists à esquerda, créditos à direita); botões Clone Hero/Highway na lateral; créditos com `position: sticky`.
- **≤ 1320px**: botões circulares viram selos no topo do painel.
- **≤ 1024px**: o layout passa para uma coluna; créditos ficam abaixo das setlists; os painéis usam alturas em `vh`/`dvh`. O `body` ganha espaço inferior para o mini iPod não cobrir o conteúdo.
- **≤ 600px**: paddings e fontes menores; o mini iPod ocupa a largura disponível e fica acima do botão "Em desenvolvimento"; selos com 48px.
- **≤ 480px**: itens de música empilham nome e tags; ações do card ocupam a linha.

As alturas usam `dvh` quando suportado, com fallback para `vh`.

## Publicar no GitHub Pages

1. Envie `index.html`, `eventos.json`, `temas.json`, `backgrounds.json`, `musicas.json`, a pasta `setlist/` e a pasta `creditos/`.
2. Envie também a pasta `images/` (fotos, `BC.png`, `BC-Blue.png`, `Ch.png`, `Highway.png`) e a pasta `musicas/` com os áudios.
3. Confira se os caminhos citados nos JSON existem exatamente com o mesmo nome (maiúsculas/minúsculas importam no GitHub Pages).
4. Aguarde a publicação (cerca de 1 minuto) e abra a página forçando a atualização com **Ctrl + Shift + R**.

### Testar localmente

Como o site usa `fetch` para carregar os JSON, abrir o `index.html` direto via `file://` pode ser bloqueado pelo navegador. Use um servidor local, por exemplo:

```bash
python -m http.server 8000
```

E acesse `http://localhost:8000`.

## Cache

Todos os JSON são carregados com `?v=timestamp` e `cache: 'no-store'`, evitando que o GitHub Pages exiba versões antigas. Se ainda aparecer conteúdo desatualizado, use **Ctrl + Shift + R** ou uma aba anônima.
