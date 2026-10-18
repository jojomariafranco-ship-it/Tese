# Inventário dos scripts do jogo

151 ficheiros `.cs` em `Assets/`. 48 são de pacotes de terceiros (secção J) e não precisam de explicação. Os outros 103 estão agrupados pela parte do jogo a que pertencem, deduzida das cenas onde são usados.

A coluna **"O que me parece"** foi lida do código: nomes, métodos, comentários, dependências. Pode estar errada. Preenche ou diz-me na conversa, para cada um:

- **Autoria**: J (João), D (Daniel), outro, ou partilhado
- **Origem**: original, adaptado de (link/tutorial), ou copiado de (link)
- correções ao que eu escrevi

Cenas do projeto: `TutorialScene`, `MainScene` (castelo, praia, labirinto), `MiniJogoCartas`, `MiniJogoBugs` (inclui a *Prison*?), `MiniJogosRaciocinio` (Symbols, Letters, Synonyms), `Quadros` (Paintings), e três que **não sei se estão no build**: `Escape`, `SecretPassage`, `Teste9DOT`.

---

## A. Núcleo e arquitetura

| Script                                         | Linhas   | Cenas                  | O que me parece                                                                                                                                                                                                                                                                                     | Autoria | Origem    |
| ---------------------------------------------- | -------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | --------- |
| `Scripts&PostProcessing/MiniGame.cs`         | 411      | (classe-base)          | **Classe abstrata de todos os mini-jogos.** Define o ciclo de vida (`InitializeMiniGame`, `OnMiniGameStart`, `OnMiniGameUpdate`, `OnMiniGameEnd`), o temporizador (180 s por omissão), prender/libertar o jogador, o painel de introdução e o de fim. Padrão *Template Method*. | Ambos   | Original  |
| `Scripts/GameDataSender.cs`                  | 126      | todas                  | Singleton persistente. Serializa`{sessionId, gameType, totalTimeSpent, otherData}` em JSON e faz POST para **`unity-metrics-api.onrender.com/metrics`**.                                                                                                                                  | Daniel  | Original  |
| `Scripts/PlayerIDGenerator.cs`               | 16       | Tutorial               | Gera o ID da sessão:`"user" + ddMMyyyyHHmmss + 3 dígitos aleatórios`.                                                                                                                                                                                                                          | Daniel  | Original  |
| `Scripts/SceneTransitionManager.cs`          | 108      | Main                   | Singleton persistente. Carrega cenas e guarda a posição e o estado do jogador (praia já jogada, porta do castelo) entre cenas.                                                                                                                                                                   | Daniel  | Original  |
| `Scripts/DoorManager.cs`                     | 80       | Main                   | Singleton. Regista que portas já foram abertas e associa portas a cenas.                                                                                                                                                                                                                           | Ambos   | Original  |
| `Scripts/GameTimer.cs`                       | 80       | Main, Tutorial         | Singleton. Cronómetro global (tutorial, labirinto).                                                                                                                                                                                                                                                | Daniel  | Original  |
| `Scripts/SoundManager.cs` + `Sound.cs`     | 128 + 11 | Main, Tutorial         | Singleton de áudio: som ambiente e efeitos.`Sound` é a estrutura de dados de cada som.                                                                                                                                                                                                          | Ambos   | Original  |
| `Scripts/ScreenFader.cs`                     | 42       | Main                   | Transições a negro e teletransporte entre zonas.                                                                                                                                                                                                                                                  | João   | Original  |
| `Scripts/ShowInstructions.cs`                | 77       | Main, Tutorial         | Mostra o painel de instruções, bloqueia o jogador e mede quanto tempo o painel esteve aberto.                                                                                                                                                                                                     | Ambos   | Original  |
| `Scripts/HintSystem.cs`                      | 44       | Main                   | Mostra dicas no ecrã.                                                                                                                                                                                                                                                                              | Ambos   | Original  |
| `Scripts/FullscreenWatcher.cs`               | 64       | —                     | Deteta ecrã inteiro e máquinas fracas (< 1500 MB de GPU).**Não encontrei em nenhuma cena.**                                                                                                                                                                                                | -       | -         |
| `Scripts&PostProcessing/Pause.cs`            | 96       | todas as de mini-jogos | Menu de pausa: retomar, definições, voltar ao menu, sair; liga e desliga a bússola e a seta.                                                                                                                                                                                                     | João   | Original  |
| `Scripts&PostProcessing/SettingsMenu.cs`     | 13       | idem                   | Menu de definições.                                                                                                                                                                                                                                                                               | João   | Original  |
| `Scripts&PostProcessing/CompassBar.cs`       | 83       | mini-jogos             | A bússola do topo do ecrã, com o objetivo e a distância.                                                                                                                                                                                                                                         | João   | Original  |
| `Scripts&PostProcessing/arrow_waypoints.cs`  | 42       | mini-jogos             | A seta de navegação alternativa à bússola.                                                                                                                                                                                                                                                      | João   | Original  |
| `Scripts&PostProcessing/UsagesController.cs` | 29       | mini-jogos             | O painel com a lista de teclas/controlos.                                                                                                                                                                                                                                                           | João   | Original  |

