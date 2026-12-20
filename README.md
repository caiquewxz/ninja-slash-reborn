# Ninja Slash Reborn

**O clássico Ninja Slash (doopop, 2013) de volta — nativo, em 64 bits, em tela cheia e a até 120 fps.**

**Ninja Slash Reborn** é um **port/remaster de preservação** do jogo original **Ninja Slash**, criado por **doopop** e lançado em 2013 para iPhone/iPad (Unity 4.2.1f4, ARMv7, 32 bits) e para navegador (Unity Web Player, no Kongregate). O original ficou preso no tempo: no iPhone parou no iOS 11 por ser 32 bits, e no PC dependia do finado Unity Web Player.

O Reborn pega o jogo de verdade — as mesmas cenas, prefabs, modelos, animações, texturas, áudio, interface e regras — e o traz para hardware atual como um **aplicativo nativo em Unity 6**:

- **Windows x64** — executável nativo, tela cheia na resolução nativa do monitor, limite de 120 fps, teclado + mouse.
- **iOS arm64** — IL2CPP, retrato, iOS 16+, ProMotion a 120 Hz habilitado (iPhone 14 Pro Max e afins), IPA sem assinatura para instalar via Sideloadly/AltStore.

Sem emulador, sem navegador, sem plugin morto: um binário nativo de verdade.

![Tela de título](docs/screenshots/title.jpg)

## Baixar

