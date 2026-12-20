# Ninja Slash — build iOS (IPA sem assinatura)

Projeto Xcode gerado pelo **Unity 6000.7.1f1 no Windows** (modulo *iOS Build Support*)
a partir do projeto `ninja-port/unity-native` (porto nativo do Ninja Slash 1.9:
scripts recuperados do build WebGL + assets/cenas/prefabs originais).

## Conteudo

| caminho | o que e |
|---|---|
| `ios-build/` | projeto Xcode gerado pelo Unity: `Unity-iPhone.xcodeproj`, `UnityFramework`, `Data/`, `Il2CppOutputProject/` (C++ gerado + tool IL2CPP macOS em `IL2CPP/build/deploy_arm64` e `deploy_x86_64`), `Frameworks/UnityRuntime.framework`. |
| `ci/UnityRuntime.deflate` | `ios-build/Frameworks/UnityRuntime.framework/UnityRuntime` (248 MB) comprimido com zlib (80 MB) — o GitHub recusa arquivo > 100 MB; o workflow restaura antes do `xcodebuild`. |
| `.github/workflows/ios-unsigned.yml` | roda em `macos-26`: escolhe o Xcode mais novo, restaura o UnityRuntime, forca as chaves de ProMotion (`CADisableMinimumFrameDurationOnPhone = true`), roda `xcodebuild archive CODE_SIGNING_ALLOWED=NO`, empacota `Payload/*.app` em `NinjaSlash-iOS-unsigned.ipa` e publica como artefato. **Nao precisa de licenca Unity no runner.** |
| `unity-native-source.zip` | fontes do projeto Unity (Assets/Packages/ProjectSettings) usados para gerar o `ios-build`. |

## Como gerar o IPA (so precisa de uma conta GitHub gratuita)

```bash
cd ninja-port/ios-ci
git remote add origin https://github.com/<SEU_USUARIO>/ninja-slash-ios.git
git push -u origin main
```

Depois, no GitHub: **Actions -> iOS IPA (unsigned) -> Run workflow** (ou o push ja dispara).
Ao terminar (~20-40 min), baixe o artefato **`NinjaSlash-iOS-unsigned-ipa`**, extraia
`NinjaSlash-iOS-unsigned.ipa` e instale com Sideloadly (sua Apple ID) ou AltStore.

- Bundle: `com.doopop.ninjaslash` — versao `1.9` (build `1`), nome exibido `Ninja Slash`.
- Arquitetura: **arm64** (IL2CPP, Release). Deployment target: iOS 16.0.
- Orientacao: retrato. `CADisableMinimumFrameDurationOnPhone=true` + `Application.targetFrameRate=120`
  para o ProMotion do iPhone 14 Pro Max.
- IPA **nao assinado** (o runner nao tem certificado Apple). A assinatura e feita no Sideloadly/AltStore com a sua Apple ID.

## Regerar o projeto Xcode (no Windows, com o modulo iOS instalado)

```powershell
& 'C:\Program Files\Unity\Hub\Editor\6000.7.1f1\Editor\Unity.exe' -batchmode -quit `
  -projectPath '<...>\ninja-port\unity-native' -buildTarget iOS `
  -executeMethod PortBuildIOS.BuildIosXcode -logFile '<...>\ninja-port\unity-native-ios-build.log'
```

Depois copie `ninja-port/ios-build` para `ios-ci/ios-build` (menos o binario `UnityRuntime`)
e recompresse o `UnityRuntime` para `ci/UnityRuntime.deflate`.
