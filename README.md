# ROMAN: Guardiã das Estrelas

Jogo arcade educativo criado para a SNCT. Este documento registra as mudanças feitas no projeto durante este chat e explica onde encontrar seus arquivos. O histórico será atualizado a cada nova instrução que resulte em alterações no projeto.

## Como abrir o jogo

No VS Code, abra a pasta `Roman-SNCT` e inicie **Open index.html** em **Run and Debug**. A configuração abre `SNCT/jogo/index.html`.

O jogo também pode ser aberto diretamente por `SNCT/jogo/index.html`. O HTML carrega `style.css` e `game.js` da mesma pasta; os recursos de arte e áudio vêm de `SNCT/assets/`.

## Histórico de alterações

### 1. Separação dos arquivos do jogo

O projeto começou como uma página HTML única. O conteúdo foi separado em:

- `html/index.html`: estrutura da página e elemento canvas do jogo.
- `css/style.css`: estilos da página e do canvas.
- `js/game.js`: lógica, controles, áudio, desenho e animação do jogo.

### 2. Correção da abertura pelo VS Code

O navegador integrado mostrava uma tela em branco porque `.vscode/launch.json` apontava para `html/game.js`, como se o JavaScript fosse uma página HTML. A configuração foi corrigida para abrir `html/index.html`, e os caminhos relativos para CSS e JavaScript foram ajustados.

### 3. Movimento e animações desenhadas no jogo

Foi adicionada uma inclinação suave à nave quando ela sobe ou desce. Também foram experimentados efeitos desenhados diretamente no canvas para o motor, os projéteis e o sol de fundo.

### 4. Primeira folha de sprites

Uma folha de sprites fornecida pelo usuário foi copiada para `assets/sprites/source-sheet.jpg`. O fundo verde foi removido e os elementos foram recortados em arquivos PNG:

- `ship-1.png` a `ship-5.png`: quadros da nave original.
- `shot-single.png`: disparo simples.
- Os quadros do sol e o sprite de disparo múltiplo foram usados temporariamente e depois removidos a pedido do usuário.

### 5. Ajustes no sol e nos disparos

O sol com rosto foi retirado. O sol de fundo voltou ao desenho circular original e depois recebeu uma aparência mais trabalhada, feita no próprio código: halo, raios de corona e detalhes na superfície.

O tiro múltiplo foi restaurado para três direções. Ele usa o sprite do disparo simples com tonalidade azul; o disparo preciso continua usando a versão dourada.

### 6. Otimizações de renderização

Para reduzir trabalho repetido durante o jogo:

- As versões dourada e azul dos projéteis, incluindo o brilho, são preparadas quando o sprite carrega e reutilizadas durante a partida.
- O fundo, a superfície do sol e a granulação da tela são armazenados em canvas auxiliares, em vez de serem reconstruídos a cada quadro.
- A inicialização do áudio foi removida do ciclo de atualização que roda em todos os quadros.

Naquele ponto do histórico, ainda não havia limitador de FPS nem opções gráficas; ambos foram adicionados na versão 3.0, descrita abaixo.

### 7. Nave própria para o P2

Uma segunda folha de sprites foi fornecida pelo usuário e preservada em `assets/sprites/p2-sheet.jpg`. Seus quatro quadros da nave com motor foram recortados, tiveram o fundo removido e foram salvos como `ship-p2-1.png` a `ship-p2-4.png`.

O segundo jogador usa essa nave turquesa animada tanto no co-op quanto no versus. A nave do P1 continua usando `ship-1.png` a `ship-5.png`.

### 8. Versão 3.0: menus, pausa e configurações

O fluxo de entrada foi reorganizado em três telas: abertura com o título e a instrução para iniciar, menu principal com Jogar/Codex/Configurações/Sair e seleção de modo (Solo, Co-op ou Versus). Os botões podem ser usados com mouse, toque ou teclado/controle.

Na revisão visual, os menus passaram a usar a identidade espacial do jogo, com a Aberração, cores de nebulosa e painéis translúcidos. A referência do Minecraft ficou restrita à navegação simples por opções; os botões deixaram de usar o estilo de blocos. O layout e o canvas agora se ajustam ao espaço disponível da janela.

Durante a partida, `Esc` abre e fecha a pausa. Ela mostra o título, as vidas de cada jogador e uma nova carta estelar a cada pausa. O menu permite retomar, reiniciar a missão, abrir as configurações ou voltar ao menu principal. Reiniciar começa novamente pelo primeiro boss, restaura cada jogador para 5 vidas e reinicia o progresso da campanha.