## B. Jogador e interação

| Script                                                  | Linhas | Cenas                     | O que me parece                                                                                                      | Autoria | Origem    |
| ------------------------------------------------------- | ------ | ------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------- | --------- |
| `Scripts/Player scripts/InteractableScript.cs`        | 79     | (classe-base)             | **Classe-base dos objetos interativos**, com ação primária, secundária e terciária e o texto de cada uma. | Ambos   | Original  |
| `Scripts/Player scripts/PlayerInteraction.cs`         | 121    | Main, Tutorial            | Deteta o interativo para onde o jogador olha e executa-o com E.                                                      |         | Original  |
| `Scripts/Player scripts/PickupObjects.cs`             | 322    | Main, Tutorial            | Apanhar, rodar, largar e atirar objetos (versão das cenas do Daniel?).                                              | Ambos   | Original  |
| `Scripts&PostProcessing/PickUpScript.cs`              | 214    | mini-jogos                | O mesmo para as cenas dos mini-jogos (versão tua?).                                                                 | João   | Original  |
| `Scripts/Player scripts/PlayerDamageEffects.cs`       | 186    | Main, Tutorial            | Efeitos de dano: pós-processamento, abrandar, respiração, morte.                                                  | Daniel  | Original  |
| `Scripts/Player scripts/PlayerMarker.cs`              | 43     | Main, Tutorial            | Marcador do jogador (no minimapa?).                                                                                  | Daniel  | Original  |
| `Scripts/Player scripts/CamMouseMovement.cs`          | 52     | —                        | Câmara com o rato.**Não encontrei em nenhuma cena** (substituído pelo FirstPersonController?).              | -       | -         |
| `Scripts&PostProcessing/PlayerFootsteps.cs`           | 81     | mini-jogos                | Sons de passos e de salto.                                                                                           | João   | Original  |
| `Scripts&PostProcessing/HighlightOnProximity.cs`      | 150    | Escape, Bugs              | Realça objetos quando o jogador se aproxima.                                                                        | João   | Original  |
| `Scripts/OutlineEffect.cs`                            | 73     | (prefab)                  | Contorno em objetos sob o rato.                                                                                      | Daniel  | Original  |
| `Scripts&PostProcessing/DragObject.cs`                | 65     | —                        | Arrastar objetos com o rato.**Não encontrei em uso.**                                                         | João   | Original  |
| `Scripts/Interactable items/Door.cs`                  | 145    | (prefab)                  | Porta que abre e muda de cena.                                                                                       | João   | Original  |
| `Scripts/Interactable items/DoubleDoor.cs`            | 119    | Main                      | Porta dupla do castelo.                                                                                              | Daniel  | Original  |
| `Scripts/Interactable items/Chair.cs`                 | 78     | Main                      | Sentar numa cadeira.                                                                                                 | Daniel  | Original  |
| `DoorSceneChange.cs`                                  | 72     | Cartas, Bugs, Raciocínio | Porta que leva à cena seguinte.                                                                                     | Daniel  | Original  |
| `Scripts&PostProcessing/DoorSceneChangeRaciocinio.cs` | 69     | Raciocínio               | Variante da anterior para a cena dos três mini-jogos de raciocínio.                                                | Daniel  | Original  |

## C. Mini-jogos (os teus sete)

