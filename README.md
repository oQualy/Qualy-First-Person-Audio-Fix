# Qualy First-Person Audio Fix v1.0

First-person vehicle audio correction. Standalone ASI plugin compatible with VISE.

![Qualy First-Person Audio Fix](banner.png)

**[Download v1.0](https://github.com/oQualy/Qualy-First-Person-Audio-Fix/releases/latest)**

## Features
- Automatically corrects the lateral audio listener position while driving cars in first person.
- Preserves the original listener orientation and longitudinal/vertical position.
- No keybind, beep, external recordings, or audio configuration changes.
- Standalone plugin; QualyExhaustBoost is not required.

## Installation
1. Close the game and launcher.
2. Copy `QualyInteriorAudioFix.asi` into the VISE `native/plugins` folder (or the equivalent plugins folder of your compatible ASI loader), replacing only an older copy of this same plugin if present.
3. Start the game. The correction activates automatically in supported first-person driving situations.

To remove, exit the game and delete only `QualyInteriorAudioFix.asi`. The diagnostic log may be removed too. Restart the game after installing or removing the plugin; hot reload is not supported.

## Compatibility
Requires Windows x64 and a compatible ASI loader. Tested with VISE; other ASI loaders may work but are not verified. The correction is guarded by native code signature checks; if the required signatures are not found, it does not install the hook. The author tested the automatic v1.0 release in GTA VI 1.0.2.1 with Darner and VISE. First-person driving audio improved, third-person and on-foot audio remained normal, radio played normally, traffic and NPC sounds remained localizable, and switching vehicles worked normally. Other builds, launchers, motorcycles, passengers, and environmental audio have not been fully validated. Because this adjusts the listener rather than individual sources, other nearby sounds may be affected in first-person driving.

Do not install an additional renamed copy if QualyExhaustBoost v1.2 already includes this plugin.

## Source
The included C++ source can be built from the Source folder in an x64 MSVC developer prompt:
```cmd
cl.exe /nologo /LD /std:c++17 /O2 /MT /EHsc /W4 plugin.cpp /link /OUT:QualyInteriorAudioFix.asi /MACHINE:X64 user32.lib
```
The packaged binary was derived from the author's verified v0.2 test binary using the included hash-guarded make_auto_release.py tool. Only automatic activation, bypassing the key polling and labels were changed; the audio algorithm and native hook were retained. No fresh MSVC compilation was performed here.

## Português (Brasil)
Correção do áudio de veículos em primeira pessoa, independente do QualyExhaustBoost. Plugin ASI compatível com VISE. Copie o ASI para native/plugins do VISE (ou a pasta correspondente de outro loader ASI compatível) com o jogo fechado. Outros loaders ainda não foram testados. Já inicia ativo automaticamente; não precisa pressionar teclas. Para remover, feche o jogo e exclua somente esse ASI. A versão automática foi validada em gameplay na build 1.0.2.1 com Darner e VISE.
