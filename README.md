# RetroConsole 3D TV

Aplicativo nativo para **Android TV** e **Amazon Fire TV**, desenvolvido por **Rodrigo Ferreira**, reunindo **630 clássicos** de **PlayStation 1 (PS1)**, **Nintendo 64 (N64)**, **Arcade**, **Super Nintendo (SNES)** e **Mega Drive** com interface desenhada para controle remoto (D-Pad) e controles Bluetooth (como DualShock 4 e gamepads padrão Android).

> **Download direto da versão mais recente (`v1.3.20`):**  
> - **Pelo Downloader (Fire TV / Android TV):** código **`3690043`** (`aftv.news/3690043`)  
> - **Link direto do APK:** [Baixar RetroConsole3D-FireTV.apk](https://github.com/rfernandes0375/RetroConsole-3D-TV-Releases/releases/latest/download/RetroConsole3D-FireTV.apk)

---

## Visão Geral e Propósito

O **RetroConsole 3D TV** nasceu para rodar em TVs e TV Boxes com pouco armazenamento interno (como Fire TV Stick) sem precisar entupir a memória com dezenas de gigabytes de ROMs fixas.

Em vez de instalar gigabytes de jogos no aparelho, o aplicativo opera de forma híbrida sob demanda:
- Navegue por um catálogo curado com **630 jogos** e **630 capas** embutidas (**430 títulos 3D** + **200 clássicos 2D** integrados do **RetroArcade TV**).
- **Jogos 3D (PS1 e N64):** a ROM compactada (`.7z` ou `.rar`) é baixada sob demanda com fallback automático de espelhos, extraída em área temporária com aceleração nativa (`libarchive`) e executada a **60 FPS** pelo motor nativo **LibretroDroid** em processo isolado `:player`, gravando permanentemente apenas os seus **saves reais** (Save States e Memory Cards / SRAM validados).
- **Clássicos 2D (Arcade, SNES e Mega Drive):** executam diretamente via motor web ad-free integrado (**ArcadeWebView**) em tela cheia, sem precisar baixar pacotes `.7z` nem ocupar armazenamento interno do Fire TV (requer internet ativa).

---

## Principais Recursos

- **Catálogo unificado com 630 jogos e capas locais:**
  - **Clássicos 3D (430 títulos):** **295 de Nintendo 64** e **135 de PlayStation 1** (incluindo **24 jogos multi-disco** de 2, 3 e 4 CDs).
  - **Clássicos 2D integrados do RetroArcade TV (200 títulos):** **82 de Arcade**, **61 de Super Nintendo (SNES)** e **57 de Mega Drive**.
  - Filtros combináveis por plataforma (**Todos**, **Favoritos**, **Recentes**, **Com Save**, **PS1**, **N64**, **Arcade**, **SNES**, **Mega Drive**), gênero, busca sem acento e modo `2 Jogadores`.
- **Arquitetura Híbrida de Dois Motores Isolados:**
  - **Motor 3D Nativo (`EngineType.LIBRETRO_3D`):** `LibretroDroid` (`pcsx_rearmed` e `mupen64plus_next`, `armeabi-v7a` e `arm64-v8a`) no processo dedicado `:player`, com cache `active_rom/` / `kept_rom/`, extração `.7z` e `.rar` (RAR4/RAR5) via `libarchive`, Memory Cards/saves locais e os 3 perfis visuais (`Imagem Nítida (HD)`, `TV de Tubo (Retrô)`, `Modo Leve`).
  - **Motor Clássicos 2D Web (`EngineType.ARCADE_WEB`):** `ArcadeWebPlayerActivity` + `ArcadeWebView` + `ArcadeDomCleanerScript` + `ArcadeAdBlocker` integrados do RetroArcade TV, rodando online em tela cheia 16:9 sem anúncios/pop-ups, com suporte a 2 controles DualShock 4 Bluetooth e checagem prévia de conexão.
- **Seleção inteligente de fonte por velocidade + extração nativa acelerada:** teste inicial leve (*Speed Probe* em faixa limitada sem desperdiçar banda) para eleger o espelho mais rápido, monitoramento contínuo em janela deslizante com troca automática em caso de queda severa de banda, tamanho dinâmico via `Content-Length` e decodificação em C/C++ via `libarchive` (`.7z` / `.rar`) com buffers de `256 KB`.
- **Armazenamento inteligente e autolimpeza:**
  - `active_rom/`: área temporária limpa automaticamente ao cancelar, encerrar o jogo ou detectar `.7z` corrompido/truncado.
  - `kept_rom/`: opção ao sair do jogo para manter até **1 jogo/disco** no cache para abertura instantânea na próxima partida.
  - Barra compacta de retomada rápida no cabeçalho (`Último jogado` + status real de save + botão **Retomar**) sem poluir os 630 cards da grade.
- **Detecção estrita de saves reais:** validação binária de Memory Cards de PS1 e EEPROM/MemPak/SRAM/FlashRAM de N64 (`SramSaveValidator` e `SaveStateRepository`), separando rigorosamente **Recentes** de **Com Save** (badge `SAVE`).
- **Atualizações automáticas (OTA) integradas:** botão **Atualizar** no cabeçalho com checagem silenciosa na abertura e periódica (intervalo mínimo de 30 minutos), indicador discreto `• Atualizar (vX.Y.Z)`, verificação criptográfica `SHA-256` antes da instalação e zero tokens embutidos no APK.
- **Controles refinados para TV e Gamepad:** suporte nativo a DualShock/Analógicos no PS1 com espelhamento inteligente do analógico esquerdo para D-Pad em jogos clássicos sem suporte analógico, atalho seguro do Menu Rápido sem colisões em partidas e busca/filtros combináveis por plataforma, gênero e modo `2 Jogadores`.

---

## Linha do Tempo e Evolução Técnica

1. **Fundação Nativa em Processo Isolado (`:player`)**
   - Projeto construído em Kotlin (`minSdk 23`, `targetSdk 34`, `compileSdk 34`, JVM 17) separando a vitrine (`HomeActivity`) do emulador (`NativePlayerActivity` no processo `:player`).
   - Adoção do `PlayerExitCoordinator` para pausar áudio/vídeo, gravar SRAM dentro de janela segura e só limpar ROMs temporárias após a descarga completa do núcleo nativo.

2. **Catálogo Curado de 430 Jogos, Multi-Disco e Capas Assíncronas**
   - Estruturação de 295 jogos de N64 e 135 títulos selecionados de PS1 (somando 430 jogos e 430 capas JPEG embutidas em `assets/covers/`), com carregamento assíncrono e `LruCache` dimensionado por memória (`CoverImageLoader`).
   - Suporte nativo a 24 jogos de PS1 com múltiplos CDs (troca de disco efêmera preservando o Memory Card) e download resiliente via Google Drive API v3 (incluindo Resource Keys) e URLs diretas `.7z`.

3. **Cache Inteligente, Blindagem de Saves e Limpeza de Arquivos Corrompidos**
   - Separação rigorosa entre cache efêmero (`active_rom/`), cache opcional de reabertura rápida (`kept_rom/`) e saves permanentes (`filesDir/saves/<game_id>/`).
   - Implementação do `SramSaveValidator` e do `SaveStateCoordinator` para impedir que Memory Cards recém-formatados em branco apareçam falsamente como jogos salvos.
   - Endurecimento do `EphemeralRomManager` para apagar imediatamente `.7z`, parciais e temporários ao detectar erro de extração (`Compressed data is corrupt` / fluxo truncado), mantendo saves intactos e oferecendo *"Tentar Novamente"* de forma limpa.

4. **Aceleração Nativa `.7z` (`libarchive`) e Acabamento Visual na TV**
   - Substituição da decodificação `.7z` lenta em Java puro por extração nativa via `libarchive` (`armeabi-v7a` e `arm64-v8a`), reduzindo minutos de espera no Fire TV para poucos segundos, com progresso contínuo, percentual, tempo decorrido e ETA no `DownloadTelemetryFormatter`.
   - Enquadramento proporcional da capa no modal de download e extração (`fitCenter` + `adjustViewBounds`) dentro de moldura arredondada escura (`14dp`), respeitando capas retangulares horizontais, quadradas e verticais sem cortes nem distorção.

5. **Sistema OTA Seguro em Dois Repositórios + CI/CD**
   - Separação entre código-fonte privado e repositório público de distribuição (`RetroConsole-3D-TV-Releases`), removendo senhas de keystore do Gradle e mantendo chaves apenas via variáveis de ambiente/configuração local não versionada.
   - Criação do `AppUpdateManager` com consulta a `version.json`, download em área dedicada de cache, validação obrigatória de hash `SHA-256` e abertura do instalador nativo via `FileProvider` + `REQUEST_INSTALL_PACKAGES`.

6. **Analógico Completo no PS1, Menu Rápido sem Conflito e Resumo Rápido**
   - Ativação do modo DualShock/Analógico no `pcsx_rearmed` (`pcsx_rearmed_pad1type`/`pad2type = "analog"` e `setControllerType` via `CoreConfig`) somada ao espelhamento do Analógico Esquerdo para D-Pad exclusivamente no PS1 (`deadzone 0.40f` e histerese `0.30f`), preservando intacto o comportamento do Nintendo 64.
   - Remoção do atalho `L1 + R1` (que causava abertura acidental em jogos como *Winning Eleven*) e substituição pelos atalhos seguros `L3 + R3`, `Select + Start` e `Voltar`, atualizando HUD e `QuickMenuControlsGuide`.
   - Adição de checagem silenciosa periódica de atualizações (intervalo mínimo de 30 minutos) com destaque discreto `• Atualizar (vX.Y.Z)` no cabeçalho e faixa de retomada rápida (`Último jogado` + status real de save).

7. **Qualidade Visual HD & CRT Leve Otimizada para Fire TV**
   - Criação de perfis gráficos configuráveis em tempo real no Menu Rápido (`VisualQualityProfile`): **Imagem Nítida (HD)** (padrão recomendado com `NEON 2x` no PS1, `640x480`/`960x540` no N64 e shader `Sharp`), **TV de Tubo (Retrô)** (resolução 2x + shader `CRT`) e **Modo Leve (Mais Rápido)** (`1x` nativo com `ShaderConfig.Sharp` para máxima fluidez com bordas limpas em modelos antigos de Fire TV Stick).

8. **Padronização Limpa das Capas na Grade da Vitrine (`HomeActivity`)**
   - Refatoração de `item_game_card.xml`, `bg_card_cover_frame.xml` e `GameCardAdapter` para exibir todas as capas sem cortes (`fitCenter` + `adjustViewBounds`) em moldura escura arredondada (`10dp`) harmonizada ao modal de download, movendo selos para faixas dedicadas acima e abaixo da capa com recorte único no `ViewHolder` para manter rolagem fluida.

9. **Integração Híbrida com o RetroArcade TV (`v1.1.0` — 630 Jogos)**
   - Importação isolada do motor WebView do **RetroArcade TV** (`ArcadeWebPlayerActivity`, `ArcadeWebView`, `ArcadeDomCleanerScript`, `ArcadeAdBlocker`, `ArcadeInputMapper` P1/P2 e `ArcadePlayerDiagnostics`) sob `com.retroconsole3d.tv.arcade`, somada aos **200 clássicos 2D** (**82 Arcade**, **61 SNES**, **57 Mega Drive**) e suas **200 capas PNG** em `assets/covers/arcade/`.
   - Roteamento estritamente separado por `EngineType` (`LIBRETRO_3D` vs. `ARCADE_WEB`): jogos 3D preservam 100% o fluxo Google Drive / `.7z` / `libarchive` / cache / saves locais / `:player`, enquanto clássicos 2D pulam o cache de ROMs, validam conexão ativa e abrem direto no player Web ad-free com confirmação dupla de saída no botão `Voltar`.

---

## Qualidade Visual e Upscaling para Fire TV

Para entregar imagem mais nítida em TVs Full HD sem sacrificar os **60 FPS** nem introduzir *input lag* (evitando filtros pesados como `xBRZ 4x/6x` ou `CRT-Royale`), o **RetroConsole 3D TV** disponibiliza três perfis gráficos leves persistidos entre sessões e alternáveis diretamente em **Menu Rápido → Qualidade**:

| Modo no Menu Rápido | PlayStation 1 (`pcsx_rearmed`) | Nintendo 64 (`mupen64plus_next`) | Shader (`GLRetroView`) | Indicação |
| :--- | :--- | :--- | :--- | :--- |
| **Qualidade: Imagem Nítida (HD)** *(padrão)* | NEON 2x (`pcsx_rearmed_neon_enhancement_enable = enabled`, preservando efeitos 2D) | `640x480` (`4:3`) / `960x540` (`16:9`) | `ShaderConfig.Sharp` (bordas nítidas sem borrão) | Fire TV Stick HD/4K e TV Boxes |
| **Qualidade: TV de Tubo (Retrô)** | NEON 2x (`enabled`) | `640x480` (`4:3`) / `960x540` (`16:9`) | `ShaderConfig.CRT` (suaviza serrilhados e *dithering*) | Visual clássico de TV de tubo |
| **Qualidade: Modo Leve (Mais Rápido)** | Resolução nativa 1x (`disabled`) | `320x240` (`4:3`) / `640x360` (`16:9`) | `ShaderConfig.Sharp` (suavização leve e limpa) | Máxima fluidez em aparelhos mais antigos |

- **Tela cheia intacta:** a mudança de qualidade visual nunca reduz a área da imagem na TV, mantendo a proporção configurada (**4:3 Original** ou **16:9 Widescreen**).
- **Aplicação segura por console:** no **PlayStation 1**, a troca de qualidade é aplicada instantaneamente durante a partida. No **Nintendo 64**, o novo perfil é salvo imediatamente e aplicado de forma limpa ao reabrir o jogo ou ao clicar em **Reiniciar Jogo** no Menu Rápido (evitando corrupção de vídeo ou tela preta).

---

## Guia Rápido de Instalação e Uso (Fire TV / Android TV)

### Instalação Rápida no Fire TV via Downloader

> **Compatibilidade:** funciona nativamente em **Amazon Fire TV** e dispositivos **Android TV / Google TV** (**não roda nativamente em Roku TV**).

1. **Baixe e abra o Downloader:** procure pelo aplicativo **Downloader** (ícone laranja) na loja do seu Fire TV ou Android TV, instale-o e abra.
2. **Digite o código `3690043`:** no campo de URL/busca do Downloader, digite **`3690043`** (ou `aftv.news/3690043`, que aponta diretamente para `https://github.com/rfernandes0375/RetroConsole-3D-TV-Releases/releases/latest/download/RetroConsole3D-FireTV.apk`) e confirme para iniciar o download.
3. **Libere a instalação na primeira vez:** quando o Android/Fire TV bloquear a instalação inicial, clique em **Configurações**, ative **Instalar apps desconhecidos** para o **Downloader** e volte para concluir a instalação do **RetroConsole 3D TV**.
4. **Atualizações futuras direto pelo app:** depois de instalado, basta clicar no botão **Atualizar** no cabeçalho superior do próprio **RetroConsole 3D TV** (que também exibirá **`• Atualizar (vX.Y.Z)`** quando houver versão nova). O aplicativo baixa o novo APK, valida o hash **SHA-256** e inicia o instalador — lembre-se de autorizar **Instalar apps desconhecidos** também para o **RetroConsole 3D TV** quando o sistema solicitar na primeira atualização interna.

### Controles e Atalhos

| Ação / Recurso | PlayStation 1 (Controle) | Nintendo 64 (Controle) | Teclado / Emulador |
| :--- | :--- | :--- | :--- |
| **Mover / Direcional** | D-Pad ou Analógico Esq. | Analógico Esq. / D-Pad | `WASD` ou Setas |
| **Câmera / C-Buttons** | Analógico Dir. | Analógico Dir. | `IJKL` ou Numpad `8/4/2/6` |
| **Ação Principal / Confirmar** | Cruz (`✕`) / Círculo (`○`) | Cruz (`✕`) = A / Quadrado (`□`) = B | `Z` ou `Espaço` / `X` |
| **Botões Extras / Gatilhos** | `□`, `△`, `L1`, `R1`, `L2`, `R2` | `L2` = Gatilho Z / `L1` = L / `R1` = R | `C`, `V`, `Q`, `E`, `Shift Esq.`, `R` |
| **Start / Select** | `Options` / `Share` | `Options` (`Start`) | `Enter` / `Tab` |
| **Abrir / Fechar Menu Rápido** | **`L3 + R3`**, **`Select + Start`**, `Menu` ou `Voltar` | **`L3 + R3`**, **`Select + Start`**, `Menu` ou `Voltar` | `ESC`, `F1` ou `Voltar` |
| **Navegar no Menu Rápido** | D-Pad + Cruz (`✕`) / Voltar: Círculo (`○`) | D-Pad + Cruz (`✕`) / Voltar: Círculo (`○`) | Setas ou `W`/`S` + `Enter` |

> **Atalhos extras no catálogo:** `Menu`, `L2` ou `F1` abrem o painel de **Busca e Filtros Rápidos** em qualquer ponto da rolagem; `Busca`, `/` ou `F3` focam direto a caixa de pesquisa; `Voltar` enquanto a grade estiver rolada retorna ao topo nos filtros; `L1`/`R1` alternam abas; `R2` inicia um jogo aleatório; e `△` (`Y`) ou segurar `OK` adicionam/removem o jogo focado dos **Favoritos**.

---

## Histórico de Versões

### v1.3.20 (código 34)
- **Seletor de modo de controle PS1 (`DualShock` ↔ `Digital`) por jogo e correção de *Metal Slug X*:**
  - Adicionada opção **Controle: DualShock (Analógico) / Digital (Padrão)** no Menu Rápido exclusivo do PlayStation 1, aplicada em tempo real via `setControllerType` e salva individualmente por jogo (`UserPrefsRepository`).
  - *Metal Slug X (PS1)* passa a iniciar automaticamente em modo **Digital (Padrão)**, evitando que o `PCSX-ReARMed` force o modo analógico (`Auto-enabling dualshock analog mode`) que bloqueava o botão `Start` e os comandos na tela inicial, mantendo o analógico esquerdo espelhado no D-Pad ativo e o padrão `DualShock` inalterado nos demais jogos de PS1.

### v1.3.19 (código 33)
- **Correção definitiva do bloqueio LibCrypt em *Resident Evil 3: Nemesis* e *Parasite Eve II*:**
  - Migração de *Resident Evil 3: Nemesis* (`archive.org`, `.bin`/`.cue` puros em 60 Hz) e *Parasite Eve II* Discos 1 e 2 (`downloads.retrostic.com`, `.bin`/`.cue` puros em 60 Hz) para edições **USA (NTSC-U)**, eliminando a proteção antipirataria **LibCrypt** das edições PAL (`SLES-02529` / `SLES-02558` / `SLES-12558`) que travava o jogo na tela inicial de aviso sem arquivo `.sbi`.
  - Invalidação automática de slots antigos no cache persistente (`kept_rom/`) contendo discos PAL LibCrypt sem `.sbi`, descartando apenas o auto-save preventivo (`slot0.state`) e preservando integralmente saves manuais (`slot1.state`) e Memory Cards.

### v1.3.18 (código 32)
- **Decodificação local automática de imagens `.ECM` de PS1 (`EcmDecoder`):**
  - Conversão direta em streaming de pacotes extraídos contendo `.bin.ecm` / `.img.ecm` para `.bin` / `.img` com reconstrução bit a bit de setores EDC/ECC, validação obrigatória do checksum EDC final e geração automática de `.cue` quando ausente.
  - Elimina downloads repetidos e quedas para espelhos lentos em títulos como *Resident Evil 3: Nemesis*, *Final Fantasy VII (Disc 1)*, *Tomb Raider*, *Tony Hawk's Pro Skater 3*, *Tales of Destiny II* e *Thousand Arms*, mantendo checagem de espaço livre e failover automático caso um `.ecm` esteja corrompido.

### v1.3.17 (código 31)
- **Resiliência automática de DNS e seleção de espelhos (`ResilientDohDns` / `EphemeralRomManager`):**
  - Detecção automática de respostas de DNS inválidas ou *sinkhole* de operadora (faixa CGNAT `100.64.0.0/10` / endereços privados ou falhas de resolução) com fallback transparente via **DNS-over-HTTPS** (`https://1.1.1.1/dns-query` e `https://8.8.8.8/resolve`, com cache em memória), recuperando downloads do `archive.org` sem precisar reconfigurar o roteador ou o Fire TV.
  - Calibração do orçamento inicial do *Speed Probe* (`4,0 s`) para suportar redirecionamentos `302` entre espelhos e inclusão de telemetria objetiva no `RetroPlayerDiag` (`[Download] probe`, `slow_switch`, `group_fail` e `dns_doh_fallback`, sem expor chaves ou query strings).

### v1.3.16 (código 30)
- **Proteção preventiva de memória e encerramento na `WebView` 2D para Fire OS 6 (`AFTMM`):** ativação automática do **`Modo Leve (GPU)`** por padrão exclusivamente em aparelhos Fire TV com Fire OS 6 (reduzindo resolução WebGL/RAM durante a inicialização WASM, com alternância manual mantida), guarda para não pausar a `WebView` antes de o núcleo entrar em execução (`RUNNING`) e encerramento limpo e desacoplado (`about:blank` + remoção de hierarquia + `destroy()`) ao voltar para o catálogo.

### v1.3.15 (código 29)
- **Ativação da minificação/otimização R8 no build Release (`isMinifyEnabled = true`):** redução do código DEX final mantendo regras explícitas de preservação para os módulos nativos JNI (`LibretroDroid` e `libarchive`), ponte `@JavascriptInterface` (`RetroArcadeBridge`), views customizadas de TV, modelos de domínio e números de linha nos registros de erro (`CrashLogWriter`).

### v1.3.14 (código 28)
- **Endurecimento de segurança da `WebView` 2D (`ArcadeWebPlayerActivity`):** desativação de `allowFileAccess` e `allowContentAccess` e transição de `mixedContentMode` para `MIXED_CONTENT_COMPATIBILITY_MODE`, mantendo intactos o bridge JS, os controles e o funcionamento de Arcade, SNES e Mega Drive.
- **Modularização do fluxo OTA na vitrine (`HomeOtaUpdateController`):** extração do estado, verificação periódica, download SHA-256, retomada pós-permissão (`v1.3.4`) e tratamento de teclado do overlay de atualização da `HomeActivity` para componente dedicado, preservando integralmente a navegação padrão da vitrine (`v1.3.11`).

### v1.3.13 (código 27)
- **Modularização interna de baixo risco (sem alteração de comportamento):**
  - Externalização do script JavaScript de limpeza e ponte do motor 2D Web (`ArcadeDomCleanerScript`) para recurso dedicado (`arcade/dom_cleaner.js`), reduzindo drasticamente o arquivo Kotlin e preservando integralmente os ganchos `pause_game`/`resume_game` e a ponte do EmulatorJS.
  - Extração por delegação pura de validação de imagens de disco e playlists multi-disco (`DiscImageValidator`: `.ecm`, `.cue`/`.bin`, `.m3u` e ordenação natural) e gerenciamento de marcadores de sessão/escrita atômica (`PlayerSessionMarkerStore`) a partir do `EphemeralRomManager`, mantendo 100% da API e das invariantes intactas com nova suíte de testes de equivalência na JVM.

### v1.3.12 (código 26)
- **Endurecimento de segurança de rede (`HTTPS` estrito):** desativação de tráfego em texto plano (`android:usesCleartextTraffic="false"`) com política explícita em `network_security_config.xml` (`cleartextTrafficPermitted="false"`), mantendo todas as 630 entradas do catálogo e o fluxo OTA exclusivamente sobre `https://`.
- **Limpeza de warnings de empacotamento e compilação:** remoção do atributo redundante `extractNativeLibs` do manifesto-fonte (preservado automaticamente via `useLegacyPackaging = true` no Gradle para o `libarchive`/LibretroDroid) e eliminação dos avisos residuais do compilador Kotlin sem alterar o comportamento em execução.

### v1.3.11 (código 25)
- **Restauração do comportamento padrão de controles na vitrine (`HomeActivity`):** reversão da tradução customizada de analógico/HAT e botões de gamepad adicionada na `v1.3.9` na tela inicial, restaurando exatamente o comportamento anterior de navegação e foco.
- **Recursos recentes preservados integralmente:** mantidos sem alterações a pausa automática ao abrir/fechar o Menu Rápido nos clássicos 2D (`ARCADE_WEB` / `ArcadeQuickMenuPauseController`), a compatibilidade isolada para Fire OS 6 (`v1.3.8`) e o [`AVISO_LEGAL.md`](./AVISO_LEGAL.md) revisado (`v1.3.10`).

### v1.3.10 (código 24)
- **Revisão jurídica e de conformidade do [`AVISO_LEGAL.md`](./AVISO_LEGAL.md):** detalhamento expresso da natureza independente e não comercial do projeto, titulares de marcas (**Nintendo**, **Sony Interactive Entertainment**, **Sega**, **Amazon**), diferenciação transparente da arquitetura híbrida (`LIBRETRO_3D` local vs. cliente/navegador `WebView` em `ARCADE_WEB`), isenção *as-is* / *as-available*, conformidade com a **LGPD (Lei nº 13.709/2018)** com armazenamento exclusivamente no dispositivo local, canal oficial de notificação e remoção (*Notice & Takedown*) via GitHub Issues e revisão completa das licenças de software de terceiros (`GPLv3`, `GPLv2`, `MIT`, `BSD`, `Apache 2.0`).
- **Sincronização pública e tela "Sobre o App":** alinhamento do resumo legal no `README.md` e da nota discreta na tela **Sobre o App** sem alterar a navegação por controle remoto ou gamepad.

### v1.3.9 (código 23)
- **Navegação completa por gamepad/joystick na vitrine (`HomeActivity` / `HomeGamepadNavigator`):** suporte explícito a eventos de controles (`SOURCE_GAMEPAD` / `SOURCE_JOYSTICK`) para navegar em TVs Android / Google TV e BlueStacks sem depender de mouse, traduzindo D-Pad, HAT e analógico esquerdo (`AXIS_X`/`AXIS_Y`/`AXIS_HAT_X`/`AXIS_HAT_Y`) com deadzone e histerese anti-cascata e mapeando `BUTTON_A` (confirmar) e `BUTTON_B` (voltar) sem alterar o comportamento padrão do controle remoto Fire TV nem o `FireOs6InputCompat`.
- **Pausa automática ao abrir o Menu Rápido no modo 2D Web (`ArcadeWebPlayerActivity` / `ArcadeQuickMenuPauseController`):** o jogo e a WebView passam a pausar automaticamente ao abrir o Menu Rápido e retomam automaticamente ao voltar à partida, respeitando caso o jogador tenha pausado manualmente e mantendo o motor 3D nativo (`LIBRETRO_3D`) 100% isolado.

### v1.3.8 (código 22)
- **Compatibilidade dedicada de controles para Fire OS 6 (`Fire OS 6.7.1.1` / `AFT*`) sem alterar outros dispositivos (`FireOs6InputCompat`):** correção do mapeamento de gamepad (como DualShock 4) em aparelhos Fire TV com Fire OS 6 (API `<= 25`), onde `Select` (`Share`) e `Start` (`Options`) chegavam como eventos equivalentes a `Voltar` / `OK` / `Menu`.
- **Correção cirúrgica nos dois motores (`:player` 3D e `ArcadeWebPlayerActivity` 2D):**
  - No fluxo **3D (PS1 e N64)**, `Select` e `Start` do gamepad passam a acionar diretamente `Select` e `Start` do console durante a partida sem disparar saída ou abrir o Menu Rápido acidentalmente, mantendo `L3 + R3`, `Select + Start` e o controle remoto funcionando normalmente.
  - No fluxo **2D Web (Arcade, SNES e Mega Drive)**, `Select` do gamepad envia ficha/`Select` sem acionar `Voltar`/saída e `Start` envia `Start` com reforço de foco na área do jogo.
- **Isolamento estrito:** o mapeamento padrão permanece 100% idêntico no BlueStacks, Android TV / Google TV e Fire TVs com Fire OS 7 ou superior.

### v1.3.7 (código 21)
- **Correção definitiva de crash nativo (`SIGSEGV`) ao abrir o Menu Rápido no Fire TV (`armeabi-v7a`):** eliminação da atribuição `frameSpeed = 0` durante pausa/saída/troca de disco na `NativePlayerActivity`, que provocava leitura fora dos limites em `LinearResampler::resample` durante callbacks assíncronos do `Oboe` / `AAudio`.
- **Pausa e retomada seguras serializadas na `GLThread` (`EmulationPauseController`):** substituição do zeramento de velocidade por pausa nativa segura (`LibretroDroid.pause()` / `LibretroDroid.resume()` quando o núcleo está pronto, mantendo `frameSpeed >= 1` e `RENDERMODE_WHEN_DIRTY`), preservando integralmente o auto-save preventivo em `slot0.state` e permitindo abrir e fechar o Menu Rápido repetidamente sem encerrar o processo `:player`.
- **Telemetria aprimorada no `RetroPlayerDiag` e `[HomeReturn]`:** registro detalhado das transições de pausa/áudio/renderização e classificação explícita de retornos da sessão na `HomeActivity`.

### v1.3.6 (código 20)
- **Documentação legal, atribuições de código aberto e privacidade (`AVISO_LEGAL.md` / `README.md`):** inclusão do arquivo [`AVISO_LEGAL.md`](./AVISO_LEGAL.md) na raiz com esclarecimentos de projeto independente, marcas registradas, uso responsável, isenção de garantias (*as-is*), política de privacidade (sem login, anúncios ou coleta de dados) e créditos completos de software de terceiros (LibretroDroid, Libretro, PCSX-ReARMed, Mupen64Plus e bibliotecas Android/Kotlin sob GPL, LGPL, MIT e Apache 2.0).
- **Sincronização pública automática:** atualização do workflow de release para publicar também o `AVISO_LEGAL.md` ao lado do `README.md` no repositório público de releases.
- **Transparência discreta na tela "Sobre o App":** inclusão de nota curta e amigável no rodapé do modal **Sobre o App** sem impactar a navegação por D-Pad/controle remoto.

### v1.3.5 (código 19)
- **Eliminação da `NoSuchElementException` ao fechar o player após erro nativo (`NativePlayerActivity`):** substituição da coleta bloqueante `first { ... }` sobre `GLRetroView.GLRetroEvents` por `awaitFirstMatchingEventOrNull` (`firstOrNull { ... }`), com cancelamento explícito das corrotinas de eventos/erros em falhas antecipadas e no `onDestroy()`, evitando encerramentos não tratados na thread principal e timeouts de `Activity`.
- **Diagnóstico claro e limpeza automática para imagens `.ECM` incompatíveis (`EphemeralRomManager` / `DownloadTelemetryFormatter`):** detecção de pacotes extraídos contendo `.bin.ecm` sem imagem de disco pronta (`.cue`/`.bin`, `.chd`, `.pbp` ou `.ccd`/`.iso`), com mensagem objetiva na tela, failover automático quando houver espelho válido e purga automática de slots inválidos antigos no cache preservando os saves intactos.
- **Atualização da fonte do jogo *Driver* (PlayStation 1):** entrada atualizada no catálogo para priorizar o pacote `.7z` compatível hospedado no `archive.org`, mantendo espelho de fallback configurado.

### v1.3.4 (código 18)
- **Auto-save periódico e retomada automática de partida após queda (`NativePlayerActivity` / `SaveStateCoordinator`):** além do auto-save preventivo ao abrir o Menu Rápido e em alertas de memória baixa, o player agora salva automaticamente em segundo plano a cada 2 minutos e meio durante a partida ativa (`slot0.state`, sem sobrescrever o Save State manual em `slot1.state`) e restaura automaticamente o último estado salvo ao reabrir o jogo após encerramento inesperado (com trava anti-loop em caso de falha).
- **Diagnóstico por dispositivo no `logcat` (`PlayerDiagnostics`):** inclusão da identificação do ambiente/modelo (`FIRE_TV`, `EMULATOR_PC` ou `ANDROID_TV`) nos registros de ciclo de vida, abertura do Menu Rápido e retorno ao catálogo para facilitar a análise em aparelhos reais.
- **Extração `.7z` com I/O mais eficiente sem travar a tela:** acumulação contígua em buffer de escrita (`512 KB`) na extração nativa (`libarchive`), gravação com `BufferedOutputStream` no extrator Java de contingência e coalescência das atualizações de progresso na UI para ROMs grandes (~500–700+ MB) no Fire TV.
- **Atualizador OTA 100% funcional de primeira (`AppUpdateManager` / `HomeActivity`):** sincronização explícita em disco (`flush` + `fd.sync`), validação do arquivo APK pronto antes de iniciar o instalador e persistência do APK pendente quando for necessário autorizar *"Instalar apps desconhecidos"*, retomando a instalação automaticamente ao voltar para o app sem precisar repetir a atualização.
- **Cabeçalho e tela "Sobre" atualizados:** retorno discreto da assinatura `por Rodrigo Ferreira` no topo da vitrine e renovação da tela **Sobre o App** com guia simples e amigável para uso direto na TV.

### v1.3.3 (código 17)
- **Correção definitiva de encerramento ao abrir o Menu Rápido no PS1 (`NativePlayerActivity` / `GlThreadSafeExecutor`):** eliminação de chamadas bloqueantes sem tratamento de erro na `GLThread` do LibretroDroid (`serializeState`, `serializeSRAM`, `unserializeState`, `availableDisks`, `reset`) por meio de executor isolado com `try/catch` e timeout limitado, impedindo que falhas nativas de serialização ou concorrência derrubem o processo `:player`.
- **Pausa/retomada segura na `GLThread` e blindagem do auto-save preventivo:** envio assíncrono de pausa de áudio e velocidade de quadros dentro da `GLThread` ao abrir o Menu Rápido, atraso de estabilização (`250 ms`) e verificação de folga de memória antes de capturar estado temporário, cancelamento seguro em `onPause` (removendo chamadas tardias em `onStop`) e proteção automática contra reincidência caso uma captura nativa anterior tenha falhado.
- **Diagnóstico estruturado no `logcat` (`RetroPlayerDiag`):** registro claro de cada etapa da abertura do Menu Rápido, execução do save preventivo, ciclo de vida e retornos da sessão para diagnóstico rápido no Fire TV sem expor dados sensíveis.

### v1.3.2 (código 16)
- **Estabilidade do Menu Rápido no PlayStation 1 (`NativePlayerActivity` / `QuickMenuStateController`):** eliminação de chamadas JNI repetidas, atualizações assíncronas de layout e animações de elevação por foco durante a navegação com D-Pad/controle, pausa limpa da renderização (`RENDERMODE_WHEN_DIRTY`) sem recriar a superfície OpenGL ES e interceptação determinística de eventos de botão/analógico para evitar vazamento ou fechamento intermitente no Fire TV.
- **Auto-save preventivo e recuperação segura (`SaveStateCoordinator`):** disparo assíncrono não-bloqueante de salvamento preventivo de Memory Card e estado temporário dedicado (`slot0.state`) ao abrir o Menu Rápido, antes de trocas/reinicialização e em alertas de memória baixa (`onTrimMemory`/`onLowMemory`), preservando intacto o Save State manual (`slot1.state`) e oferecendo recuperação automática após encerramento inesperado.
- **Persistência e validação de integridade de ROMs extraídas (`EphemeralRomManager`):** retenção automática da ROM extraída em área persistente protegida contra limpeza de cache do sistema (`filesDir/kept_rom/`) com validação de `.cue`, `.bin` e `.m3u`, permitindo retomar o jogo instantaneamente sem baixar nem descompactar novamente após queda de processo.

### v1.3.1 (código 15)
- **Redesenho limpo e simétrico do cabeçalho superior (`HomeActivity`):** título principal **RetroConsole 3D TV** isolado à esquerda, remoção da assinatura solta e do selo de cache do topo (movidos para o modal **Sobre** com a versão do app) e alinhamento exato da barra de busca e dos botões **Aleatório**, **Atualizar** e **Sobre** à borda direita da grade de cards.
- **Cápsula compacta de retomada:** substituição da faixa dupla de retomada e avisos redundantes (`Sem save`) por um bloco único e discreto exibido somente quando existe partida recente ou save disponível para retomar.
- **Hierarquia clara entre plataformas e gêneros:** abas principais ordenadas com rótulos concisos (**Todos**, **Favoritos**, **Recentes**, **Com Save**, **PS1**, **N64**, **Arcade**, **SNES**, **Mega Drive**) e chips de gênero mais sutis e compactos na segunda linha, liberando mais área vertical para as capas e preservando `clipToPadding="false"`/`clipChildren="false"`, margens confortáveis nas extremidades e reset determinístico de rolagem na navegação via controle remoto.

### v1.3.0 (código 14)
- **Seleção inteligente de fonte por velocidade (*Speed Probe* leve):** quando há mais de uma fonte disponível para o jogo/disco, o downloader mede rapidamente latência (TTFB) e taxa inicial em uma janela curta limitada (até 256 KB, sem baixar arquivos inteiros duplicados) e elege automaticamente o espelho com melhor desempenho efetivo. Se houver apenas uma fonte, o download inicia direto sem atraso.
- **Monitoramento contínuo e troca automática em queda severa de banda:** durante a transferência, a velocidade é avaliada em janela deslizante; caso caia abaixo do limiar crítico (`0,5 MB/s` por janela contínua com volume relevante pendente) e exista espelho alternativo, o downloader limpa o arquivo parcial lento e alterna automaticamente para a próxima fonte (`SWITCHING_SOURCE`), atualizando `Content-Length`, velocidade, ping e ETA no modal, com trava anti-loop.

### v1.2.2 (código 13)
- **Tamanho dinâmico real via `Content-Length` durante o download:** assim que a resposta binária final do servidor informa `Content-Length > 0` (em links primários, de fallback ou Google Drive), o downloader recalibra automaticamente barra de progresso, texto `Baixado / Total`, porcentagem, tempo restante e o subtítulo do modal de download (`PLATAFORMA • XX,X MB • EXT`), mantendo fallback seguro para a estimativa do catálogo quando o servidor omitir `Content-Length` (`chunked`).
- **Persistência leve do tamanho real descoberto (`UserPrefsRepository`):** o tamanho real retornado pelo servidor passa a ser salvo localmente por jogo/disco para que os cards da grade e futuras aberturas do modal exibam automaticamente o tamanho exato atualizado mesmo após trocas de espelho.

### v1.2.1 (código 12)
- **Substituição de `.rar` problemáticos no PlayStation 1 por `.7z` verificados (`archive.org`):** atualização dos links primários de *Colin McRae Rally 2.0*, *MediEvil*, *Tomb Raider II: Starring Lara Croft* e *World Soccer Jikkyou Winning Eleven 4* para arquivos `.7z` do `archive.org`, preservando os respectivos espelhos de fallback do `lolroms.com`.
- **Proteção contra expiração de URLs temporárias (`Fear Effect 2: Retro Helix` e catálogo geral):** detecção automática de tokens assinados expirados (`expires=`/`sig=`) antes da requisição, acionando imediatamente o fallback automático (`lolroms.com`, incluindo a sequência de 4 discos) em caso de expiração, erro HTTP ou falha no Google Drive sem erro fatal para o jogador.

### v1.2.0 (código 11)
- **Nova base primária verificada de PlayStation 1 com fallback automático:** atualização dos 135 jogos de PS1 para priorizar espelhos verificados (`downloads.retrostic.com`, `archive.org` e Google Drive) mantendo automaticamente os links originais do `lolroms.com` como fallback transparente (e como fonte exclusiva em *WipEout 3* e *WipEout XL*), com regiões (`USA`, `Europe`, `Japan`, `Brazil`) e tamanhos estimados atualizados.
- **Conclusão de multi-discos e pacotes consolidados com failover inteligente:**
  - Adição dos discos faltantes de *Parasite Eve* (Discos 1 e 2 USA) e *Parasite Eve II* (Discos 1 e 2 Europe).
  - Suporte aos pacotes consolidados de *Tales of Destiny II*, *Thousand Arms* e *Fear Effect 2: Retro Helix* (PT-BR via Google Drive, ~1,96 GB) com fallback automático para a sequência de discos individuais do `lolroms.com` e geração ordenada da playlist `.m3u` (Discos 1 a 4).
  - Atualização das versões principais Europe (com fallback automático em USA) nos títulos *Colin McRae Rally 2.0*, *Command & Conquer: Red Alert Retaliation*, *Final Fantasy VII*, *MediEvil*, *Resident Evil 3: Nemesis*, *Tomb Raider II: Starring Lara Croft* e *Tony Hawk's Pro Skater 3*.
- **Suporte nativo a `.rar` (RAR4 e RAR5) via `libarchive` e Google Drive reforçado:** novo extrator nativo em C/C++ para os 5 títulos `.rar` de PS1 com verificação automática de assinatura binária por candidato, confirmação aprimorada de arquivos grandes no Google Drive e failover transparente em caso de erro HTTP, HTML inesperado, cota excedida ou arquivo corrompido.

### v1.1.3 (código 10)
- **Ajuste de bordas e rolagem da barra de categorias (`Mega Drive (57)`):** calibração do preenchimento lateral em `1080p` e `720p`, `clipToPadding="false"`/`clipChildren="false"` nos containers internos e cálculo determinístico de rolagem horizontal (`computeHorizontalScrollTarget`), garantindo que `Mega Drive (57)` e as pílulas extremas não sejam espremidas nem cortadas ao navegar pelo D-Pad.
- **Fronteira rígida da grade e reset determinístico ao trocar categorias:** isolamento visual entre cabeçalho/filtros (`llHeaderAndFilters`) e a área da grade (`gridContainer` com `clipChildren="true"` e `clipToPadding="true"`), interrompendo rolagens residuais (`stopScroll`, `scrollToPositionWithOffset(0, 0)`) e zerando deslocamentos em `GameCardAdapter` sempre que o usuário alterna entre `Todos`, `Recentes`, `Com Save`, `PS1`, `N64`, `Arcade`, `SNES` ou `Mega Drive`.
- **Reconciliação limpa de foco e resumo no cabeçalho:** atualização sem encavalamento para o título selecionado e linha de contagem/resumo em filtros pequenos (como `Com Save`).

### v1.1.2 (código 9)
- **Acesso rápido a busca e filtros durante a rolagem (`HomeActivity`):** adição do painel modal **Busca e Filtros Rápidos** (atalhos `Menu`, `L2` ou `F1`), barra flutuante não-intrusiva ao rolar a grade (**Buscar**, **Filtros**, **↑ Topo**), foco rápido na pesquisa (`Busca`, `/` ou `F3`) e retorno instantâneo ao topo/filtros via botão **Voltar** quando rolado para baixo, preservando foco D-Pad previsível.
- **Ajuste horizontal na barra de filtros (`Mega Drive (57)`):** correção de recorte, preenchimento final e rolagem suave nas faixas de abas e chips para evitar estouro ou colisão na borda direita da TV.
- **Maior aproveitamento de área das capas nos cards:** redução de folgas externas/internas nos cards com ampliação da moldura de capa para `168dp`, destacando melhor capas verticais/quadradas (PS1) e horizontais (N64, Arcade, SNES e Mega Drive) mantendo `fitCenter` sem cortes.

### v1.1.1 (código 8)
- **Correção definitiva de corrupção de imagem e tela preta no Nintendo 64 ao trocar Qualidade Visual:** bloqueio de mutações OpenGL ES em tempo de execução no núcleo `mupen64plus_next` (GLideN64), salvando imediatamente o novo perfil (`Imagem Nítida (HD)`, `TV de Tubo (Retrô)` ou `Modo Leve`) com aviso claro no Menu Rápido para aplicar ao reabrir o jogo.
- **Recriação limpa da sessão no botão "Reiniciar Jogo" (N64):** caso o jogador altere a qualidade visual durante uma partida de Nintendo 64 e clique em **Reiniciar Jogo**, a `NativePlayerActivity` grava o SRAM com segurança e recria o contexto OpenGL limpo já com o novo perfil (preservando a ROM extraída em cache).
- **Troca instantânea preservada no PlayStation 1:** o núcleo `pcsx_rearmed` mantém 100% intacta a aplicação imediata de shader e variáveis NEON durante o jogo.

### v1.1.0 (código 7)
- **Integração completa do motor WebView e catálogo RetroArcade TV (630 jogos no total):** unificação dos **200 clássicos 2D** (**82 Arcade**, **61 SNES** e **57 Mega Drive**, com capas locais PNG e badge `ONLINE`) aos **430 jogos 3D** (**295 N64** e **135 PS1**), com novas abas de filtro na tela inicial mantendo gêneros e filtro `2 Jogadores` para todo o catálogo.
- **Execução 100% isolada por motor (`EngineType.LIBRETRO_3D` vs. `EngineType.ARCADE_WEB`):**
  - **PS1 e N64 (3D):** mantêm fluxo completo sob demanda com Google Drive API v3, `.7z` via `libarchive`, cache `active_rom/` vs. `kept_rom/`, detecção estrita de saves reais, analógico PS1 e perfis gráficos (`Imagem Nítida HD`, `TV de Tubo`, `Modo Leve`).
  - **Arcade, SNES e Mega Drive (2D Online):** executam direto na `ArcadeWebPlayerActivity` (`ArcadeWebView` + `ArcadeDomCleanerScript` + `ArcadeAdBlocker`), sem ocupar cache de ROMs no Fire TV, com checagem prévia de conexão à internet, suporte Bluetooth DualShock 4 para 2 jogadores e Menu Rápido próprio com proteção contra saída acidental (`Voltar` 2x).

### v1.0.5 (código 6)
- **Capas sem corte nos cards da grade (`HomeActivity`):** padronização dos cards do catálogo com enquadramento proporcional (`fitCenter` + `adjustViewBounds`) dentro de moldura escura arredondada harmonizada ao modal de download, preservando integralmente capas de PlayStation 1 (incluindo a faixa lateral "PlayStation") e de Nintendo 64 sem cortes ou distorção.
- **Badges organizadas fora da arte:** indicadores de plataforma (`PS1`/`N64`), multiplayer (`2P`), save (`SAVE`), favorito (`★`), tamanho (`MB`), multi-disco (`CDs`) e cache (`EM CACHE`) reposicionados em faixas superior e inferior dedicadas, mantendo alinhamento uniforme por linha e rolagem fluida na grade de 430 jogos.

### v1.0.4 (código 5)
- **Polimento do Modo Leve no Fire TV:** `Modo Leve (Mais Rápido)` passa a combinar resolução interna `1x` com suavização nítida (`ShaderConfig.Sharp`), mantendo os 60 FPS e reduzindo serrilhados em TVs Full HD.
- **Rótulos e mensagens simples no Menu Rápido:** modos renomeados para **Qualidade: Imagem Nítida (HD)**, **Qualidade: TV de Tubo (Retrô)** e **Qualidade: Modo Leve (Mais Rápido)**, com confirmações diretas em linguagem acessível ao jogador (sem jargões técnicos).
- **Documentação atualizada:** guia oficial alinhado aos novos nomes e sincronizado automaticamente no repositório público de releases.

### v1.0.3 (código 4)
- **Perfis de Qualidade Visual e Upscaling leve para Fire TV:** inclusão de 3 perfis gráficos (`Aprimorado HD • Recomendado` como padrão inicial, `Retrô Tubo • CRT Leve` e `Padrão • Desempenho Máximo`) com NEON 2x no PS1 (`pcsx_rearmed_neon_enhancement_enable`), resolução 2x (`640x480`/`960x540`) no N64 e shaders leves (`ShaderConfig.Sharp`, `ShaderConfig.CRT` e `ShaderConfig.Default`), sem reduzir o tamanho da imagem na TV nem sacrificar os 60 FPS.
- **Seletor em tempo real no Menu Rápido:** botão `Qualidade Visual` navegável por D-Pad/DualShock 4 no Menu Rápido com aplicação instantânea de shader via fila GL, sincronização entre `:player` e catálogo e persistência automática.
- **Documentação atualizada:** detalhamento dos perfis visuais no `README.md` e sincronização contínua com o repositório público de releases.

### v1.0.2 (código 3)
- **Analógicos completos no PS1 (`pcsx_rearmed`):** ativação nativa do modo DualShock/Analógico para Portas 1 e 2 combinada com espelhamento do Analógico Esquerdo para D-Pad (`deadzone 0.40f` e histerese `0.30f`) exclusivamente no PS1, preservando o Nintendo 64 inalterado.
- **Atalhos seguros no Menu Rápido:** remoção definitiva de `L1 + R1` (evitando abertura acidental em jogos de futebol/ação) e adoção de `L3 + R3`, `Select + Start` e `Voltar`, com atualização do HUD e do guia visual de comandos.
- **Verificação silenciosa periódica OTA:** checagem em segundo plano na abertura e ao retornar ao catálogo (cooldown de 30 minutos) exibindo indicador discreto `• Atualizar (vX.Y.Z)` no cabeçalho sem mover o foco do D-Pad.
- **Resumo compacto de retomada:** exibição discreta no cabeçalho do último jogo jogado com status estrito de save real e botão rápido **Retomar**, mantendo os 430 cards da grade leves.

### v1.0.1 (código 2)
- **Enquadramento proporcional das capas:** ajuste visual do modal de download e extração `.7z` com `fitCenter` + `adjustViewBounds` e moldura arredondada escura (`14dp`), exibindo todas as 430 capas sem cortes nem esticamento.

### v1.0.0 (código 1)
- **Versão inicial de produção:** motor nativo LibretroDroid (`pcsx_rearmed` e `mupen64plus_next`) em processo isolado `:player`.
- **Biblioteca completa:** 430 jogos (295 N64 + 135 PS1, incluindo 24 títulos multi-disco PS1) com 430 capas embutidas e download via Google Drive API v3 / `.7z`.
- **Extração nativa e blindagem:** descompactação `.7z` acelerada via `libarchive` com telemetria completa em tempo real, limpeza automática de `.7z` corrompidos, cache inteligente (`active_rom/` vs. `kept_rom/`), detecção estrita de saves reais e sistema de atualização OTA com validação `SHA-256`.

---

## Aviso Legal e Licenças

- **Projeto independente e não comercial:** o **RetroConsole 3D TV** é gratuito, sem fins lucrativos e não possui vínculo, patrocínio ou afiliação com **Nintendo**, **Sony Interactive Entertainment**, **Sega**, **Amazon** ou demais titulares de marcas, artes e títulos exibidos para catalogação informativa.
- **Arquitetura híbrida e uso responsável:** no modo 3D (`LIBRETRO_3D`), atua apenas como interface e ambiente local de execução (`LibretroDroid`), cabendo ao usuário utilizar apenas cópias de segurança (ROMs/ISOs) e BIOS com direito legítimo de uso; no modo 2D online (`ARCADE_WEB` / `WebView`), atua somente como cliente de visualização sem hospedar, controlar ou garantir conteúdos de terceiros.
- **Fornecimento *as-is* / *as-available* e LGPD (Lei nº 13.709/2018):** disponibilizado no estado em que se encontra, sem garantias contínuas de compatibilidade ou preservação contra perda de *save states*/dados locais; sem login, anúncios, rastreadores ou coleta de dados pessoais (saves, favoritos e preferências ficam apenas no dispositivo local; conexões restritas a OTA e recursos solicitados pelo usuário).
- **Notificação e remoção (*Notice & Takedown*) e código aberto:** solicitações fundamentadas de titulares podem ser enviadas via [Issues do repositório público](https://github.com/rfernandes0375/RetroConsole-3D-TV-Releases/issues). Utiliza **LibretroDroid** (GPLv3), **Libretro** (MIT), **PCSX-ReARMed** (GPLv2), **Mupen64Plus** (GPLv2), **libarchive** (BSD / Apache 2.0) e bibliotecas **AndroidX / Kotlin / OkHttp / Coroutines** (Apache 2.0).

Consulte todos os detalhes, termos e atribuições completas em [`AVISO_LEGAL.md`](./AVISO_LEGAL.md).