As configurações incluem volume de 0 a 100, qualidade gráfica Alta/Econômica e limite de 30, 60, 120, 144, 165 FPS ou sem limite. O limite escolhido depende do que o navegador e a tela conseguem apresentar; selecionar 165 FPS não aumenta a taxa física de atualização de um monitor mais lento. A qualidade Econômica reduz alguns detalhes visuais e partículas.

#### Acesso secreto (somente documentação)

Com a partida pausada, pressione `H` para abrir o painel secreto. Ele não abre durante a partida ativa nem nos menus. Nele é possível ativar God Mode (vida infinita e dano muito alto), vida infinita separadamente e multiplicadores de dano de 1x, 2x, 4x, 8x ou 16x. Essas opções permanecem ao reiniciar a mesma fase e voltam ao padrão quando uma nova partida/fase é iniciada.

## Estrutura atual

```text
SNCT/
├── .vscode/
│   └── launch.json
├── assets/
├── jogo/
│   ├── game.js
│   ├── index.html
│   └── style.css
└── README.md
```

O código ativo está em `jogo/`; os registros históricos abaixo preservam os caminhos usados nas etapas anteriores.

### 9. Versão 4.0: campanha, bosses e Foco Final

A campanha passou a ter três bosses, com menos vida que o boss antigo, ajuste de ritmo, quatro vidas iniciais e recuperação de vida entre encontros. A contagem de tempo é mantida durante a campanha. A primeira implementação colocou o minigame **Foco Final** em uma tela própria e organizou os bosses como Aberração, Guardião dos Pilares e Espectro Carmesim; a revisão da seção 10 substitui esse fluxo e a ordem final dos encontros.

As três imagens anexadas foram identificadas com páginas oficiais da NASA/Hubble. A imagem dos Pilares da Criação é M16; as outras duas são **composições diferentes da mesma estrela, AG Carinae**: uma mostra a casca em vermelho e a outra combina dados de vários filtros em cores. Elas permanecem associadas ao mesmo objeto nas recompensas, sem serem apresentadas como dois objetos distintos.

Os arquivos da pasta `assets/rewards` são as cópias anexadas pelo usuário. As páginas oficiais e créditos das imagens são:

