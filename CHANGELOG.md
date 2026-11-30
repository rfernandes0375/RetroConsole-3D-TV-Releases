# Changelog

Todas as mudanças notáveis do **RetroConsole 3D TV** estão documentadas neste arquivo.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e preserva o identificador de versão e `versionCode` de cada build publicado.

---

## Versões Publicadas

### v1.3.29 (código 43)
- **DRIVE_API_KEY deixa de ser obrigatória no CI/Release:**
  - Como N64 e PS1 são 100% links diretos HTTPS, a chave do Google Drive foi removida da validação de segredos e dos passos de build do GitHub Actions (`ci.yml` / `release.yml`). O app segue compilando com chave vazia e mantém o fallback Drive apenas para overrides manuais de `rom_sources.json`.

### v1.3.28 (código 42)
- **Correção crítica na preservação de capas do N64 (`DriveFolderSync` / `HomeActivity`):**
  - Desativada a consulta em segundo plano a pastas legadas do Google Drive no `DriveFolderSync.syncFolders` (já que 100% dos catálogos N64 e PS1 agora utilizam links diretos HTTPS de alta velocidade).
  - Blindado o `DriveFolderSync.mergeWithEmbeddedCatalog` para recuperar e preservar o `coverAssetPath` original caso algum item remoto sem capa seja processado, eliminando o problema em que as capas de N64 sumiam ao abrir o app.

### v1.3.27 (código 41)
- **Migração completa do catálogo Nintendo 64 para links diretos HTTPS de alta velocidade:**
  - 100% dos 296 jogos de N64 migrados para URLs diretas `.7z` hospedadas em CDN de alta velocidade (`lolroms.com`) com espelhos de contingência `.zip` (`retrostic.com`).
  - Fim da dependência de Google Drive e de `DRIVE_API_KEY` para o N64: downloads paralelos em 4 conexões (`SegmentedRangeDownloader`), livres de limites de cota e sem páginas de confirmação de vírus.

### v1.3.26 (código 40)
- **Enquadramento do N64 sem faixas de ruído nas bordas (`CoreConfig` / `NativePlayerActivity`):**
  - Ativado o corte de *overscan* do núcleo `mupen64plus_next` (topo/base 10 e laterais 8 pixels nativos) e zoom sutil de 2% (`resolveSurfaceScale`) apenas no N64, eliminando as faixas com artefatos em jogos como *Star Fox 64* sem cortar HUD/textos. O PS1 permanece idêntico e nada é alterado no OpenGL em tempo de execução.
- **Novo jogo no catálogo N64:** *Super Mario 64 (USA)* (`.7z`, com espelho de contingência e capa embutida), totalizando 296 jogos N64 e 431 jogos 3D.

### v1.3.25 (código 39)
- **Correção da verificação de assinatura OTA no Android 9–11 / Fire OS 7–8 (`AppUpdateManager`):**
  - Correção do falso positivo *"Assinatura do APK divergente"* no OTA causado pelo bug do `getPackageArchiveInfo(..., GET_SIGNING_CERTIFICATES)` em API 28–30 (`signingInfo == null`).
  - Passa a combinar `GET_SIGNING_CERTIFICATES | GET_SIGNATURES` e usar a cadeia `apkContentsSigners` → `signingCertificateHistory` → `signatures` → leitura X.509 direta via `JarFile` validado, mantendo o bloqueio estrito contra APKs de certificado diferente.

### v1.3.24 (código 38)
- **Publicação OTA atômica e idempotente (`.github/workflows/release.yml`):**
  - Alteração de `cancel-in-progress: false` para não interromper publicações em andamento, criação/reuso da release em `--draft`, upload idempotente de `RetroConsole3D-FireTV.apk` e `version.json`, validação automática de existência e tamanho via `--json assets` e promoção atômica final com `--draft=false --latest`.
- **Tela de primeiro uso, painel Sobre unificado e guia de Clássicos 2D Online (`AppAboutInfo` / `HomeActivity` / `UserPrefsRepository`):**
  - Atualização do `AppAboutInfo` diferenciando com clareza **Jogos 3D (PS1 e N64)** (*Menu Rápido* via `L3+R3`/`Select+Start`/`Menu`/`Voltar`, DualShock/Digital no PS1, troca de disco, auto-saves e Manter no Cache) de **Clássicos 2D Online (Arcade, SNES e Mega Drive)** (execução online sem ocupar espaço, *Menu 2D* via `Menu`/`L1+R1`/`L3+R3`/`Select+Start`, `Voltar 2×` para sair, Cursor Virtual TV, Trocar `P1 ↔ P2`, Modo Leve GPU, Volume/Cheats).
  - Exibição automática única desse guia na primeira abertura do aplicativo (sem bloquear retomada de OTA pendente e com rolagem vertical por D-Pad), permanecendo acessível a qualquer momento no botão **Sobre**.
