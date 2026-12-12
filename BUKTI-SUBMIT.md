# Bukti — laptop-v1

- Bounty: `u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658`
  https://make.fun/competitions/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658
- Entry (exact, 57 chars, em dash):
  `Skip the casket—I'm already cremating myself on your lap.`
- Duel buta: menang 2-0.
- Cek duplikat: 0 hasil identik.
- Entry sebelumnya: tidak ada (no prev entry) — ini entry pertama untuk bounty ini.

## Tes lokal (sesi rebuild ini)

- v1 `main.ts` (Node-only, `node:fs`, self-check panjang 1–199) disalin ke
  `/tmp`, path `/output` diganti folder temp, dijalankan dengan `node`:
  output persis sama dengan entry, 57 char / 59 byte (em dash 3 byte UTF-8).
- `main.ts` lalu diedit: self-check diperkuat (single-line, non-blank,
  exact gate 57 char + em dash) dan komentar diperjelas; teks entry tidak berubah.
- Tes ulang 2x: kedua run byte-identical (`cmp` bersih), tanpa newline penutup.
- sha256 `/output/entry.txt` (hasil tes):
  `a6a58ccc5093986f87a73c0291f36157d7ffe6c8aa833cbe5cc9187b24b125d5`
