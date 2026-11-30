# RetroConsole 3D TV

Aplicativo nativo para **Android TV** e **Amazon Fire TV**, desenvolvido por **Rodrigo Ferreira**, reunindo **630 clássicos** de **PlayStation 1 (PS1)**, **Nintendo 64 (N64)**, **Arcade**, **Super Nintendo (SNES)** e **Mega Drive** com interface desenhada para controle remoto (D-Pad) e controles Bluetooth (como DualShock 4 e gamepads padrão Android).

> **Download direto da versão mais recente (`v1.3.25`):**  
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
  - **Clássicos 3D (430 títulos):** **295 de Nintendo 64** e **135 de PlayStation 1** (incluindo **26 jogos multi-disco** de 2, 3 e 4 CDs).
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

#### Clássicos 2D Online (Arcade, SNES e Mega Drive)

Como os clássicos 2D usam o motor Web ad-free integrado (`ArcadeWebView`) em vez do `:player` 3D, os atalhos e recursos do menu são próprios:

| Ação / Recurso | Controle (Gamepad / Controle Remoto) | Teclado / Emulador |
| :--- | :--- | :--- |
| **Iniciar / Focar / Ação** | Cruz (`✕`) / `Enter` | `Z` / `Enter` / `Espaço` |
| **Coin / Select** | `Share` ou `L3` | `Shift Dir.` |
| **Start** | `Options` / `Start` | `Enter` |
| **Abrir / Fechar Menu 2D** | **`Menu`**, **`L1 + R1`**, `L3 + R3` ou `Select + Start` | `F1` ou `Menu` |
| **Sair ao Catálogo** | Pressione **`Voltar` 2×** (confirmação dupla) | `Esc` / `Back` 2× |
| **Recursos exclusivos do Menu 2D** | **Cursor Virtual TV**, **Trocar `P1 ↔ P2`**, **Modo Leve (GPU)**, **Volume/Mudo**, **Galeria de Estados**, **Proporção `16:9`/`4:3`**, **Cheats** e **Barra do Emulador** | D-Pad + OK |

---

## Histórico de Versões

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
  - Combinação das flags `GET_SIGNING_CERTIFICATES` e `GET_SIGNATURES` ao consultar certificados de APKs baixados, contornando o bug do `PackageManager` em API 28–30 que retornava `signingInfo == null` e bloqueava falsamente o OTA com erro *"Assinatura do APK divergente"*.
  - Cadeia segura de extração (`apkContentsSigners` → `signingCertificateHistory` → `signatures` → leitura direta dos certificados X.509 do APK via `JarFile` validado), garantindo bloqueio real apenas quando o certificado for de fato diferente.

### v1.3.24 (código 38)
- **Publicação OTA atômica e idempotente (`.github/workflows/release.yml`):**
  - Desativação de cancelamento no meio da publicação (`cancel-in-progress: false`), criação/reuso da release em rascunho oculto (`--draft`), envio dos assets (`RetroConsole3D-FireTV.apk` e `version.json`), conferência automática dos tamanhos via `--json assets` e promoção final atômica (`--draft=false --latest`).
- **Guia de primeiro uso, painel Sobre atualizado e documentação 2D Online (`AppAboutInfo` / `HomeActivity` / `README.md`):**
  - Exibição automática única na primeira abertura (persistida em `UserPrefsRepository` e reabrível a qualquer momento em **Sobre**) diferenciando explicitamente **Jogos 3D (PS1 e N64)** de **Clássicos 2D Online (Arcade, SNES e Mega Drive)**, inclusive atalhos (`L3+R3`/`Select+Start` vs. `Menu`/`L1+R1`, `Voltar 2×`), Cursor Virtual TV, Trocar `P1 ↔ P2`, cache, saves e aviso legal.
  - Alinhamento do `README.md` com a tabela completa de controles e recursos dos Clássicos 2D Online.

> Para o histórico completo de todas as versões anteriores (`v1.0.0` a `v1.3.24`), consulte o [`CHANGELOG.md`](./CHANGELOG.md).

---

## Aviso Legal e Licenças

- **Projeto independente e não comercial:** o **RetroConsole 3D TV** é gratuito, sem fins lucrativos e não possui vínculo, patrocínio ou afiliação com **Nintendo**, **Sony Interactive Entertainment**, **Sega**, **Amazon** ou demais titulares de marcas, artes e títulos exibidos para catalogação informativa.
- **Arquitetura híbrida e uso responsável:** no modo 3D (`LIBRETRO_3D`), atua apenas como interface e ambiente local de execução (`LibretroDroid`), cabendo ao usuário utilizar apenas cópias de segurança (ROMs/ISOs) e BIOS com direito legítimo de uso; no modo 2D online (`ARCADE_WEB` / `WebView`), atua somente como cliente de visualização sem hospedar, controlar ou garantir conteúdos de terceiros.
- **Fornecimento *as-is* / *as-available* e LGPD (Lei nº 13.709/2018):** disponibilizado no estado em que se encontra, sem garantias contínuas de compatibilidade ou preservação contra perda de *save states*/dados locais; sem login, anúncios, rastreadores ou coleta de dados pessoais (saves, favoritos e preferências ficam apenas no dispositivo local; conexões restritas a OTA e recursos solicitados pelo usuário).
- **Notificação e remoção (*Notice & Takedown*) e código aberto:** solicitações fundamentadas de titulares podem ser enviadas via [Issues do repositório público](https://github.com/rfernandes0375/RetroConsole-3D-TV-Releases/issues). Utiliza **LibretroDroid** (GPLv3), **Libretro** (MIT), **PCSX-ReARMed** (GPLv2), **Mupen64Plus** (GPLv2), **libarchive** (BSD / Apache 2.0) e bibliotecas **AndroidX / Kotlin / OkHttp / Coroutines** (Apache 2.0).

Consulte todos os detalhes, termos e atribuições completas em [`AVISO_LEGAL.md`](./AVISO_LEGAL.md).