| Script                                                                      | Linhas  | Cenas                | O que me parece                                                                                                                           | Autoria | Origem                                                   |
| --------------------------------------------------------------------------- | ------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------- | -------------------------------------------------------- |
| `MiniJogoCartas/CardMiniGame.cs`                                          | 196     | Cartas               | **Cards.** Subclasse de `MiniGame`. Níveis, verificação da sequência, envia Levels Completed / Final Level / Correct / Wrong. | João   | Original(mas uma versão alterada dos tutorias de Unity) |
| `MiniJogoCartas/CardSpawner.cs`                                           | 154     | Cartas               | Gera as cartas a partir das texturas em`Resources/SimChines`, mostra-as e esconde-as.                                                   | João   | Original(mas uma versão alterada dos tutorias de Unity) |
| `MiniJogoCartas/Draggable.cs`                                             | 100     | (prefab)             | Arrastar uma carta (interfaces de*drag* da UI).                                                                                         | João   | Original(mas uma versão alterada dos tutorias de Unity) |
| `MiniJogoCartas/DropZone.cs`                                              | 116     | Cartas               | Zona onde se larga a carta; compara a sequência.                                                                                         | João   | Original(mas uma versão alterada dos tutorias de Unity) |
| `MiniJogoBugs/BugsMiniGame.cs`                                            | 559     | Bugs                 | **Computer Bugs.** O maior script teu. Níveis, puzzles, botões, envio de métricas.                                               | João   | Original                                                 |
| `MiniJogoBugs/AddButtons.cs`, `AddSequence.cs`                          | 21 + 20 | Bugs, Escape         | Geram botões e sequências para o Bugs.                                                                                                  | João   | Original                                                 |
| `MiniJogoBugs/BurnRope.cs`                                                | 75      | Bugs                 | Queimar uma corda; usa o Keypad.**Faz parte da Prison?Sim**                                                                         | João   | Original                                                 |
| `MiniGameLockPick.cs`                                                     | 66      | Bugs                 | Subclasse de`MiniGame`: abrir uma fechadura e a porta. **Prison?Não tenho a certeza se este é utilizado**                       | João   | Original                                                 |
| `TimerStartTrigger.cs`                                                    | 22      | Bugs                 | Arranca um cronómetro ao entrar numa zona; ligado ao Keypad.**Prison?**                                                            | João   | Original                                                 |
| `Scripts&PostProcessing/ImagensMiniGame.cs`                               | 276     | Raciocínio          | **Symbols** (símbolos espelhados).                                                                                                 | João   | Original                                                 |
| `LetrasMiniGame.cs` (classe `SequenciaMiniGame`)                        | 288     | Raciocínio          | **Letters.** 9 botões, sequências baralhadas.                                                                                     | João   | Original                                                 |
| `Scripts&PostProcessing/SequenciasDataSO.cs`                              | 9       | (dados)              | ScriptableObject com as sequências do Letters.                                                                                           | João   | Original                                                 |
| `SinonimosMiniGame.cs`                                                    | 213     | Raciocínio          | **Synonyms.** Carrega as palavras de ScriptableObjects.                                                                             | João   | Original                                                 |
| `Scripts&PostProcessing/SinonimoData.cs`                                  | 9       | (dados)              | ScriptableObject de cada par de sinónimos.                                                                                               | João   | Original                                                 |
| `QuadrosMiniGame.cs`                                                      | 204     | Quadros              | **Paintings**, a parte final: 16 botões, escolher os quadros vistos.                                                               | João   | Original                                                 |
| `Quadro.cs`                                                               | 135     | (prefab)             | Cada quadro no castelo: deteta quando o jogador olha para ele e regista-o.                                                                | João   | Original                                                 |
| `Scripts&PostProcessing/QuadrosManager.cs`                                | 68      | todas as tuas + Main | Singleton persistente. Guarda que quadros foram vistos ao longo da sessão.                                                               | João   | Original                                                 |
| `Scripts&PostProcessing/Pintura.cs`                                       | 15      | (dados)              | ScriptableObject de cada pintura.                                                                                                         | João   | Original                                                 |
| `CastlePaintings.cs`                                                      | 45      | Main                 | Gatilho dos quadros no castelo.                                                                                                           | João   | Original                                                 |
| `AbrirPainel.cs`, `ExitGame.cs`, `FecharJogo.cs`, `FadeAwayHint.cs` | 14–67  | Quadros              | Painel final, sair do jogo, dica que desaparece com inatividade.                                                                          | João   | Original                                                 |
| `Animations/TriggerWallController.cs`                                     | 101     | Raciocínio, 9DOT    | Parede que se move, com tremor de câmara.9DOT apesar de ser algo pensado , nunca foi utilizado.                                          | João   | Original                                                 |

## D. Tutorial

