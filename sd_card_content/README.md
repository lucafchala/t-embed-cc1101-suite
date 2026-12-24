# sd_card_content/

**Copie o conteúdo desta pasta (os arquivos e subpastas, não a pasta em si)
para a raiz de um cartão microSD FAT32** e insira na placa antes de ligá-la
com o Bruce já instalado (via Launcher).

> ⚠️ **FAT32 vs exFAT**: cartões acima de 32GB costumam vir formatados de
> fábrica em exFAT, que o Bruce/ESP32 não monta — a placa liga mas não
> enxerga o cartão, sem erro claro. Reformate em FAT32 antes de copiar o
> conteúdo (no Windows, use uma ferramenta como o
> [guiformat](http://ridgecrop.co.uk/index.htm?guiformat.htm), já que o
> formatador padrão recusa FAT32 acima de 32GB; no Linux/macOS,
> `mkfs.vfat -F 32`).

> Apesar do nome da pasta (herdado da placa alvo deste repositório), quase
> todo o conteúdo aqui é **genérico do Bruce** — funciona em qualquer placa
> rodando o firmware, não só no T-Embed CC1101. As únicas exceções são
> `themes/` e eventuais imagens de boot, que podem depender da resolução de
> tela específica de cada placa.

## Visão geral

| Subpasta | Arquivos | Conteúdo |
|---|---|---|
| [`ir/`](#ir) | 16.987 | Banco IR completo (oficial + extras), por categoria/marca/modelo |
| [`rf/`](#rf) | 15.889 | Banco Sub-GHz completo (oficial + extras), por categoria/marca/modelo |
| [`universal_ir/`](#universal_ir) | 7 | Dado complementar do recurso "Universal Remote" do Bruce (ainda não implementado) |
| [`badusb_ducky_scripts/`](#badusb_ducky_scripts) | 3 | Payloads Ducky Script oficiais |
| [`badusb_extra_payloads/`](#badusb_extra_payloads) | 3.201 | Payloads BadUSB extras |
| [`nfc/`](#nfc) | 8.159 | Tags NFC/RFID (Amiibo, Tonies, dicionários Mifare, tags de brincadeira, comunidade, Skylanders/LEGO) |
| [`themes/`](#themes) | 410 | Temas de interface |
| [`wifi_portals/`](#wifi_portals) | 331 | Templates de simulação de captura de credencial (captive portal) |
| [`interpreter_js_apps/`](#interpreter_js_apps) | 75 | Apps/scripts para o interpretador JS do Bruce |
| [`music_rtttl/`](#music_rtttl) | 11.195 | Músicas em formato RTTTL (texto `.txt`) para o player de áudio do Bruce |
| [`pwnagotchi/`](#pwnagotchi) | 1 | Rostos/nomes de spam pro PwnGrid do modo Pwnagotchi do Bruce |
| [`reverseshell/`](#reverseshell) | 1 | Doc de uso do Reverse Shell / BruceC2 embutido no Bruce |
| [`ssid_list/`](#ssid_list) | 2 | Lista de ~15.000 SSIDs pro Enhanced Karma (broadcast de SSID falso) |

Total: **56.264 arquivos**, ~1,1 GB (inclui os arquivos na raiz desta
pasta — ver [`esp32_serial_navigator.html`](#esp32_serial_navigatorhtml)
abaixo).

---

## esp32_serial_navigator.html

Ferramenta **do lado do PC** (não vai pro cartão SD junto com o resto —
abra localmente no navegador, ela usa a Web Serial API pra conversar com
a placa por USB). Conecta na porta serial do T-Embed, mostra um console
de log em tempo real, e tem um painel "Navigator" com um teclado
direcional (prev/sel/next) que manda comandos de navegação pela serial —
pensado pra usar em conjunto com [`xFlipper.js`](#interpreter_js_apps)
rodando no Bruce, que espelha os mesmos comandos (`nav prev`, `nav sel`,
`nav next`) no outro sentido. Requer um navegador com suporte a Web
Serial (Chrome/Edge; não funciona no Firefox/Safari).

Adicionado diretamente pelo mantenedor do repositório, fora do processo
de curadoria por hash usado no resto do pacote.

## ir/

Banco IR completo do repositório: o banco oficial do Bruce (antigo
`universal_ir/`, 829 arquivos em `ACs`/`Consoles`/`LED_Lighting`/
`Projectors`/`TVs`) foi mesclado com os bancos extras (antigo
`ir_extra_dbs/`) dentro das mesmas categorias já existentes, com dedup
por hash de conteúdo — uma única pasta por função, sem duplicar
containers de IR.

Fontes agregadas nesta pasta:

| Fonte | Repositório |
|---|---|
| Banco IR oficial do Bruce | [BruceDevices/firmware](https://github.com/BruceDevices/firmware) (release oficial), AGPL-3.0 |
| Principal banco IR da comunidade Flipper Zero (TVs, ACs, consoles etc.) | [Lucaslhm/Flipper-IRDB](https://github.com/Lucaslhm/Flipper-IRDB) |
| IR extra da comunidade Bruce | [sloth632/Bruce-Scripts-Heaven](https://github.com/sloth632/Bruce-Scripts-Heaven) |
| Banco IR **oficial** do time do Flipper Zero (mesclado dentro das categorias já existentes) | [flipperdevices/IRDB](https://github.com/flipperdevices/IRDB) |
| IR extra independente (mesclado nas mesmas categorias) | [sasiplavnik/Flipper-IRDB](https://github.com/sasiplavnik/Flipper-IRDB) |
| Controle de vaporizador Arizer XQ2 (`M/Miscellaneous/Arizer/`) | [magikh0e/FlipperZero_Stuff](https://github.com/magikh0e/FlipperZero_Stuff) |
| 3 coleções extras atribuídas ao colaborador "sark" — dentro de cada categoria, nas pastas `sark_universal_remotes/`, `sark_IrBegone/` (bloqueio de sinal de TV por ambiente) e `sark_irtobefree/` (eletrônicos diversos) | fonte original não identificada; nomes de pasta padronizados nesta curadoria |

Categorias notáveis: `TVs`, `ACs`, `Consoles`, `LED_Lighting`,
`Projectors`, `Cable_Boxes`, `Box_SetTopBoxes` (set-top boxes
majoritariamente de marcas chinesas/asiáticas: Xiaomi, ZTE, XGIMI,
EVPAD, etc., trazida pelo flipperdevices/IRDB), `Brand_sorted` e `_Converted_`
(controles organizados por marca, ver a nota abaixo), entre ~50
outras.

No merge do banco oficial pra dentro desta pasta, 39 conflitos reais
(mesmo nome de arquivo, conteúdo diferente) foram resolvidos por regra
automática — a maioria descartada por já estar coberta pelo lado que já
existia (rótulo de botão equivalente), 5 mantidos dos dois lados com
sufixo `_alt` (dado genuinamente diferente), 1 deixado como está por não
ser um arquivo `.ir` (`Projectors/Minolta/ReadMe.md`).

Total: 16.987 arquivos (após deduplicação — ver
[Deduplicação](#deduplicação-aplicada)). Só os arquivos `.ir` do
flipperdevices/IRDB foram trazidos — os `.json`/`.png` de metadado que
acompanham cada dispositivo são específicos da UI do app oficial do
Flipper e não são lidos pelo Bruce.

> **Pastas por marca**: `B/Brand_sorted/` (1.874 arquivos) e
> `#/_Converted_/` (8.710) ficam organizadas por marca, não por tipo de
> aparelho. Nenhuma das duas repete o que já está nas categorias. O nome do
> arquivo só traz marca e modelo, e adivinhar o tipo poria controle em pasta
> errada: procure a marca nas categorias primeiro e depois aqui. A decisão
> está na issue [#14](https://github.com/lucafchala/t-embed-cc1101-suite/issues/14).

## rf/

Banco Sub-GHz completo do repositório: o banco oficial do Bruce (antigo
`universal_rf/`, 2.052 arquivos em `Garages`/`Gates`/`Vehicles`) foi
mesclado com os bancos extras (antigo `subghz_extra_dbs/`) dentro das
mesmas categorias já existentes, com dedup por hash de conteúdo —
`universal_rf/` deixou de existir como pasta separada, 100% absorvido
aqui.

Fontes agregadas nesta pasta:

| Fonte | Repositório |
|---|---|
| Banco Sub-GHz oficial do Bruce | [BruceDevices/firmware](https://github.com/BruceDevices/firmware) (release oficial), AGPL-3.0 |
| Coleção "flagship" da comunidade Flipper Zero (Sub-GHz + BadUSB + NFC + Music) | [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper) |
| Coleção geral de sinais | [Zero-Sploit/FlipperZero-Subghz-DB](https://github.com/Zero-Sploit/FlipperZero-Subghz-DB) |
| Sinais RF da comunidade Bruce | [sloth632/Bruce-Scripts-Heaven](https://github.com/sloth632/Bruce-Scripts-Heaven) |
| Botões de campainha/customer service comercial | [DRA6N/SubGhz_Cust_Serv](https://github.com/DRA6N/SubGhz_Cust_Serv) |
| Sinal de abertura da tampa de carregamento Tesla | [Robbbbbbbbb/tesla-chargeport](https://github.com/Robbbbbbbbb/tesla-chargeport) |
| Pulseiras de LED de evento (protocolo CrowdLED, EN+ES) | [niltefa/Flipper-CrowdLED-Wristbands](https://github.com/niltefa/Flipper-CrowdLED-Wristbands) |

Categorias notáveis: `Garages`, `Gates`, `Vehicles`, `Doorbells`,
`Ceiling_Fans`, `Concert_bracelet` (com subpasta `CrowdLED_Wristbands/`),
`Smart_Home_Remotes`, `Retekess_pager_system_t119`, `Jamming`,
`Car_Key_Jammer` e `OOK_bruteforce` (as 3 últimas com aviso próprio de uso
abaixo — não são sinais de replay comuns), entre ~65 outras.
Categorias que vieram de fontes distintas com grafias diferentes pro mesmo
nome (ex.: `Ceiling Fans` vs `Ceiling_Fans`) foram mescladas numa pasta só,
com dedup por hash de conteúdo aplicado na própria fusão (arquivo idêntico
em ambas → mantido uma vez; nome igual mas conteúdo diferente → ambos
mantidos, o recém-chegado com um sufixo curto). Isso inclui os 7 pares
quase-duplicados resolvidos na issue
[#13](https://github.com/lucafchala/t-embed-cc1101-suite/issues/13)
(grafia com espaço vs. underscore no mesmo nome de pasta).

Total: 15.889 arquivos (após deduplicação — ver
[Deduplicação](#deduplicação-aplicada)).

> **⚠️ Aviso — `Jamming/` e `Car_Key_Jammer/`**: diferente do resto desta
> pasta (que lê, testa ou faz replay de sinais individuais), essas duas
> categorias contêm arquivos `RAW_Data` de ruído puro, prontos pra
> transmitir via TX do Bruce sem precisar de nenhum script — cobrindo
> sistematicamente praticamente toda a faixa 300–928 MHz que o CC1101
> transmite. É o mesmo risco já documentado pro [`rf_jammer.js`](#interpreter_js_apps)
> (interferência ativa de RF, ilegal na maioria das jurisdições, afeta
> qualquer receptor na frequência, não só um alvo específico) — só que mais
> fácil de disparar por engano, já que não passa pelo interpretador JS.
> **No Brasil especificamente**: boa parte do conteúdo de portão/carro
> norte-americano nesta suíte opera em 315 MHz, que **não está** entre as
> faixas de radiação restrita permitidas pela Anatel (Resolução 680/2017,
> Anexo I — permitidas 335,4–399,9 MHz, 410–608 MHz e 915–948 MHz).
> Transmitir fora dessas faixas pode configurar atividade clandestina de
> telecomunicação (Lei 9.472/1997, art. 183). Isto não é aconselhamento
> jurídico — confirme a legislação do seu país antes de transmitir
> qualquer coisa.

> **Nota — `Rg/`, `Am_far/`, `Fm_far/`, `Fm_close/`**: 4 pastas com 1
> arquivo `RAW_Data` cada (467,75 MHz e 433,92 MHz OOK/2FSK). Pelo
> conteúdo, parecem gravações de teste de alcance (far/close) — a fonte
> agregada não documenta o propósito exato nem o dispositivo-alvo.
> Mantidas por não haver indicação de que sejam inúteis ou duplicadas,
> mas sem uma categoria clara pra encaixar.

## universal_ir/

Dado complementar do recurso **"Universal Remote"** do Bruce, ainda não
implementado no firmware oficial. Contém `layouts.ini` e 6 arquivos `.ir`
soltos em `assets/` (`ac.ir`, `audio.ir`, `fans.ir`, `leds.ir`,
`projectors.ir`, `tv.ir`) que servem de dado companheiro pro recurso
quando ele for implementado — mantidos visíveis em vez de descartados,
já que não têm risco de segurança e podem passar a ser usados no futuro.

O restante do banco oficial que antes vivia aqui (829 arquivos IR
organizados por categoria) foi mesclado em [`ir/`](#ir) — ver essa seção
pra detalhes do merge.

- Fonte: [BruceDevices/firmware](https://github.com/BruceDevices/firmware) (release oficial)
- Licença: AGPL-3.0

Total: 7 arquivos.

## badusb_ducky_scripts/

Payloads Ducky Script oficiais que acompanham o Bruce (3 arquivos,
PT-BR e EN).

- Fonte: [BruceDevices/firmware](https://github.com/BruceDevices/firmware) (release oficial)
- Licença: AGPL-3.0

## nfc/

Tags NFC/RFID de múltiplas fontes, mescladas e deduplicadas por hash de
conteúdo:

| Subpasta | Arquivos | Conteúdo | Fontes |
|---|---|---|---|
| `Amiibo/` | 6.273 | Dump completo de Amiibo (`.bin`/`.nfc`) e conversores (`Amiibo_Flipper_Converter/`) | [AmiiboDB/Amiibo](https://github.com/AmiiboDB/Amiibo), [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper), [sloth632/Bruce-Scripts-Heaven](https://github.com/sloth632/Bruce-Scripts-Heaven) |
| `Tonies/` | 972 | Tags Toniebox (Paw Patrol, Pokémon, DC, National Geographic Kids, etc.), organizadas por idioma/coleção | [nortakales/flipper-zero-tonies](https://github.com/nortakales/flipper-zero-tonies), [sloth632/Bruce-Scripts-Heaven](https://github.com/sloth632/Bruce-Scripts-Heaven) |
| `Skylanders_LEGO_Toys/` | 787 | 784 dumps NFC de figuras Skylanders + 2 scripts geradores de chave criptográfica por UID (Skylanders/Disney Infinity) | [sealldeveloper/FlipperSkylanders](https://github.com/sealldeveloper/FlipperSkylanders), [LNRC/Flipper-Infinity-Skylanders](https://github.com/LNRC/Flipper-Infinity-Skylanders) |
| `Community_Misc/` | 122 | Tags da comunidade: brincadeiras (RickRoll, links), ligações, exemplos oficiais do Bruce | [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper), [sloth632/Bruce-Scripts-Heaven](https://github.com/sloth632/Bruce-Scripts-Heaven), [BruceDevices/firmware](https://github.com/BruceDevices/firmware) |
| `Access_Control_and_Dictionaries/` | 5 | Dicionários de chaves para cartões Mifare Classic e a documentação do bruteforcer HID H10301 | [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper), [sloth632/Bruce-Scripts-Heaven](https://github.com/sloth632/Bruce-Scripts-Heaven) |

Total: 8.159 arquivos.

> **Aviso — bruteforcer HID H10301 (documentado em `Access_Control_and_Dictionaries/`)**: diferente do resto
> desta pasta (dumps/replay de tags específicas), este é um bruteforcer
> de **controle de acesso físico** (cartões HID H10301, Wiegand 26-bit) —
> testa sistematicamente combinações de credencial contra uma leitora
> real. Categoria: **controle de acesso físico, fuzzing/brute force
> ativo, uso somente em teste autorizado**. Não é equivalente aos dumps
> NFC normais desta pasta.
>
> **A wordlist `H10301_BF.txt` (112MB) não está incluída** — excede o
> limite de 100MB por arquivo do GitHub e, mais importante, se encaixa
> na mesma política já aplicada a rockyou.txt/openwall.txt neste
> repositório: wordlists grandes de bruteforce não são vendorizadas por
> tamanho e por serem fáceis de obter separadamente. Só o `ReadMe.md`
> da pasta original foi mantido, documentando o que ela continha.

## themes/

Temas de interface para o Bruce:

- `README.md`, `Theme_Builder.html`, `example/` — material oficial do Bruce
- `Bruce-Themes_community/` — temas extras da comunidade ([anonimoKali/Bruce-Themes](https://github.com/anonimoKali/Bruce-Themes))
- `Bruce-Themes_wendells01/` — 3 temas extras ("Orange - Akkok", "Orange - Tsoucky", "Flipper inspired black theme") + animações de boot pro T-Embed e M5Stick ([wendells01/Bruce-Themes](https://github.com/wendells01/Bruce-Themes))
- `Pwnagotchi_theme_pfefferle/` — tema com estética inspirada no Pwnagotchi, com ícones próprios pros módulos do Bruce (wifi, ble, rf, ir, nfc, gps etc.); confirma compatibilidade com Cardputer, M5StickC Plus2 e CYD ([pfefferle/bruce-pwnagotchi-theme](https://github.com/pfefferle/bruce-pwnagotchi-theme))
- `koua29_community/` — 2 conjuntos de temas feitos especificamente para a tela 320×170 do T-Embed CC1101: "HUD" (3 variações de cor) e "Wheel" (roda radial, claro/escuro) ([koua29](https://github.com/koua29))

Total: 410 arquivos. **Esta é uma das únicas pastas que pode depender da
placa específica** (resolução de tela) — confira compatibilidade antes de
aplicar um tema feito para outro hardware.

## wifi_portals/

Templates de **simulação de captura de credencial** (a técnica é comumente
apelidada de "Evil Portal", mas o nome descreve melhor o que o template
realmente faz: imitar a tela de login de um serviço real pra capturar o
que for digitado nela). Oficiais do Bruce, em duas línguas:

- `en/` — facebook, google, instagram, microsoft, router_update (5 páginas)
- `pt-br/` — as mesmas 5 páginas em português
- `router_login_batcherss/` — 22 templates de tela de login de roteador por marca (TP-LINK, Xiaomi, Asus, Mercusys, Keenetic, Huawei, Tenda, Mikrotik, Netis), em variantes Bruce e Marauder ([Batcherss/evil-portal-html](https://github.com/Batcherss/evil-portal-html))
- `fake_login_borys/` — 7 templates de login falso de serviços conhecidos (Apple ID, Facebook, Google, T-Mobile, etc.) ([Borys-esp/EvilPortal_DB](https://github.com/Borys-esp/EvilPortal_DB))

Total: 331 arquivos.

> **Aviso**: estes templates simulam páginas de login de serviços reais.
> Use apenas em testes de segurança autorizados ou ambientes controlados —
> nunca contra terceiros sem consentimento. Copiar o cartão inteiro sem
> revisar o conteúdo pode carregar essas páginas sem perceber.

### Definindo o nome do AP a partir do próprio HTML

O sistema de captive portal do Bruce suporta definir o nome do Access
Point direto num comentário na **primeira linha** do arquivo HTML do
template, em vez de digitar o nome toda vez que for usar:

```html
<!-- AP="NomeDoSeuAP" -->
<!DOCTYPE html>
...
```

Se a tag não estiver presente, o Bruce pergunta o nome do AP normalmente
(comportamento padrão, nenhum template precisa dela). Vale pra qualquer
template desta pasta, não só um em específico.

## interpreter_js_apps/

Scripts/apps para o interpretador JavaScript embutido do Bruce, em pastas
por função (`Audio/`, `Crypto/`, `Games/`, `Infrared/`, `RF/`, `Tools/`,
`Utilities/`, `WiFi/`) mais as duas coleções da comunidade:

- Jogos: `Snake_Cardputer.js`, `Snake_Stick_CoreS3.js`, `dino_game.js`,
  `pingpong.js`, `space_shooter.js`, `highway_racer.js`, `tamagochi.js`
- Utilitários: `calculator_t-embed.js`, `crypto-prices.js`, `dtmf.js`,
  `ir2keys.js`, `spectrum_t-embed.js`, `timer_background.js`
- Brute-forcers: `IR_Brute_Force.js`, `RF_Brute_Force.js`, `WiFi_Brute_Force.js`
- `gifs/` + `gifs.js` — suporte a GIFs na interface
- `BruceScripts_community/` — extras da comunidade ([badgib/BruceScripts](https://github.com/badgib/BruceScripts))
- `Utilities/ha_dashboard.js` — painel do Home Assistant ([michauMiau/js-apps-bruce](https://github.com/michauMiau/js-apps-bruce))
- `ProtoPirate.js` — decodificador multi-protocolo de chaveiro/controle de carro ([Senape3000/ProtoPirate-Bruce](https://github.com/Senape3000/ProtoPirate-Bruce))
- `App_Store.js` — launcher/loja de apps dentro do próprio interpretador JS ([Jiggyv3/Bruce-App-Store](https://github.com/Jiggyv3/Bruce-App-Store))
- `rename-catch.js` — ferramenta de build que roda no computador; está em `tools/`, fora do cartão ([Jiggyv3/Bruce-App-Store](https://github.com/Jiggyv3/Bruce-App-Store))
- `rf_433_replay.js` — replay de sinais Sub-GHz 433MHz ([Jiggyv3/Bruce-App-Store](https://github.com/Jiggyv3/Bruce-App-Store))
- `ir_brute_force_Jiggyv3.js`, `rf_brute_nmrf.js` — implementações alternativas de bruteforce IR/Sub-GHz, mesma função de `IR_Brute_Force.js`/`RF_Brute_Force.js` (oficiais) mas código próprio ([Jiggyv3/Bruce-App-Store](https://github.com/Jiggyv3/Bruce-App-Store))
- `browser_OnChainTemplars.js`, `cryptocurrencies_OnChainTemplars.js` — implementações alternativas de navegador web e cotação de criptomoedas, mesma função de `crypto-prices.js` já incluído (não há navegador oficial equivalente) ([OnChainTemplars/bruce-apps](https://github.com/OnChainTemplars/bruce-apps), GPL-3.0)
- `rf_jammer.js` — ferramenta de jamming ativo de RF ([Jiggyv3/Bruce-App-Store](https://github.com/Jiggyv3/Bruce-App-Store)); adicionado diretamente pelo mantenedor do repositório, fora do processo de curadoria por hash acima
- `BruceSafe.js` — jogo feito especificamente para o T-Embed ([ssstee/BruceSafe](https://github.com/ssstee/BruceSafe))
- `BruteRF.js` — ferramenta de bruteforce Sub-GHz com 34 protocolos, ataque De Bruijn, modo RAW ([Senape3000/Bruce-JS-Apps](https://github.com/Senape3000/Bruce-JS-Apps))
- `koua29_community/` — 7 apps feitos especificamente para o T-Embed CC1101: detector de câmeras de vigilância (Flock Detector), QR de Wi-Fi, Snake, "safari" de SSID, Breakout, TV-B-Gone, launcher de scripts ([koua29](https://github.com/koua29))
- `xFlipper.js` — menu no estilo Flipper Zero (submenu + diálogo) que usa a API `serial` do interpretador JS pra mandar comandos de navegação (`nav prev`/`nav sel`/`nav next`) pela porta serial da placa; feito como par do [`esp32_serial_navigator.html`](#esp32_serial_navigatorhtml) do lado do PC. Adicionado diretamente pelo mantenedor do repositório, fora do processo de curadoria por hash acima.

Total: 75 arquivos.

> **⚠️ Aviso sobre `rf_jammer.js`**: diferente do resto do conteúdo desta
> pasta (que lê, testa ou faz replay de sinais), este script transmite
> ativamente ruído de RF pra interferir em outros sinais — o próprio código
> traz aviso de que operar isso é ilegal na maioria das jurisdições, e a
> interferência afeta qualquer receptor na frequência, não só um alvo
> específico. Uso por conta e risco exclusivos de quem opera o dispositivo.

## badusb_extra_payloads/

Payloads BadUSB **além** do `badusb_ducky_scripts/` oficial, organizados por
função → plataforma → prontidão → fonte (ex.:
`prank/Win/directly_ready/<fonte>/`; o que não deu pra classificar está em
`_unclassified/<fonte>/`). As fontes:

| Fonte (última pasta do caminho) | Conteúdo | Fonte |
|---|---|---|
| `I-Am-Jakoby_BadUSB/` | 24 payloads (prank/visual, reconhecimento, e 2 sinalizados por capturarem credenciais — ver aviso e README da pasta) | [I-Am-Jakoby/Flipper-Zero-BadUSB](https://github.com/I-Am-Jakoby/Flipper-Zero-BadUSB) |
| `BadUsb-Library/` | Biblioteca organizada por técnica (MITRE ATT&CK) | [Starvinci/BadUsb-Library](https://github.com/Starvinci/BadUsb-Library) |
| `Bruce-Scripts-Heaven_BAD/` | Payloads Ducky Script (Windows/macOS/Linux/Android/iOS) | [sloth632/Bruce-Scripts-Heaven](https://github.com/sloth632/Bruce-Scripts-Heaven) |
| `UberGuidoZ_BadUSB/` | Payloads adicionais (bombs, pranks, recon, exfiltração) não duplicados nas fontes acima | [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper) |
| `magikh0e_BadUSB/` | 2 payloads de "post-exploitation" (coleta de informações do sistema; criação de conta admin oculta + desativação de firewall) | [magikh0e/FlipperZero_Stuff](https://github.com/magikh0e/FlipperZero_Stuff) |

Total: 3.201 arquivos (após deduplicação e remoção de 3 arquivos
"prank" de ~15MB cada, que eram hexdumps de imagem sem função real).

> **Compatibilidade com o interpretador BadUSB do Bruce**: nem todo
> Ducky Script funciona como está — o Bruce (via `ducky_typer.cpp`)
> suporta Ducky clássico + atalhos de modificador de 1 linha, mas não
> `STRINGLN`/`EXTENSION`/`REM_BLOCK`/`DEFINE` (sintaxe do DuckyScript
> 3.0/Bash Bunny). Em `Bruce-Scripts-Heaven_BAD/`, ~1.211 arquivos já
> funcionam direto (1.187 nativamente + 24 convertidos de `STRINGLN` pra
> `STRING`+`ENTER`, reformatação pura). Os 300 que não funcionam como
> estão foram separados em
> subpastas [`_precisa_edicao_manual/`](badusb_extra_payloads/remote_access/Win/configuration_needed/Bruce-Scripts-Heaven_BAD/_precisa_edicao_manual/README.md)
> dentro da pasta dessa fonte, em cada categoria,
> pra não ficarem misturados com os prontos pra uso — nada foi excluído,
> só reorganizado e documentado (25 precisam de ajuste manual de sintaxe,
> 275 dependem da `EXTENSION` que o Bruce não implementa). A pasta
> `BadUSB-FalsePhilosopher/` (que tem ~1.000 arquivos incompatíveis por
> motivo diferente — sintaxe/hardware do Bash Bunny/WHID/Malduino/OMG,
> não DuckyScript 3.0) foi mantida exatamente como o autor original
> organizou, sem reestruturação.

> **Correção**: a pasta anterior `Flipper-Zero-BadUSB/` (mesma fonte,
> `I-Am-Jakoby/Flipper-Zero-BadUSB`) só tinha os `README.md`/`.txt` de
> descrição de cada payload — os scripts `.ps1` funcionais nunca haviam
> sido incluídos. Foi substituída por `I-Am-Jakoby_BadUSB/`, que traz o
> conteúdo completo (os mesmos payloads já documentados, agora com o
> script real, mais 3 payloads que não estavam nem documentados:
> `Debug`, `Flip-Rage-PopUps`, `Payloads/Scripts/WifiPasswords.ps1`).

> `magikh0e_BadUSB/` foi adicionado diretamente pelo mantenedor do
> repositório, fora do processo de curadoria por hash acima. São payloads
> BadUSB (HID) que rodam com privilégio de administrador na máquina
> conectada — mesma categoria de risco do resto desta pasta, mas mais
> invasivos que os de recon/replay. Uso só em teste autorizado ou no seu
> próprio equipamento.

> Wordlists de bruteforce (rockyou.txt, openwall.txt etc.) **não estão
> incluídas** neste repositório — são padrão da indústria de segurança e
> fáceis de obter separadamente se você precisar do módulo de bruteforce
> WiFi do Bruce.

## music_rtttl/

Coleção de músicas em formato **RTTTL** (Ring Tone Text Transfer
Language), salvas como arquivos de texto `.txt` — sim, texto mesmo, é o
formato que o player de áudio/buzzer do Bruce lê e toca diretamente no
T-Embed (ou qualquer placa com buzzer/speaker suportado).

Organizada em subpastas alfabéticas (`A/` a `Z/`, mais `0/` e `#/` para
nomes que começam com número/símbolo) e duas categorias extras:
`Arcade/` (temas de jogos NES/PC/arcade) e `NES/`, `PC/` dentro dela.

- Fonte: [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper) (pastas `Music_Player/RTTTL_DUMP`, `Original_Files`, `Arcade_Tones`, `Theme_Songs`, `flipnoise`)
- Licença: GPL-3.0

Total: 11.195 arquivos (após deduplicação interna entre as
subpastas de origem — 264 duplicatas removidas).

## pwnagotchi/

`pwngridspam.txt` — lista de "rostos" (emoticons ASCII) e "nomes" usados
pelo modo Pwnagotchi do Bruce pra spammar o PwnGrid (a rede peer-to-peer
que unidades Pwnagotchi usam pra anunciar presença umas às outras) com
identidades falsas. Cosmético/ruído, não interage com clientes Wi-Fi
reais — o efeito é só confundir/poluir a lista de unidades vistas por
outros Pwnagotchis próximos.

Adicionado diretamente pelo mantenedor do repositório, fora do processo
de curadoria por hash usado no resto do pacote.

Total: 1 arquivo.

## reverseshell/

`README.md` documentando o uso do **Reverse Shell / BruceC2** embutido no
firmware Bruce: o Bruce se conecta via TCP a um servidor BruceC2 rodando
na máquina alvo, executa comandos recebidos (Bash/PowerShell) e expõe uma
interface web (`http://192.168.4.1`) pra monitorar a conexão. O próprio
doc recomenda disparar isso via BadUSB (a placa insere o payload que
inicia o BruceC2 na máquina alvo automaticamente).

Adicionado diretamente pelo mantenedor do repositório, fora do processo
de curadoria por hash usado no resto do pacote.

Total: 1 arquivo.

> **⚠️ Aviso**: isto é uma ferramenta de C2 (command & control) — dá
> execução remota de comando na máquina onde o BruceC2 estiver rodando.
> Use apenas em testes de segurança autorizados (seu próprio equipamento
> ou pentest com escopo assinado) — rodar isso contra uma máquina sem
> consentimento explícito do dono é crime na grande maioria das
> jurisdições, independente da intenção.

## ssid_list/

`ssid_list.txt` — lista de ~15.000 SSIDs comuns (redes de operadora,
roteadores de fábrica, hotspots públicos) pra usar com a opção de
broadcast de SSID do **Enhanced Karma** do Bruce, junto com `readme.txt`
explicando onde colocar o arquivo (raiz do cartão SD ou LittleFS).

Adicionado diretamente pelo mantenedor do repositório, fora do processo
de curadoria por hash usado no resto do pacote.

Total: 2 arquivos.

> **⚠️ Aviso**: Karma/Enhanced Karma é uma técnica de **evil twin** — a
> placa anuncia os SSIDs desta lista pra fazer dispositivos próximos que
> já confiaram numa dessas redes (comportamento padrão de probe request)
> se conectarem automaticamente nela em vez da rede real. Use apenas em
> testes de segurança autorizados ou no seu próprio equipamento — verifique
> a legislação local antes de usar fora de um ambiente controlado.

---

## Deduplicação aplicada

Os bancos extras (Sub-GHz, IR, BadUSB, NFC) vinham com sobreposição entre
fontes (vários projetos redistribuindo o mesmo conteúdo). Foi feita
deduplicação por **hash de conteúdo** (não apenas nome de arquivo) em cada
merge:

| Categoria | Observação |
|---|---|
| Sub-GHz | Dedup pesado nas fontes originais (33.723 → ~14.071), mais dedup incremental ao mesclar CrowdLED (22 duplicatas evitadas) |
| IR | Dedup pesado nas fontes originais (30.139 → ~12.825), mais 2.116 duplicatas evitadas ao mesclar o flipperdevices/IRDB (muito dele já cobria os mesmos códigos genéricos/reaproveitados entre marcas) e 572 ao mesclar o sasiplavnik/Flipper-IRDB |
| BadUSB | 316 duplicatas evitadas ao mesclar `UberGuidoZ_BadUSB/` contra o que já existia |
| NFC | 111 duplicatas evitadas ao mesclar `Tonies_NFC/` contra o que já existia |
| Music RTTTL | 264 duplicatas internas evitadas entre as 5 subpastas de origem do UberGuidoZ |
| Temas / Portais / Apps JS | Comparados por hash contra a árvore inteira — 0 duplicatas encontradas nessas fontes (conteúdo genuinamente novo) |

Dois forks idênticos do mesmo dataset (`techniixdotcom/Bruce-Scripts` e
`0xN0WHERE/BRUCE-FILES`) foram descartados inteiramente por serem cópias
exatas de `sloth632/Bruce-Scripts-Heaven`.

Ainda há arquivos de conteúdo idêntico com nome ou pasta diferente (contados
em 24/12/2026: 1.245 em `ir/`, 1.838 em `rf/`, 34 em `themes/`, 10 em `nfc/`
e 1 em `badusb_extra_payloads/`). Ficam: o mesmo código serve a mais de uma
marca ou modelo, e tirar um dos lados esconderia o controle de quem procura
pelo outro.

## O que foi considerado e descartado

Alguns itens de nicho pesquisados numa rodada de curadoria **não foram
incluídos** por não se aplicarem a este setup — a maioria porque são
aplicativos compilados especificamente para o firmware/hardware do
**Flipper Zero real** (não o Bruce/ESP32) e não rodam neste dispositivo:

| Item | Motivo |
|---|---|
| T119 Bruteforcer (Retekess pager, `xb8/t119bruteforcer`) | Já estava presente — os mesmos 3 arquivos `.sub` já vieram por outra fonte agregada aqui |
| XRemote (app avançado de IR) | App `.fap` compilado pro firmware/hardware do Flipper Zero, não roda no Bruce/ESP32 |
| Sentry Safe plugin | App `.fap` compilado pro Flipper Zero (usa GPIO específico do hardware STM32 dele) |
| GPS reader (`ezod/flipperzero-gps`) | App `.fap` compilado pro Flipper Zero (`application.fam` = manifesto de app do firmware oficial deles) |
| COM Port Scanner Emulator | Mesma categoria — funcionalidade de emulação USB-HID específica do firmware Flipper Zero |
| Wav_Player (arquivos `.wav` reais, ~2.4GB) | Peso inviável para um repositório GitHub, e boa parte é música com copyright (trilhas reais de artistas) — o `music_rtttl/` cobre o mesmo caso de uso em formato leve e sem essas questões |
| `probonopd/irdb` | Banco de IR grande e ativo, mas em formato `.csv` próprio, não `.ir` — precisaria de conversão pra ser utilizável pelo Bruce/Flipper; fora de escopo por ora |
| Forks idênticos de bancos de IR já incluídos (`sosbgit/Flipper-Zero-IRDB`, `logickworkshop/Flipper-IRDB`, `mahan518/Flipper_IR_Database`, `heytem/Flipper-Zero-IR-DataBase`, `RandomDebugError/irdb`) | Cópias/forks confirmados de fontes já presentes, sem conteúdo próprio — reconferido por hash, zero arquivos novos |
| `Jalapenothedragon/evil-portal-html` | Mesmo conjunto de templates (por marca de roteador) que `Batcherss/evil-portal-html` já incluído, com 2 variantes a menos — reconferido por hash, zero arquivos novos |
| `MuddledBox/FlipperZeroSub-GHz`, `ErikLentz/Flipper-Finds` | Reconferidos por hash a pedido: só metadado de repositório (LICENSE/README) e uma foto (.jpg) eram "novos" — nenhum arquivo de conteúdo real (`.sub`/`.ir`/`.nfc`) que já não estivesse aqui |

`ir_brute_force_Jiggyv3.js`/`rf_brute_nmrf.js` (Jiggyv3) e `cryptocurrencies_OnChainTemplars.js`/
`browser_OnChainTemplars.js` (OnChainTemplars) foram reconsiderados e **incluídos** — ver
[interpreter_js_apps/](#interpreter_js_apps) acima; são reimplementações
próprias, não duplicatas de fato, e não têm problema de segurança.
`magikh0e/FlipperZero_Stuff` também teve um arquivo `.ir` legítimo
incluído (controle de vaporizador Arizer XQ2) — ver
[ir/](#ir). O `rf_jammer.js` e os 2 payloads BadUSB
`magikh0e_BadUSB/` — que este documento recomendava deixar de fora — foram
adicionados diretamente pelo mantenedor do repositório; ver os avisos nas
seções [interpreter_js_apps/](#interpreter_js_apps) e
[badusb_extra_payloads/](#badusb_extra_payloads) acima.

## Aviso de uso

Vários bancos aqui (Sub-GHz de veículos/portões de terceiros, payloads
BadUSB, templates de captive portal, bruteforcers de RFID, o
[Reverse Shell/BruceC2](#reverseshell) e a lista de SSID do
[Enhanced Karma](#ssid_list)) são ferramentas de segurança
ofensiva/pesquisa em RF. O uso é de responsabilidade de quem opera o
dispositivo — verifique a legislação local antes de usar fora de um
ambiente controlado ou autorizado.
