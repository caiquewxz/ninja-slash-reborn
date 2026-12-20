# Changelog — Ninja Slash Reborn

## v1.9.3-reborn — 20/12/2026

### Correções
- **Tela dos ninjas (ROSTER/DOJO)**: as RenderTexture 512×512 das salas dos ninjas ainda estavam no formato antigo do Unity 4 (ersion 1, sem o depth-stencil moderno). Foram regravadas como RenderTexture v6 com m_DepthStencilFormat: 94 (D24S8). No iOS/Metal isso restaura o teste de profundidade — os meshes param de parecer cortados/atravessados pela câmera.
- A mesma correção viabilizou o build Android (que recusava as RTs antigas com “below the supported minimum (3)”).

### Android
- Primeiro **APK**: arm64-v8a (IL2CPP), Android 8+ (mínimo API 24), 40,6 MB, retrato, ícone original, assinado com keystore próprio 
injaslash.keystore (SHA-256 29e4053a260e8765554fd6fc3bda4b8b10671ef0a294dccc815db8b899788afc).
- Build local das RTs novas (Unity 6000.7.1f1, GRADLE_USER_HOME=ninja-port/gradle-home, TEMP=ninja-port/tmp-android).

## v1.9.2-reborn — 20/12/2026

### Correções
- **Janelas presas na tela em celulares altos**: as animações de entrada/saída (pause, game over, shop, dojo, options, coinstore) deslizavam ±480 unidades — correto para o canvas original de 480 de altura, mas curto no canvas adaptativo (694 nos iPhones 19,5:9). A janela de pause ficava aparecendo na borda ao despausar e a tela de game over continuava por cima ao começar outra corrida. Agora o deslocamento é proporcional à altura ativa do canvas (UIRoot.tweenHeightScale, aplicado no TweenPosition nas animações grandes). No PC o fator é 1 (nada muda).
- Novo IPA (iOS arm64) e Windows x64 regenerados com a correção.

## v1.9.1-reborn — 20/12/2026

### Interface
- **Escala da UI adaptativa para celulares altos**: em telas mais estreitas que a proporção de projeto (2:3 — iPhones 19,5:9 em retrato), a interface passa a escalar pela **largura de projeto (320 unidades)** em vez da altura. Antes ela ficava ~1,44× ampliada e cortada nas laterais. Em PC/paisagem nada muda.
- **Safe area / Dynamic Island**: os elementos ancorados no topo que estavam cruzando a ilha (HUD e barra do menu principal) descem automaticamente pela borda superior da safe area do aparelho. No PC a safe area é a tela inteira, então não há deslocamento.
- **Ícone original do jogo**: o ninja de cachecol vermelho (extraído do IPA original) substitui o ícone padrão da Unity — no iOS (`AppIcon.appiconset`) e no executável do Windows.
- **Removido o banner "ROLLINGEDIT / WEBGL PORT"** que aparecia na tela de game over/ranking (herança do port WebGL de referência). O link morto da antiga App Store também não aparece mais.

### Plataformas
- **iOS arm64**: novo IPA sem assinatura gerado pelo workflow (Xcode 26.5, arm64, IL2CPP). `CFBundleDisplayName = Ninja Slash`, `com.doopop.ninjaslash`, 1.9 (1), iOS 16+, retrato, ProMotion 120 Hz.
- **Windows x64**: build atualizado com as mesmas correções de UI e ícone.
- **Android**: suporte ao módulo Android instalado no Unity; APK arm64 em desenvolvimento.

## v1.9.0-reborn — 20/12/2026

- Primeira release pública: **Windows x64** (Unity 6, Mono, tela cheia, limite 120 fps) e **iOS 16+ arm64** (IL2CPP, IPA sem assinatura).
- Base: projeto e assets originais do Ninja Slash (doopop, 2013) recuperados do build WebGL; 173 `AnimationClip` convertidos para Legacy; `CharacterController` religados; shaders NGUI e `Custom/Curved*` restaurados; materiais/texturas/fonte/atlas religados.
- Economia do original restaurada (o port WebGL de referência tinha "todos os ninjas desbloqueados" e `SpendCoin` somando moedas; ambos revertidos).
- Progresso salvo localmente via `PlayerPrefs` (Windows: `HKCU\Software\appdatalow\software\doopop\ninjaslash`).
