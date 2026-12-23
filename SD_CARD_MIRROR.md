# SD_CARD_MIRROR.md

Documentação de `sd_card_mirror/`: o espelho do layout físico do cartão SD
do T-Embed CC1101 Plus.

## O que é

`sd_card_mirror/` é um **snapshot do layout cru do cartão SD**, copiado
como está no dispositivo. Não é uma curadoria nova e **não é a mesma coisa
que `sd_card_content/`**:

| | `sd_card_content/` | `sd_card_mirror/` |
|---|---|---|
| Organização | por função (categoria → marca → modelo) | caminhos reais que o Bruce/Flipper leem na raiz do cartão |
| Uso | fonte curada do repositório | referência do que de fato está no cartão |
| Duplicação | evitada (dedup por hash) | intencional (ver abaixo) |

Pastas cujos caminhos são fixos no firmware: `BruceRF`, `BruceRFID` e
`BruceIR` (caminhos do próprio Bruce) e `badusb`, `subghz`, `infrared`,
`nfc` (pastas oficiais do Flipper). `BruceJS` guarda os apps do
interpretador JS. As demais pastas (`apps`, `config`, `dolphin`, `wifi`,
etc.) são conteúdo nativo do cartão.

Conteúdo já curado no repositório fica em subpastas `!repo/`, separado dos
arquivos nativos do firmware (ex.: `subghz/assets`, `infrared/assets`) e de
capturas pessoais.

### Duplicação intencional

O conteúdo `!repo/` em `BruceRF`, `BruceRFID` e `BruceIR` é cópia literal
das árvores equivalentes do lado Flipper. FAT32/exFAT não tem symlinks, e
Bruce e Flipper precisam de uma cópia cada um no seu caminho fixo. Isso
**não é deriva** e não deve ser deduplicado.

## O que NÃO entra no mirror

O mirror é público. Nunca devem ser commitados:

- capturas de credenciais do Evil Portal (`BruceEvilCreds/*_creds.csv` e
  `wifi/evil_portal/*_creds.csv`);
- capturas de tráfego Wi-Fi (`BrucePCAP/`);
- senhas e chaves no `bruce.conf`: antes de commitar, esvazie `wifi` e
  `wdgwarsApiKey` e volte `wifiAp.pwd` ao padrão. No `config.conf` do
  Launcher, deixe `wifi` como `[]`. Os dois gravam as redes usadas;
- capturas pessoais de RF/NFC (ex.: `BruceRF/saved/`);
- arquivos de PIN/bloqueio do dispositivo (ex.: `BruceJS/Tools/Lock Device.json`);
- configurações pessoais de apps (ex.: `apps_data/*/settings.txt`);
- logs de sessão (ex.: `Bruce/Terminal/*.log`).

O `.gitignore` barra esses caminhos. Em 23/12/2026 saíram oito capturas de teste
que tinham entrado antes da regra; elas continuam no histórico do git.

Vale o mesmo princípio do [`MAINTENANCE.md`](MAINTENANCE.md): nada
funcional é removido do repositório. Se um arquivo sumiu do cartão mas está
no mirror, ele **permanece** no mirror.

## Como sincronizar (procedimento)

1. Rode `git status` e garanta árvore limpa.
2. Compare por **conteúdo** (hash de blob git), nunca só por nome ou pasta
   (ver a lição de 2026-09-13 no `MAINTENANCE.md`).
3. Se a pasta do cartão estiver no OneDrive, confirme que os arquivos estão
   baixados. Placeholders "somente online" não podem ser lidos e não são
   comparáveis por conteúdo.
4. Aplique apenas **adições e alterações**. Não remova arquivos do mirror.
5. Filtre os itens da seção anterior antes de commitar.
6. Registre a sincronização na tabela abaixo e commite imediatamente.

## Registro de sincronizações

### 2026-12-06

Origem: pasta `sd_card_mirror` da área de trabalho (cópia local do cartão).

**Verificação**: de 78.058 arquivos locais, 22.816 foram comparados por hash
de blob. Os outros 55.242 eram placeholders do OneDrive sem conteúdo
baixado (provedor de nuvem fora do ar) e foram comparados só por caminho.
Eles **não foram verificados por conteúdo**.

**Adicionado (424 arquivos)**: `themes/` completo (`Bruce-Themes_community`,
`Bruce-Themes_wendells01`, `Pwnagotchi_theme_pfefferle`, `example`,
`koua29_community`, `README.md` e `Theme_Builder.html`). 410 desses arquivos
já existem no repositório com o mesmo conteúdo, em `sd_card_content/themes/`.
Os 14 com conteúdo novo são os `tmp/*.bin` do tema `Orange  - Akkok` (T-Embed).
`nfc/!repo/Amiibo` e `PortalTemplates/!repo/0xNOWHERE_BRUCE-FILES` também
foram conferidos e já estavam idênticos no mirror.

**Alterado (1 arquivo)**: `subghz/assets/last_subghz.settings`. Passou a
incluir `RSSI`, `DelOldSignals`, `TXPower`, `HoppingThreshold`,
`LedAndPowerAmp` e `FreqOffset`. É estado salvo do rádio, não conteúdo.

**Não sincronizado, de propósito** (ver "O que NÃO entra no mirror"):
`BruceEvilCreds/facebook_creds.csv`, `BruceEvilCreds/microsoft_creds.csv`,
`BruceRF/saved/casa_al.itu/*`, `BruceJS/Tools/Lock Device.json`,
`apps_data/proto_pirate/settings.txt` e `Bruce/Terminal/SSH-*.log`.

**Divergências deixadas como estão** (nada foi removido):

- `BruceRFID/` (8.004 arquivos) existe no repositório mas não estava no
  cartão local.
- `badusb/!repo`: o repositório tem 2.199 arquivos que a cópia local não
  tem, e a cópia local tem 1.829 em caminhos diferentes
  (`works_both` e `flipper_only`). Reconciliar por conteúdo depois que o
  OneDrive baixar a pasta inteira.