- **Pilares da Criação, M16** — NASA, ESA e Hubble Heritage Team (STScI/AURA). [Página oficial e descrição](https://science.nasa.gov/asset/hubble/2014-hubble-wfc3uvis-image-of-m16-cropped/).
- **AG Carinae, casca avermelhada** — NASA, ESA e STScI. [Página oficial e descrição](https://science.nasa.gov/image-detail/ag-carinae-2/).
- **AG Carinae, composição colorida** — NASA, ESA e STScI. A composição atribui cores a exposições de vários filtros do Hubble. [Página oficial e informação sobre as cores](https://science.nasa.gov/asset/hubble/ag-carinae/).

Para este projeto educativo, as imagens são apresentadas com seus créditos e contexto, sem logotipos ou alegação de endosso da NASA. As diretrizes da agência dizem que seu conteúdo é geralmente reutilizável para fins educativos e informativos, mas material de terceiros pode ter restrições próprias; verifique a página de origem antes de redistribuir as imagens fora desse contexto. [Diretrizes de uso de imagens e mídia da NASA](https://www.nasa.gov/nasa-brand-center/images-and-media/).

### 10. Refinamento do pedido da versão 4.0: chefes, captura integrada e referências

A Aberração foi redesenhada no próprio canvas como uma entidade espectral brilhante, com corpo translúcido, olhos luminosos e rastros de energia, aproximando a silhueta da referência enviada sem reutilizar personagens ou arte de outro jogo. O segundo boss é o Espectro Carmesim, e **os Pilares da Criação agora são o terceiro e último boss** da campanha.

A imagem local dos Pilares da Criação também aparece no menu principal, identificada como boss final. As outras duas recompensas continuam sendo imagens de AG Carinae, então a campanha agora mostra os Pilares no menu e reserva a fotografia correspondente para a vitória final.

O Foco Final deixou de trocar a cena do jogo. Quando a vida do boss acaba, a arena continua visível e a captura aparece como uma sobreposição compacta no HUD. O jogador acompanha uma estrela-alvo dentro de uma faixa vertical verde. A faixa sofre gravidade e cada toque em **Espaço** dá um impulso para cima; a captura avança enquanto a estrela permanece dentro dela. O progresso e o tempo aparecem ao lado, e o setor de luz parte da frente da nave em direção ao boss, aumentando de brilho e largura conforme a captura se aproxima do fim. Se o tempo de 18 segundos acabar, o foco é concluído automaticamente para não bloquear a campanha.

Ao completar a captura, um breve clarão e um som sintético de obturador marcam a foto. A imagem, o nome do objeto, o contexto científico e os créditos aparecem em um cartão sobre a arena; Enter avança antes do limite automático de leitura. No controle por toque, um toque na tela também impulsiona a faixa.

A faixa móvel e a meta de manter o alvo dentro dela foram adaptadas da mecânica de pesca descrita na [wiki de Stardew Valley](https://stardewvalleywiki.com/Fishing). A implementação usa arte própria do jogo e substitui o controle contínuo por impulsos curtos de Espaço, com gravidade, para combinar com o pedido e com o tema do satélite.

As fontes oficiais e créditos das três imagens permanecem registrados na seção anterior. A imagem dos Pilares é exibida tanto no menu quanto na recompensa final; as duas composições de AG Carinae aparecem nas recompensas dos dois primeiros bosses.

As descrições da Aberração e do impulso breve em Espaço acima registram a etapa anterior do desenvolvimento. As substituições atuais estão logo abaixo.

### 11. Revisão dos bosses e do controle de Foco Final

A pedido do usuário, a Aberração foi removida da campanha e da arte dos menus. O primeiro boss agora representa AG Carinae em sua casca avermelhada; a imagem correspondente compõe seu núcleo, cercada por nuvens de gás vermelhas desenhadas no jogo. O antigo Espectro Carmesim também foi redesenhado para se aproximar da composição colorida de AG Carinae, com a imagem correspondente como núcleo e nebulosa azul e vermelha ao redor da estrela; seu nome no jogo agora é **AG CARINAE · NEBULOSA COLORIDA**. Os Pilares da Criação seguem como boss final.

O controle da faixa foi alterado para aceleração contínua, conforme o funcionamento da pesca de Stardew Valley: segurar Espaço acelera a faixa para cima; soltar deixa a gravidade acelerá-la para baixo. A faixa conserva o impulso e demora um pouco para inverter a direção. Ao tocar o limite inferior, ela rebate. O jogador mantém o alvo dentro da faixa verde enquanto o medidor de captura enche. [Referência das regras da faixa e do medidor](https://wiki.stardewvalley.net/Fishing).

## Próximas etapas previstas

O usuário planeja aprofundar co-op e versus, facilitar o uso de controles e fazer uma etapa final de polimento.

### 12. Polimento visual e revisão da pausa

O boss continua sendo desenhado nas cenas de introdução, preparação, combate e pausa, junto com os objetos da arena. A imagem de recompensa dos Pilares da Criação foi removida da abertura e do menu principal; esses espaços agora usam apenas um emblema astronômico abstrato, sem antecipar a arte do boss final.

O menu de pausa ganhou uma faixa própria para o título, painel reposicionado e colunas separadas para as ações, vidas e cartas estelares. A camada de escurecimento e o painel ficaram mais translúcidos para preservar a leitura da arena e do boss ao fundo. As quatro ações existentes — retomar, reiniciar fase, configurações e menu principal — permanecem disponíveis.

A seleção dos botões agora recebe uma pulsação suave de brilho e contorno, sem aumentar sua área ou cobrir opções vizinhas. Navegar e clicar também dá uma resposta sonora curta, respeitando o volume configurado. Impactos e eventos de combate continuam usando os efeitos já existentes. O canvas mantém a escala responsiva do projeto.

Para conferir, abra `html/index.html` diretamente ou use a configuração **Open index.html** no VS Code. Inicie uma campanha, avance até uma arena e pressione `Esc` para pausar; a arena escurecida e o boss devem continuar visíveis atrás do menu.

### 13. Estilização consistente dos menus

Esta etapa refinou somente a apresentação visual das telas de menu. O título da pausa agora ocupa uma área acima do painel, com separação clara do estado “Pausado”. Painéis receberam contorno interno e detalhes espaciais discretos; as informações do Codex e os grupos de limite de FPS ganharam divisões visuais; a pausa mantém colunas distintas para ações e informações.

O destaque de foco também diferencia teclado e ponteiro sem ampliar os botões: o teclado usa contorno interno tracejado e o ponteiro usa uma faixa luminosa lateral com realce superior. O brilho selecionado continua lento e suave. A abertura e o menu principal permanecem sem imagens do boss final. Mecânicas, textos, controles, navegação e opções dos menus foram preservados.

Para conferir, abra `html/index.html` ou use **Open index.html** no VS Code. Visite o menu principal, seleção de modo e dificuldade, configurações e Codex; durante uma partida, pressione `Esc` para revisar a composição da pausa.

### 14. Alinhamento do telescópio e vida dos bosses no co-op

Durante o Foco Final, cada telescópio agora gira para acompanhar o rumo do próprio feixe de captura até o boss. Fora dessa etapa, sua orientação continua respondendo à inclinação vertical do movimento como antes.

No co-op, a vida dos bosses recebe um multiplicador de **1,8×** para compensar os dois jogadores atacando juntos. A vida no solo e no modo Versus permanece inalterada; a escala de dificuldade existente continua sendo aplicada normalmente.

### 15. Compatibilidade com controles

Foi adicionado suporte pela Gamepad API para dois controles simultâneos. O perfil padrão mantém **RT** para disparo, **B** para super, analógico esquerdo e direcional para movimento, **X** para alternar o telescópio, **A** para confirmar, **Start** para pausar/retomar e **View/Back** para voltar. Os nomes de botões na tela se adaptam ao padrão Xbox, PlayStation ou Nintendo quando o navegador informa o tipo do controle.

Em **Configurações → Controle**, escolha Player 1 ou Player 2 e selecione uma ação para remapeá-la: direções do direcional, disparo, super, troca do telescópio, confirmar, pausar e voltar. A movimentação pelo analógico esquerdo continua disponível. Os mapeamentos são salvos localmente no navegador; o botão **Padrões** restaura o perfil de fábrica do jogador selecionado. Durante a remapagem, pressione o botão desejado no controle selecionado; `Esc` cancela. As instruções in-game alternam conforme o último dispositivo usado — teclado, controle ou toque — inclusive no avanço após a captura de cada boss.

No menu de pausa, as quatro opções agora formam uma grade 2×2: esquerda/direita troca de coluna e cima/baixo troca de linha. Nas outras telas, o foco acompanha a posição das opções e permite navegar horizontalmente pelas grades e verticalmente entre as linhas. O menu principal mantém sua navegação vertical original. Conecte os controles antes ou durante a partida; o jogo exibe o estado detectado na aba de controle.

### 16. Revisão final do espaçamento visual dos menus

Na revisão de estilização, o título de Configurações foi reposicionado para ficar claramente dentro do painel, sem tocar no contorno superior. O título da pausa já estava separado do painel e das opções e foi mantido nessa composição.

A imagem enviada mostrava um segundo problema de espaçamento no painel Foco Final: o percentual da captura ficava encostado na instrução de controle. A área inferior foi reorganizada com um separador e mais respiro entre percentual, instruções e cronômetro; o tamanho da instrução se ajusta ao texto do dispositivo ativo. Essa mudança é apenas visual e não altera a física, a entrada ou o progresso do minigame.

### 17. Reinício completo da missão pela pausa

A ação **Reiniciar fase** do menu de pausa agora reinicia a campanha desde o início. O caminho do botão (`pause:restart`) chama `restartStage()`, que recria a partida no modo e dificuldade atuais, coloca cada jogador em 5 vidas e retorna à introdução do primeiro boss. O reinício também limpa o progresso da rodada, as cartas coletadas e os cheats temporários, como em uma nova missão. Pressione a tecla ou botão de confirmação para sair da introdução e começar a luta.

### 18. Três trilhas de música

A música sintetizada anterior foi removida. Os efeitos sonoros continuam usando Web Audio e a configuração atual de volume controla tanto os efeitos quanto as faixas.

Coloque os arquivos em assets/audio/ com estes nomes:

- menu.mp3: música de menu, desde Música de menu.mpeg (o arquivo é áudio MPEG Layer III/MP3; foi copiado sem recodificação e recebeu a extensão adequada).
- normal.mp3: música das partidas na dificuldade Normal, desde Musica modo Normal.mp3.
- especialista.m4a: música das partidas na dificuldade Especialista, desde Música modo Especialista.mp4 (o arquivo é áudio AAC em contêiner M4A; foi copiado sem recodificação).

A trilha de menu acompanha abertura, navegação dos menus e telas de resultado. Ao iniciar uma partida, a dificuldade selecionada escolhe a faixa correspondente. Essa música continua durante as fases, a pausa, as configurações abertas durante a pausa e o painel secreto de cheats. A passagem entre bosses não reinicia a faixa. Reiniciar fase volta ao início da missão e reinicia a faixa atual desde o começo. Ao voltar aos menus, a faixa de menu retoma sua reprodução.

Para respeitar a política de reprodução automática do navegador, a música começa após a primeira interação do jogador com teclado, controle, mouse ou toque.

### 19. Recompensas manuais e Codex em abas

Ao concluir o Foco Final, a recompensa agora aparece em uma janela grande e centralizada com a fotografia, o nome, a descrição e os créditos do boss daquela fase. A tela fica parada e não avança por temporizador: Enter, o botão de confirmação do controle ou um toque do jogador escolhem quando continuar. O botão visível também aceita clique/toque. O tamanho da janela e a área da imagem usam proporções do canvas; imagens são ajustadas sem distorção e os textos são quebrados em linhas para evitar cortes.

O Codex foi dividido em 11 registros navegáveis: Nancy Grace Roman, Hubble, telescópio Roman, duas composições de AG Carinae, Pilares da Criação, coronógrafo, microlentes gravitacionais, energia escura, exoplanetas e luz estelar. Abas, pontos de página e o botão Voltar aceitam clique/toque e a navegação direcional já usada pelo jogo. Escape continua voltando ao menu.

As imagens locais de Nancy, Hubble e telescópio Roman vieram de SpaceTheory/ProjetoSnct e foram copiadas para assets/codex/. Os registros de AG Carinae e dos Pilares reutilizam as imagens de recompensa já existentes em assets/rewards/. Os temas científicos sem imagem correspondente permanecem somente com texto; nenhuma imagem foi buscada na internet.

Para conferir, abra html/index.html, inicie uma partida e conclua a captura de um boss. A recompensa deve permanecer aberta até uma confirmação manual. No menu principal, abra Codex e percorra as abas com as setas/controle, os pontos, clique ou toque.

### 20. Elementos visuais de controle na introdução, configurações e pausa

A introdução da missão foi reorganizada em um briefing com título do boss, retrato local de Nancy Grace Roman, descrição principal, objetivo complementar e comandos do dispositivo ativo. Quando um controle está em uso, a tela mostra a ilustração do controle e os nomes detectados para a família correspondente; teclado e toque recebem ilustrações próprias. Os comandos de P1, P2 e Versus continuam usando as mesmas funções e textos do jogo.

A aba **Configurações → Controle** agora separa o desenho do controle dos grupos de remapeamento. Movimento e ações da missão têm áreas próprias; cada botão diferencia o estado normal, selecionado e aguardando entrada. A arte com letras A/B/X/Y e os ícones de face aparecem apenas quando a detecção é Xbox. PlayStation, Switch e controles genéricos usam uma ilustração neutra sem símbolos de marca e continuam exibindo os nomes fornecidos pela identificação atual do jogo. A ordem e os identificadores usados pelo remapeamento foram mantidos.

A pausa conserva as quatro opções, as vidas e as cartas estelares. O título, as ações, as informações da partida e o guia do dispositivo agora têm áreas alinhadas, com uma ilustração que acompanha teclado, toque ou controle detectado. Os avisos de navegação continuam indicando apenas comandos já existentes. O acesso secreto aos cheats não foi divulgado na interface.

A folha Gemini_Generated_Image_o01ym6o01ym6o01y.jpg foi recortada em PNGs com transparência, removendo o quadriculado do JPEG. Os arquivos criados em assets/sprites/ são control-pad.png, control-dpad.png, control-a.png, control-b.png, control-x.png, control-y.png, control-frame.png e control-frame-focus.png. A captura Downloads/layout foi usada apenas como guia de composição.

Arquivos alterados: js/game.js, os oito recortes em assets/sprites/ e este README. Para conferir, abra html/index.html ou a configuração Open index.html do VS Code. Inicie uma campanha para ver o briefing; em Configurações → Controle, veja a ilustração e remapeie uma ação; durante uma fase, pressione Esc para conferir a pausa.

### 21. Espaçamento da aba de controle

Após a captura do usuário, os títulos “MOVIMENTO” e “AÇÕES DA MISSÃO” foram reposicionados para não invadir as abas Player 1/Player 2 nem encostar nas linhas de remapeamento. A grade foi deslocada para baixo, preservando o espaçamento entre os botões, e a instrução de remapeamento foi reposicionada acima das ações Padrões e Voltar. Nenhum controle, ação ou regra de remapeamento foi alterado.

### 22. Separação do briefing, Foco Final à esquerda e HUD por jogador

A foto de Nancy agora termina antes da faixa de comandos do briefing. Os comandos ficam em uma coluna própria, separados da foto e do relatório. Movimento mostra as setas direcionais e, conforme o dispositivo ativo, WASD, toque ou analógico; disparo, troca de telescópio e super continuam exibindo os nomes/símbolos já detectados para o controle conectado.

Na aba de controle, os cabeçalhos dos grupos foram afastados das abas de jogador e das linhas de remapeamento. As quatro direções continuam identificadas por setas, e cada ação mantém seu comando atribuído e os estados de seleção/espera.

O painel Foco Final foi movido para a esquerda, sem mudar coordenadas da faixa, progresso, tempo ou entrada. Enquanto ele está ativo, os cartões dos jogadores ficam no alto ao lado do painel, deixando o feixe e o alvo visíveis. A HUD agora agrupa P1 e P2 em cartões identificados, relacionando vidas, pontos e multiplicador, telescópio, super, bônus ativos e estado do dispositivo conectado. Nenhuma regra de jogo foi alterada.

### 23. Identificação visual de P1 e P2 durante a partida

Cada nave ativa agora recebe um pequeno marcador estável com o rótulo explícito “P1” ou “P2”. O contorno e o texto usam a cor já associada ao jogador, e o cartão correspondente da HUD recebe o mesmo contorno, relacionando visualmente nave, vidas, pontuação, telescópio e demais dados. O contraste escuro do marcador mantém a leitura sobre o fundo espacial; a posição se ajusta perto das bordas da tela para permanecer visível sem cintilar.

P1 aparece também em partidas solo; P2 só recebe marcador quando existe um segundo jogador ativo na partida, e o marcador acompanha a nave enquanto ela está visível. Durante o Foco Final, a posição do rótulo evita as barras do minigame e o painel fica mais translúcido para preservar a leitura do jogo ao fundo. Nenhuma regra, controle, pontuação ou vida foi alterada.

Para conferir, abra `html/index.html`, escolha **Jogar → Cooperativo** e inicie uma fase. Mova as duas naves: P1 deve manter seu rótulo laranja e P2 o rótulo verde-água, cada um acompanhado pelo cartão da mesma cor na HUD. Entre no Foco Final para conferir os rótulos junto às barras e ao feixe.
### 24. Integração no clone do GitHub, entrada mobile e imagens do Codex

Esta atualização foi integrada ao código mais recente de `Roman-SNCT/SNCT`, sem substituir a versão por uma cópia antiga. As configurações `Open index.html` da raiz do repositório e da pasta `SNCT` agora abrem `SNCT/html/index.html` neste clone do GitHub, em vez de abrir o projeto antigo no OneDrive.

A primeira entrada identifica teclado/mouse, toque ou controle por jogador. No celular, os botões de toque usam os sprites recortados em `assets/sprites/mobile/`, com estados normal e pressionado para movimento, disparo, super, troca de telescópio, confirmação, pausa e voltar. O painel é mostrado após interação por toque e não alterna por movimento do dedo. Em aparelho móvel, Co-op e Versus pedem dois controles físicos; as opções ficam desativadas e explicadas quando não há dois controles conectados. Se controles forem desconectados durante a partida, ela pausa e só permite retomar após reconectar; o jogador também pode voltar ao menu.

O painel Foco Final permanece à esquerda e ficou mais translúcido para preservar a leitura do feixe e da arena. A física, o progresso, o tempo e os comandos continuam os mesmos.

Cinco registros científicos do Codex receberam imagens locais relevantes. Fontes e créditos: coronógrafo SOHO, ESA/NASA ([NASA](https://science.nasa.gov/image-detail/coronagraph-2/)); microlentes, NASA/STScI/Joyce Kang ([NASA](https://science.nasa.gov/asset/roman/microlensing-infographic/)); energia escura, NASA ([visualizações Roman](https://science.nasa.gov/mission/roman-space-telescope/scientific-visualizations/)); exoplaneta, NASA/ESA/Gregory Bacon (STScI) ([NASA](https://science.nasa.gov/asset/webb/exoplanet-illustration/)); e Terzan 1, NASA/ESA/Judy Schmidt ([NASA](https://science.nasa.gov/image-detail/a-home-for-old-stars/)). As imagens foram salvas em `assets/codex/`; os créditos aparecem na interface e neste documento. Se uma imagem falhar ao carregar, o Codex mantém o texto sem deixar um quadro quebrado.

Para conferir no VS Code, abra a pasta `Roman-SNCT` e execute **Open index.html** em Run and Debug. Também é possível abrir `SNCT/html/index.html` diretamente. No jogo, percorra o Codex; toque na tela inicial e escolha um modo; para Co-op no celular, conecte dois controles antes de iniciar. O Foco Final pode ser conferido após derrotar um boss.
### 25. Ajuste de espaço do painel Foco Final

O painel agora começa próximo ao topo esquerdo, usando a área que antes ficava vazia. Sua largura foi reduzida e as barras de foco/captura foram centralizadas, removendo a grande faixa sem conteúdo à direita. As barras se estendem mais para cima e mantêm a leitura da porcentagem, das instruções e do tempo na parte inferior. A posição interna do foco, a gravidade, a velocidade, o progresso e as condições de sucesso continuam inalterados; somente a representação visual foi ajustada ao painel.
### 26. Troca de telescópio do P2 por acionamento

A troca de telescópio do P2 agora aceita somente a borda de pressionamento (`just pressed`) para as entradas auxiliares Ponto e Numpad decimal, assim como já ocorre com o comando principal do teclado e com o botão de controle. Manter qualquer uma dessas entradas pressionada não repete a troca; é necessário soltar e pressionar de novo. A correção vale para Cooperativo e Versus e não altera a entrada do P1.

### 27. Revisão após o pull e polimento final

O pull recente moveu os três arquivos ativos de `html/`, `css/` e `js/` para `jogo/`. Os caminhos relativos de `jogo/index.html` para o CSS, o JavaScript e `../assets/` estão coerentes. Atualizei as configurações **Open index.html** da raiz e de `SNCT/` para abrir a página ativa em `SNCT/jogo/index.html`, e corrigi o guia de abertura e a árvore atual deste README. Pastas antigas vazias não são mais usadas.

Na revisão dos controles, o super do P2 tinha aliases de teclado que continuavam verdadeiros durante toda a tecla pressionada; se a barra carregasse novamente enquanto a tecla ainda estivesse baixa, poderia disparar outra vez. Os aliases `Enter` e `Shift direito` agora respondem somente ao quadro de início do pressionamento, como os demais controles por borda. A detecção de dispositivo também classifica as teclas de ação do P2 (`M`, `Enter` e `Shift direito`) no próprio jogador durante a partida.

No Foco Final, o pequeno cartão de cada jogador agora identifica o método de entrada associado àquele jogador, em vez de usar o último método global, evitando que a indicação de P1 e P2 se misture. Os rótulos dos botões dos menus reduzem a fonte quando necessário para caber no botão selecionado e no espaço reservado aos indicadores. O canvas respeita margens de segurança de aparelhos móveis/notch e permanece limitado à área útil sem deformar a proporção 16:9.

Verificação: não há script de testes, `package.json` ou Makefile no repositório. A revisão executou a checagem de sintaxe do JavaScript com `node --check`, conferiu referências de assets e caminhos de inicialização, e validou as entradas por borda do P2.


### 28. Publicação integrada Space Theory + ROMAN

O novo index.html da raiz reúne o site Space Theory, o quiz e o jogo ROMAN em uma única página estática. O conteúdo, o CSS e os scripts dessas três partes estão incorporados no HTML; não é necessário publicar os documentos, folhas de estilo ou scripts de origem para a página funcionar. Os arquivos de origem continuam em SpaceTheory/ e SNCT/jogo/ para manutenção.

As imagens do site permanecem em SpaceTheory/. Os sprites, imagens do Codex, recompensas e faixas de áudio continuam em SNCT/assets/, com caminhos relativos ajustados para a localização do HTML raiz. Esses arquivos binários devem ser mantidos junto ao index.html na publicação.

Use o botão **Jogar agora** para abrir o jogo e **Voltar ao Space Theory** para retornar. A partida não é iniciada ao abrir a página; ao ocultar o jogo, o loop e as músicas são pausados, e a mesma cena é retomada ao reabrir. O quiz funciona dentro desta página e pode retornar ao trecho do site de onde foi aberto. Os estilos do jogo são limitados ao seu contêiner para não bloquear a rolagem e os menus do site.

Para testar, abra o index.html da raiz em um navegador moderno ou sirva a pasta com um servidor estático local. No Netlify, publique a raiz do repositório (Roman-SNCT) como diretório de publicação e deixe o comando de build vazio. Não configure uma pasta dist. As fontes Google e o Bootstrap usam CDN; a tipografia tem alternativas locais do sistema e a página inclui estilos/navegação de contingência para quando o Bootstrap não carregar.


### 29. Botão de retorno integrado à área do jogo

Removi a faixa superior externa e as margens/borda que emolduravam o canvas. O jogo agora ocupa a área útil inteira da janela, mantendo a proporção 16:9 e o fundo espacial nas laterais quando a tela não tiver essa proporção. O botão “Voltar ao site” foi movido para dentro da área do jogo, no canto superior direito, com margem segura para telas móveis e foco visível por teclado. Ele continua retornando ao Space Theory sem reiniciar a partida.


### 30. Correções de navegação e HUD mobile

O botão de retorno agora deixa os eventos touch passarem até o clique delegado da navegação; o listener global do jogo não cancela o toque quando ele começa sobre o botão. O alvo mantém área mínima de 48 px, respeita as margens seguras e permanece acima do canvas. O controle de pausa fica abaixo dele para não se sobrepor em telas baixas.

O analógico e os botões de ação foram reposicionados para cima, ampliados e dimensionados pela escala CSS real do canvas, incluindo mudanças de orientação. O rótulo do super fica acima do ícone para separar os comandos. Desenho, centro do stick e hitboxes usam a mesma geometria. O espaço inferior direito permanece livre para a marca d’água do Netlify. Os comandos e as mecânicas permanecem iguais.

Para conferir, abra o index.html da raiz em uma tela touch ou emulação mobile, teste retrato e paisagem, toque nos botões e use **Voltar ao site** durante o jogo. A validação executada inclui sintaxe dos scripts inline e presença dos recursos mobile em SNCT/assets/sprites/mobile/.

### 31. Versão mobile 4.93

O jogo agora oferece um botão de tela cheia em dispositivos touch e janelas estreitas. A ação só ocorre após toque ou clique, usa a API de tela cheia disponível no navegador e informa quando ela não é suportada ou foi bloqueada; em aparelhos que não permitem tela cheia, a interface sugere adicionar o site à tela inicial. O layout usa a altura dinâmica da janela e margens seguras, sem forçar orientação.

Em Configurações → Geral, “Opacidade do HUD mobile” controla a transparência do analógico, dos botões e de seus rótulos. O valor inicial é 50%, fica entre 0% e 100% e é salvo no armazenamento local junto das outras configurações. A arte dos controles foi reduzida cerca de 8% sem mudar centros nem hitboxes, mantendo áreas de toque generosas.

No site, os dois acessos “Jogar” abrem uma escolha entre “Jogar ROMAN” e “Fazer o quiz”. Ambas as opções permanecem na página integrada; ao voltar, o site restaura o ponto de rolagem salvo. O botão de retorno do jogo continua sem recarregar a página e pausa o loop e o áudio enquanto o jogo está oculto.

O Foco Final agora associa o toque ao identificador do dedo que iniciou a subida e limpa o estado em touchend, touchcancel, perda de foco, pausa, ocultação do jogo, tela cheia ou mudança de orientação. Isso evita que o comando de subir fique preso; os parâmetros de gravidade, aceleração, progresso e tempo não mudaram.

O acesso secreto aos cheats em celular é feito com cinco toques distintos sobre o título “PAUSADO” em até 4,2 segundos, enquanto o jogo está pausado. O comando só aparece nesta documentação; não há dica, texto ou indicador novo na interface. A tecla H do computador permanece como estava.

Para conferir, publique a raiz do projeto no Netlify como antes e abra o site num navegador móvel: toque em “Jogar” para escolher jogo ou quiz; no ROMAN, experimente “Tela cheia”; em Configurações → Geral, altere a opacidade e recarregue para confirmar que o valor foi salvo; pause para conferir o comando secreto; no Foco Final, segure e solte o toque de subir, cancele-o e gire a tela para confirmar que a faixa sempre volta a descer ao soltar.


### 32. Ambiente espacial acessível 4.94

O site e o quiz receberam campos discretos de estrelas, nebulosas em deslocamento lento, asteroides em órbitas de passagem e estrelas cadentes ocasionais. Os diagramas orbitais do planeta do quiz e do legado também ganharam movimento suave. Cada seção só anima enquanto está visível; os efeitos pausam quando o site ou o quiz ficam inativos. Em telas menores, há menos elementos decorativos.

Nos menus do ROMAN, asteroides translúcidos passam ao fundo em escalas e ritmos diferentes, com uma estrela cadente rara. Durante a partida, nenhum asteroide decorativo é desenhado: a nave, os projéteis, os asteroides da mecânica, os chefes, o feixe e a HUD continuam distinguíveis. As estrelas de fundo recebem apenas uma variação suave de brilho. O loop e o áudio pausam quando o jogo sai de vista ou quando a aba do navegador fica oculta.

A preferência `prefers-reduced-motion` mantém os campos espaciais estáticos, remove as estrelas cadentes e interrompe os movimentos decorativos. Os efeitos usam CSS e o loop já existente do jogo; não há bibliotecas novas.

Esta atualização visual está na página integrada `index.html` da raiz. O `README.md` registra a versão 4.94. Para conferir, abra essa página por um servidor estático local, role pelo site e observe as seções; use “Jogar” para abrir o quiz e o ROMAN, confira os menus e inicie uma partida. Ative “Reduzir movimento” nas preferências de acessibilidade do sistema para conferir a apresentação estática. No jogo, alterne para outra aba e volte para observar a pausa e retomada do loop.

Correção complementar para mobile: ao iniciar e concluir o Foco Final, os comandos mantidos da batalha são liberados para que o disparo contínuo não fique preso nem interfira na faixa de foco. O botão de pausa aceita um toque separado mesmo enquanto outro dedo controla a faixa. Nos menus do jogo, o campo de estrelas também se desloca devagar, com velocidades diferentes por profundidade; com movimento reduzido, permanece estático.

A abertura do site agora retorna diretamente ao capítulo `#inicio` e usa espaçamento menor no hero, deixando o título e o retrato de Nancy visíveis já na primeira tela. Na página integrada, se a imagem não for encontrada no caminho da pasta `SpaceTheory`, o navegador tenta também o arquivo `Nancy.jpg` na raiz.

O QR Code fornecido foi incluído como acesso rápido no hero da página principal. O arquivo `SpaceTheory/qrcode-space-theory.png` deve permanecer junto ao restante da pasta `SpaceTheory` na publicação.