| Script                                                                                         | Linhas       | Cenas          | O que me parece                                                            | Autoria | Origem |
| ---------------------------------------------------------------------------------------------- | ------------ | -------------- | -------------------------------------------------------------------------- | ------- | ------ |
| `Tutorial/TutorialManager.cs`                                                                | 197          | Tutorial       | Máquina de estados do tutorial (`TutorialStep`): avança passo a passo. | Daniel  | -      |
| `Tutorial/DialogSystem.cs`                                                                   | 222          | Tutorial       | Diálogos com efeito de máquina de escrever.                              | Daniel  | -      |
| `Tutorial/TutorialTestStart.cs`, `TutorialTestEnd.cs`, `TutorialTestMetrics.cs`          | 41 + 41 + 86 | Tutorial       | O teste cronometrado no fim do tutorial e o envio das métricas.           | Daniel  | -      |
| `Tutorial/MouseLookTutorial.cs`, `TutorialStepTrigger.cs`, `TutorialObjectTargetZone.cs` | 15–36       | Tutorial       | Gatilhos que avançam os passos.                                           | Daniel  | -      |
| `Tutorial/BarbedWire.cs`, `SphereSpin.cs`                                                  | 42 + 10      | Tutorial       | Arame farpado com som; esfera a rodar.                                     | Daniel  | -      |
| `Interactable items/Grenade.cs`, `TentTutorialDoor.cs`                                     | 60 + 77      | Tutorial       | Granada e porta da tenda.                                                  | Daniel  | -      |
| `Scripts/Watch.cs`                                                                           | 184          | Main, Tutorial | O relógio do jogador: mostra o tempo e conta quantas vezes é usado.      | Daniel  | -      |

## E. Praia (*Beach*) e avião

| Script                                                                          | Linhas        | Cenas    | O que me parece                                                               | Autoria | Origem |
| ------------------------------------------------------------------------------- | ------------- | -------- | ----------------------------------------------------------------------------- | ------- | ------ |
| `Scripts/BeachMetrics.cs`                                                     | 117           | Main     | Métricas da praia: tempo, objetos apanhados/largados/atirados, interações. | Daniel  | -      |
| `Scripts/BeachHints.cs`                                                       | 188           | Main     | Fila de dicas condicionadas ao que o jogador faz.                             | Daniel  | -      |
| `Scripts/BeachStartingWaypoints.cs`, `StartBeachGame.cs`                    | 31 + 40       | Main     | Início da praia.                                                             | Daniel  | -      |
| `Scripts/BirdManager.cs`, `BirdBehaviour.cs`                                | 162 + 168     | Main     | As aves: papéis, trajetórias curvas, fuga.                                  | Daniel  | -      |
| `Scripts/Plane/PlanePath.cs`                                                  | 565           | Main     | O avião: trajetória, cutscenes, queda.                                      | Daniel  | -      |
| `Scripts/Plane/PlaneShooting.cs`, `Bullet.cs`, `PlaneAudioController.cs`  | 103 + 34 + 62 | Main     | Disparos, balas e som do avião.                                              | Daniel  | -      |
| `Scripts/Cutscene.cs`                                                         | 335           | Main     | Câmara das cutscenes: dolly, órbita, tremor.                                | Daniel  | -      |
| `Interactable items/BeachBall.cs`, `IceBox.cs`, `Parasol.cs`, `Rock.cs` | 32–92        | Main     | Objetos interativos da praia.                                                 | Daniel  | -      |
| `Scripts/RockParticles.cs`, `FloatingParticles.cs`                          | 68 + 24       | (prefab) | Partículas.                                                                  | Daniel  | -      |

## F. Labirinto (*Maze*)

| Script                               | Linhas | Cenas | O que me parece                                                     | Autoria | Origem |
| ------------------------------------ | ------ | ----- | ------------------------------------------------------------------- | ------- | ------ |
| `Scripts/Maze.cs`                  | 274    | Main  | Grelha de células; regista visitas e ordem, tempo; envia o resumo. | Daniel  | -      |
| `Scripts/MazePathFinder.cs`        | 78     | Main  | Caminho ideal com NavMesh, para comparar com o do jogador.          | Daniel  | -      |
| `Scripts/MazeDebugger.cs`          | 163    | Main  | Gera o mapa de calor (`MazeHeatmap.png`).                         | Daniel  | -      |
| `Scripts/MazeStartInstructions.cs` | 42     | Main  | Instruções à entrada.                                            | Daniel  | -      |
| `Scripts/LookAtFrame.cs`           | 58     | Main  | Vira a câmara para um quadro.                                      | Daniel  | -      |

