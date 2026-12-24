# Colisões de maiúsculas no FAT32 (24/12/2026)

O cartão é FAT32, que não diferencia maiúsculas de minúsculas: `Teac/` e `TEAC/`
viram a mesma pasta, e de dois arquivos cujo nome só muda nisso sobra um.
Foram 62 mudanças, listadas em `moves.tsv`: 11 pares de pastas unidos, 3
arquivos com o nome ajustado para os dois lados continuarem existindo, e uma
pasta de `themes/` que terminava em espaço (nome recusado pelo Windows).

O conjunto de hashes antes e depois é idêntico: nada foi apagado.

No mesmo PR, 1.066 linhas do `PROVENANCE.csv` que ainda apontavam para a pasta
antiga (`badusb_extra_payloads/`) passaram para o caminho atual, achado pelo
hash no histórico do git. Restam 194 linhas sem arquivo: 191 nunca foram
arquivo (são decisões de pasta das fontes antigas) e 3 são de arquivos que
saíram na deduplicação.