- **Documentação alinhada (`README.md`):**
  - Adição da seção dedicada de controles e recursos do Menu 2D para **Clássicos 2D Online (Arcade, SNES e Mega Drive)**.

### v1.3.23 (código 37)
- **Modularização interna do pipeline de ROMs (`EphemeralRomManager`):**
  - Divisão da antiga classe monolítica (~3.380 linhas) em componentes coesos com grafo de dependências estritamente acíclico: [`RomCacheStore`](app/src/main/java/com/retroconsole3d/tv/data/RomCacheStore.kt) (caches `active_rom/` e `kept_rom/`, saves, validações e limpeza), [`RomArchiveExtractor`](app/src/main/java/com/retroconsole3d/tv/data/RomArchiveExtractor.kt) (`.7z`/`.rar`/`.zip`, `.ecm`, validação de cabeçalho e proteção anti Zip-Slip) e [`RomDownloadClient`](app/src/main/java/com/retroconsole3d/tv/data/RomDownloadClient.kt) (HTTP/HTTPS, Drive, `SpeedProbe` e coordenação com `SegmentedRangeDownloader`), preservando `EphemeralRomManager` como fachada compatível.
- **Documentação técnica (`docs/ARCHITECTURE.md`) e suíte de testes por domínio:**
  - Criação do documento [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) com visão de processos (`Main` vs. `:player`), **mapa de threading (`UI` / `IO` / `GLThread` / `Oboe`)**, ciclo de vida de caches/saves e ADRs.
  - Renomeação dos testes `Wave*Test` para nomes orientados ao comportamento (`ArcadeAndDiscValidationContractTest`, `WebViewHardeningAndOtaDelegationTest` e `R8ReleaseMinificationRulesTest`) e adição da suíte [`RomStorageModularizationTest`](app/src/test/java/com/retroconsole3d/tv/RomStorageModularizationTest.kt).

### v1.3.22 (código 36)
- **Aceleração de downloads PS1 e seleção inteligente de espelhos (`SpeedProbe` / `SegmentedRangeDownloader`):**
  - Correção do *Speed Probe* (`512 KB`, orçamento preservado em `4,0 s`): medição do throughput sobre a transferência do corpo após o TTFB e desempate suave (`TTFB_TIEBREAKER_SCALE_MS = 10_000.0`), evitando que CDNs frias de alta banda (`downloads.retrostic.com`) percam para espelhos com TTFB menor porém limitados em velocidade.
  - Elevação do gatilho de troca automática por lentidão sustentada (`SlidingWindowSpeedMonitor`) de `512 KB/s` para `1,5 MB/s` quando há espelho alternativo disponível.
  - Novo `SegmentedRangeDownloader`: download paralelo adaptativo com **4 conexões HTTP `Range`** para fontes diretas `>= 16 MB` que respondem `206 Partial Content` com velocidade abaixo de `8 MB/s` (incluindo fontes únicas), mantendo recuo automático para conexão simples caso o servidor não suporte `Range` ou limite requisições (`429`/`503`).
- **Catálogo PS1 (`Tales of Destiny II` e `Thousand Arms`):**
  - Migração para pacotes individuais por disco no `lolroms.com` (3 discos em *Tales of Destiny II* e 2 discos em *Thousand Arms*), eliminando o gargalo de `0,1 MB/s` dos arquivos consolidados anteriores.

### v1.3.21 (código 35)
- **Endurecimento OTA (`AppUpdateManager` / `HomeOtaUpdateController`) e backup Android:**
  - Exigência estrita de esquema `https://` em `apkUrl` tanto no `parseManifestJson` quanto antes do download em `downloadAndVerifyApk` (permitindo loopback apenas em testes unitários explícitos).
  - Verificação da assinatura do APK baixado (`verifyApkSigningCertificateMatchesInstalledApp`) contra o certificado do app instalado antes de acionar o instalador do sistema ou retornar da permissão de fontes desconhecidas.
  - Desativação explícita de backup automático (`android:allowBackup="false"` no `AndroidManifest.xml`).
- **Padronização de build, análise estática e CI/CD:**
  - Adoção de **Gradle Version Catalog** (`gradle/libs.versions.toml`) e integração do **Detekt** (`config/detekt/detekt.yml`) à suíte de verificação contínua.
  - Novo workflow de integração contínua (`.github/workflows/ci.yml`) executando testes unitários, `detekt` e `lintDebug` em pull requests.
  - Reforço no pipeline de release (`.github/workflows/release.yml`): execução obrigatória de `detekt` e `lintDebug` antes do APK Release, arquivamento privado de `mapping.txt` do R8, bloqueio contra sobrescrita acidental de tag já publicada e sincronização automática do `CHANGELOG.md`.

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