Última release: **[v1.9.3-reborn](https://github.com/caiquewxz/ninja-slash-reborn/releases/tag/v1.9.3-reborn)**  ·  [changelog](CHANGELOG.md)

| Plataforma | Arquivo | Como usar |
|---|---|---|
| **Windows x64** | [NinjaSlash-Windows-x64.zip](https://github.com/caiquewxz/ninja-slash-reborn/releases/latest/download/NinjaSlash-Windows-x64.zip) | extraia e execute `NinjaSlash.exe` |
| **iOS 16+ arm64** | [NinjaSlash-iOS-unsigned.ipa](https://github.com/caiquewxz/ninja-slash-reborn/releases/latest/download/NinjaSlash-iOS-unsigned.ipa) | IPA **sem assinatura**: assine/instale com Sideloadly ou AltStore usando a sua Apple ID |
| **Android 8+ arm64** | [NinjaSlash.apk](https://github.com/caiquewxz/ninja-slash-reborn/releases/latest/download/NinjaSlash.apk) | APK assinado (arm64-v8a). Copie para o celular e instale (fontes desconhecidas) |
| Hashes | [SHA256SUMS.txt](https://github.com/caiquewxz/ninja-slash-reborn/releases/latest/download/SHA256SUMS.txt) | SHA-256 dos dois pacotes |

### Novidades da v1.9.3

- **Corrige os meshes cortados na tela de seleção de ninjas (ROSTER/DOJO)**: as RenderTextures 512×512 das salas dos ninjas ainda estavam no formato antigo do Unity 4 (ersion 1). Foram regravadas no formato moderno (serializedVersion 6, depth-stencil D24S8 de 24 bits). No iOS/Metal isso restaura o teste de profundidade — os modelos deixam de parecer atravessados/cortados.
- **Android (APK)**: primeira versão para Android 8+ arm64-v8a (IL2CPP), assinada com keystore próprio. A mesma correção das RenderTextures era o que impedia o build Android de concluir.
- Builds iOS, Windows e Android regenerados com as RTs novas.

### Novidades da v1.9.2

- **Corrige janelas “presas” na tela em celulares altos**: as animações de entrada/saída (pause, game over, shop, dojo, options, coinstore) deslizavam ±480 unidades — certo para o canvas original (480 de altura), curto no canvas adaptativo (694 nos iPhones 19,5:9). Por isso a janela de pause dava bug ao despausar e a tela de game over ficava por cima ao iniciar outra corrida. Agora o deslocamento acompanha a altura ativa do canvas. No PC nada muda.

### Novidades da v1.9.1

- **Escala da UI adaptativa**: em celulares mais altos que a proporção original (2:3), como os iPhones 19,5:9 em retrato, a interface agora escala pela **largura de projeto (320 unidades)** em vez da altura — os elementos não ficam mais ampliados/cortados nas laterais. No PC nada muda.
- **Dynamic Island / safe area**: os elementos ancorados no topo (HUD e barra do menu principal) descem automaticamente pela borda superior da safe area em aparelhos com ilha/entalhe.
- **Ícone original do jogo** (o ninja de cachecol vermelho, extraído do IPA original) no lugar do ícone padrão da Unity — no iOS e no Windows.
- **Banner “WebGL PORT” removido** da tela de game over/ranking.
- Android (APK arm64) em desenvolvimento.

**Status:** testado em jogo no Windows x64 (tutorial, combate, buffs, combo, save persistente) e em um iPhone 14 Pro Max real (iOS). Android em desenvolvimento.

## O jogo

Ninja Slash é um **endless runner de ação** em estilo cartoon. O ninja corre sozinho por uma floresta de bambus e trilha até um templo, enquanto hordas de zumbis avançam pelo caminho. Com **swipes** (no PC, teclado ou mouse) você desvia e corta:

- **para cima** — pula;
- **para os lados** — dash que atravessa e corta os inimigos certos;
- **para baixo** — escorrega; no ar, desce mais rápido para amassar (stomp) quem está embaixo;
- **toque duplo / Espaço** — ativa o **Shadow Cloak** (escudo).

| Conteúdo original | |
|---|---|
| **Ninjas** | 12 ninjas jogáveis, cada um com modelo e estilo próprios, desbloqueáveis com moedas ou tokens |
| **Inimigos** | Zombling, Lankie, Fatso, Sweeper, Goliath e Berserker |
| **Pergaminhos (buffs)** | Chama, Ouro, Trovão e Vento — duração base de 10 s, +2 s por upgrade |
| **Meta-jogo** | Missões, missões diárias, loja, upgrades dos pergaminhos, conquistas, bônus de combo, Dojo, Career/Roster |
| **Pontuação** | Combo com janela de 1,1 s (3 s com Vento), multiplicador e ranking de combo |

![Roster de ninjas](docs/screenshots/roster.jpg)
![Gameplay](docs/screenshots/gameplay.jpg)
![Combate com buff e combo](docs/screenshots/combat.jpg)

## Diferenças em relação ao original

O objetivo do Reborn é ser **o mesmo jogo**, então as diferenças são de plataforma, desempenho, entrada e remoção de serviços mortos — não de design.

| | Original (2013) | Ninja Slash Reborn |
|---|---|---|
| **Plataformas** | iOS 4.3–11 (ARMv7, 32 bits, só em aparelhos antigos) e Unity Web Player no navegador | **Windows x64** nativo e **iOS 16+ arm64** nativo |
| **Motor** | Unity 4.2.1f4 | Unity 6000.7.1f1 (Unity 6) |
| **Vídeo** | tamanho fixo do Web Player; no iOS limitado pelo aparelho | **tela cheia na resolução nativa** do monitor (testado em 3840×2400); no iPhone, retrato |
| **Taxa de quadros** | travada em **60 fps** (`FrameControl`) | limite de **120 fps** (`Application.targetFrameRate = 120`, vsync off); no PC, ~114–119 fps médios em 4K; no iOS, `CADisableMinimumFrameDurationOnPhone = true` para o ProMotion |
| **Controles** | só toque (swipes) | os mesmos swipes com toque/mouse **e** teclado: `W`/`↑`/`Espaço` pular · `A`/`←` e `D`/`→` dash · `S`/`↓` escorregar/descer · `Espaço` Shadow Cloak · `F1` pausar/retomar · `F3`/`Espaço` começar/reiniciar |
| **Anúncios, compras e login** | ChartBoost, Tapjoy, PlayHaven, Vungle, IAP (StoreKit), Facebook, Kongregate, Game Center, Flurry | **nada disso**: sem anúncios, sem compras, sem login, sem coleta de dados e sem nenhuma chamada de rede. 100% offline |
| **Economia** | moedas do jogo; desbloquear ninja e comprar upgrades custa moedas | **igual ao original**: os custos descontam moedas e os ninjas ficam bloqueados até serem desbloqueados |
| **Progresso** | salvo localmente | salvo localmente do mesmo jeito (`PlayerPrefs`): no Windows em `HKCU\Software\appdatalow\software\doopop\ninjaslash`; no iOS, no armazenamento do app |
| **Instalação** | App Store (removido) / plugin do navegador | pasta portátil no Windows; IPA sem assinatura no iOS (Sideloadly/AltStore com a sua Apple ID) |

### O que continua idêntico

- **Arte e áudio originais**: os 12 ninjas, todos os inimigos, cenários, efeitos, animações (173 clipes), texturas, atlas da UI, fontes, músicas e sons.
- **Telas originais (NGUI)**: título, Dojo, Roster, Mission, Career, Shop, Options, misão, game over, pausa etc.
- **Regras e números dos prefabs originais**: gravidade 65, velocidade 25→45 em 240 s, pulo 30, dash 35 com distância 6, stomp −75, quique 28, combo 1,1 s / 3 s com Vento, escudo 30 s, pontos por inimigo (Zombling 1, Lankie 2, Fatso 1, Sweeper 5, Goliath 5, Berserker 20) etc.

> **Nota sobre a economia:** o port público de referência para WebGL (`RollingEdit/Ninja-Slash-WebGL`) tinha duas modificações intencionais de gameplay — todos os ninjas desbloqueados e compras que *somavam* moedas em vez de descontar. O Reborn **reverteu as duas** para o comportamento original: `SpendCoin` desconta, e as compras exigem saldo suficiente.

### Mudanças técnicas (por baixo do capô)

- O `Assembly-CSharp.dll` do IPA é AOT: só tem metadados, sem corpos de método. A lógica C# original em IL foi recuperada do build do Unity Web Player (Kongregate) e mesclada aos assets originais.
- O projeto Unity 4 foi reimportado no Unity 6 com correções de compatibilidade: os 173 `AnimationClip` viraram Legacy, os `CharacterController` que o exportador gravou desligados foram religados, materiais tiveram propriedades e texturas religadas aos GUIDs certos, e os shaders (NGUI e os `Custom/Curved*`) foram restaurados.
- iOS: projeto Xcode gerado pelo próprio Unity no Windows (módulo *iOS Build Support*) e compilado em um runner macOS do GitHub Actions, sem assinatura. Veja [docs/IOS-BUILD.md](docs/IOS-BUILD.md).

## Como jogar

**Windows x64** — execute `NinjaSlash.exe` na pasta do jogo. Tela cheia por padrão, 120 fps de limite. O progresso é salvo ao fechar normalmente o jogo.

**iOS** — baixe o `NinjaSlash-iOS-unsigned.ipa` (artefato do workflow *iOS IPA (unsigned)* / Releases), assine e instale com o Sideloadly ou AltStore usando a sua Apple ID. O IPA é arm64, `com.doopop.ninjaslash`, versão 1.9 (build 1), mínimo iOS 16.0, retrato.

## Estrutura do repositório

| caminho | conteúdo |
|---|---|
| `ios-build/` | projeto Xcode gerado pelo Unity (arm64/IL2CPP) |
| `ci/UnityRuntime.deflate` | binário grande do UnityRuntime (248 MB) comprimido para caber no limite de 100 MB do GitHub; o workflow restaura |
| `.github/workflows/ios-unsigned.yml` | compila no macOS e publica `NinjaSlash-iOS-unsigned.ipa` como artefato |
| `unity-native-source.zip` | fontes do projeto Unity (Assets, Packages, ProjectSettings) |
| `docs/` | capturas de tela e notas de build |

## Créditos e licença

- **Ninja Slash** foi criado por **doopop** (2013). Nomes, personagens, arte, modelos, texturas, animações, áudio, cenas e prefabs originais pertencem aos seus detentores. Este é um projeto de preservação, sem fins comerciais e **sem afiliação com a doopop**.
- Recuperação do projeto WebGL original: [`RollingEdit/Ninja-Slash-WebGL`](https://github.com/rollingedit/Ninja-Slash-WebGL).
- O código novo do porte, os scripts de compatibilidade e o ferramental de build estão sob a **GNU GPL v3** (veja [LICENSE](LICENSE)), como o projeto de recuperação do qual derivam. A licença **não** se aplica ao conteúdo original do jogo.