## G. Diversos

| Script                                                     | Linhas  | Cenas        | O que me parece                                         | Autoria | Origem    |
| ---------------------------------------------------------- | ------- | ------------ | ------------------------------------------------------- | ------- | --------- |
| `Scripts&PostProcessing/TerrainScanner.cs`               | 38      | Cartas, Bugs | Efeito de varrimento do terreno.                        | João   | Original  |
| `Scripts&PostProcessing/VidPlayer.cs`, `VidPlayer2.cs` | 36 + 31 | mini-jogos   | Reproduzir vídeo (tutoriais dos mini-jogos?).          | João   | Original  |
| `Scripts/ArrowIndicator.cs`                              | 24      | —           | Indicador de direção.**Não encontrei em uso.** | João   | Original  |
| `Editor/ReplaceAllFontsInScene.cs`                       | 70      | (editor)     | Ferramenta de editor para trocar as fontes de uma cena. | João   | Original  |

## H. Ferramentas de teste (não chegam ao participante?Não)

| Script                                                                           | Linhas        | Cenas          | O que me parece                                                 | Autoria | Origem    |
| -------------------------------------------------------------------------------- | ------------- | -------------- | --------------------------------------------------------------- | ------- | --------- |
| `Scripts/TesterMenu.cs`, `TesterMenuStarter.cs`, `TesterMinigameButton.cs` | 167 + 22 + 21 | quase todas    | Menu escondido com código para saltar para qualquer mini-jogo. | Daniel  | Original  |
| `Scripts/TestScripts.cs`                                                       | 54            | Main, Tutorial | Teclas de teletransporte (castelo, praia, labirinto).           | Daniel  | Original  |

## I. Atividades que podem ter sido abandonadas

| Script                                            | Linhas | Cenas         | O que me parece                                                                                       | Autoria            | Origem    |
| ------------------------------------------------- | ------ | ------------- | ----------------------------------------------------------------------------------------------------- | ------------------ | --------- |
| `MiniJogo9DOT/NineDotPuzzle.cs`                 | 159    | SecretPassage | Puzzle dos nove pontos. Subclasse de`MiniGame`. **Não é um dos sete.** Está no storyboard? | João(Abandonado)  | Original  |
| Cenas`Escape`, `Teste9DOT`, `SecretPassage` | —     | —            | Estão no build final?Não                                                                            | João(Abandonado)  | Original  |

## J. Terceiros (não precisam de explicação, só da versão/licença)

| Pacote                              | Scripts                                   | Para que serve                                                                              |
| ----------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------- |
| Modular First Person Controller     | `FirstPersonController.cs` (841 linhas) | Movimento do jogador.**É a base de toda a navegação: convém dizer de onde veio.** |
| Keypad                              | 4                                         | Teclado numérico (Prison?).                                                                |
| Book-Page Curl                      | 2                                         | Livro com páginas a virar. Onde é usado?                                                  |
| TextMesh Pro, exemplos              | 34                                        | Exemplos do pacote; não são usados.                                                       |
| BrokenVector Low Poly Dungeon, demo | 3                                         | Demo do pacote de modelos.                                                                  |
| IgniteCoders Simple Water Shader    | 3                                         | Água da praia.                                                                             |
| LowPolyLight                        | 1                                         | Bloom.                                                                                      |

---

## Perguntas que não consigo responder pelo código

1. **O servidor `unity-metrics-api.onrender.com`.** O jogo não escreve diretamente no Google Sheets: envia JSON para um serviço intermédio alojado no Render. O §3.1 diz *"through the Google Sheets API"*. Quem fez esse serviço, o que faz, e o código dele existe? O Daniel fez esta parte.
2. **A Prison** está na cena `MiniJogoBugs` (BurnRope, LockPick, Keypad, TimerStartTrigger)? Que script envia as métricas dela? Sim faz parte. Ha de ser o mesmo que envia o dos bugs.
3. **Versão do Unity e pacotes.** Faltam as pastas `ProjectSettings/` e `Packages/` (estão ao lado de `Assets/` no projeto). Basta copiar `ProjectSettings/ProjectVersion.txt`, `ProjectSettings/EditorBuildSettings.asset` (diz que cenas estão no build) e `Packages/manifest.json`. Adicionei tambem a pasta ProjectSettings neste projeto para poderes ver
