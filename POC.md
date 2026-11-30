# PoC H1 — Plain INV donation to the sINV vault inflates the ERC4626Feed price → unbacked invUSD borrowing

> **Status: MEKANISME TERBUKTI.** Fork test lokal, 3/3 test hijau, diulang dari clean dengan nilai identik.
> **Perkiraan severity: Low ($250–500 bila diterima).** Bukan submit — submit butuh perintah Ndan.
> **Tanggal:** 30 Nov 2026 ~18:00 WIB. **Penulis:** Calm (subagent PoC).
> **Lanjutan dari:** [TRIAGE.md](../TRIAGE.md) (hipotesis H1, §1) — satu-satunya hipotesis yang lolos filter keunikan.

---

## 1. Ringkasan eksekutif

Donasi INV polos (transfer ERC20 biasa, tanpa fungsi khusus) ke alamat vault sINV
(`0x08d23468A467d2bb86FaE0e32F247A26C7E2e994`) menaikkan `totalAssets()` vault 1:1,
menaikkan harga per share sINV dari **1,0417 → 2,2594 INV/sINV**, dan feed in-scope
ERC4626Feed (`0x5221571fb2C1EB20E905110fbAd3A274529f58af`) ikut naik dari **$7,65 → $16,60**
(**×2,17**) tanpa TWAP, tanpa batas perubahan harga, tanpa validasi.

Dengan harga terinflasi itu, penyerang yang memegang 187.197 sINV (45,59% dari supply)
mendepositkannya sebagai agunan di Lender invUSD (`0xf8B349dA9244253288f6853835e6582955FD49c9`)
dan meminjam **1.999.468 invUSD**, padahal pada harga SEBENARNYA (sebelum donasi) agunan itu
hanya memberi borrowing power **931.160 invUSD**. Selisihnya — **1.068.307 invUSD dicetak
tanpa agunan senilai sebenarnya** — adalah dampak yang terbukti di fork.

Kontrol membuktikan penyebabnya adalah donasi, bukan deposit: skenario identik TANPA donasi
hanya bisa meminjam 921.848 invUSD (99% dari true power), dan upaya meminjam 2× true power
revert dengan pesan persis `"Solvency check failed"`. Uji isolasi membuktikan donasi 10.000 INV
saja sudah menaikkan harga feed +4,3% — dan donasi itu menetap di saldo vault (tidak tersapu).

**Tiga kualifikasi penting (jujur):**

1. **Ekonomi live tipis — ini Low, bukan High.** Penyerang harus mengeluarkan 195.000 INV
   (deposit) + 500.000 INV (donasi) ≈ $5,1 jt untuk mencetak 1.068.307 invUSD tanpa agunan,
   dan posisinya underwater pada harga sebenarnya (hanya solvent pada harga terinflasi) —
   begitu harga kembali normal, agunan bisa dilikuidasi. Lebih penting lagi, **likuiditas
   keluarnya kecil**: PSM invUSD hanya memegang **235.157 USDS**, jadi dari 1.999.468 invUSD
   yang dipinjam, maksimal ~235.157 yang bisa dijual kembali menjadi stablecoin lewat PSM
   (quote `getSellAmountOut` untuk jumlah penuh = 1.999.468 USDS, jauh di atas isi PSM).
   Profit realistis hampir pasti negatif. Rumus TRIAGE §1.4 (butuh >60,6% sINV untuk balik
   modal) bahkan tidak tercapai — lihat §5.
2. **Ada batas minting yang tidak ada di TRIAGE.** Vault sINV punya `depositLimit()` =
   **428.000 INV** (total). Dengan totalAssets live 232.724 INV, penyerang hanya bisa
   mint maksimal ~187.197 sINV (**45,59%** dari supply) lewat deposit — di bawah ambang
   profitabilitas 60,6%. Mendapatkan lebih banyak sINV butuh beli di pasar sekunder
   (likuiditasnya tidak diverifikasi di PoC ini).
3. **PSM asset adalah USDS, bukan USDC.** TRIAGE §1.3/§1.4 menulis "235.157 USDC" — salah.
   `psmAsset()` = `0xdC035D45d973E3EC169d2276DDab16f1e407384F`, `symbol() = "USDS"`,
   `decimals() = 18`. Angka 235.157-nya benar, mata uangnya USDS. Koreksi ini tidak mengubah
   kesimpulan ekonomi (nilainya tetap ~$235 ribu), tapi draf laporan harus menulis USDS.

Karena itu penilaian jujur adalah **Low**, bukan Medium — sama seperti H4.

---

## 2. Prasyarat & cara menjalankan ulang

| Item | Nilai |
| --- | --- |
| Tool | Foundry 1.10.1 (`forge`/`cast`, `~/.foundry/bin`) |
| Solc / EVM | 0.8.20 / cancun, optimizer on, `via_ir = true` (diperlukan: test utama kena "stack too deep" tanpa via-IR) |
| Fork | Ethereum mainnet, block **26.527.513**, ts **1796033963** (30 Nov 2026 ~17:19 WIB) |
| RPC fork | `https://eth.drpc.org` (bekerja). Cadangan di `foundry.toml`: `https://ethereum.publicnode.com` |
| Snapshot kode (penjelasan mekanisme saja) | `InverseFinance/monolith` @ `3511ab54` (28 Mei 2026), di `../repo/` (read-only); `feeds/ERC4626Feed.sol` di `../feeds/` |
| Direktori PoC | `~/workspace/bug-bounty/mantis-monolith-r4/poc-h1/` |

```bash
export PATH="$PATH:$HOME/.foundry/bin"
export TMPDIR=$HOME/tmp          # /tmp VM hanya 512M tmpfs
cd ~/workspace/bug-bounty/mantis-monolith-r4/poc-h1
forge test -vv                   # 3 test, ~1-4 detik (setelah compile pertama ~25 dtk)
```

File: `test/H1PoC.t.sol` (3 test), `foundry.toml`, `remappings.txt`, `lib/forge-std`
(disalin dari PoC H4), log `forge-test-run1.log` + `forge-test-run2.log` (clean re-run,
nilai identik kecuali waktu), trace `forge-trace-main.log` (728 baris).

---

## 3. Langkah & hasil (fork block 26.527.513)

### Test 1 — `test_H1_DonationInflatesFeedAndEnablesUnbackedBorrow` ✅

| Langkah | Nilai |
| --- | --- |
| Baseline totalAssets sINV | 232.724 INV |
| Baseline totalSupply sINV | 223.412 sINV |
| Baseline previewRedeem(1e18) | 1,041679421095837157 INV |
| Baseline feed ERC4626Feed | $7,652627988676348086 |
| Baseline lender price / reduceOnly | $7,6526 / false |
| Deposit penyerang | 195.000 INV → **187.197 sINV (45,59% supply)** |
| Donasi INV polos ke alamat sINV | 500.000 INV (transfer biasa) |
| totalAssets sesudah | **927.724 INV** (= 232.724 + 195.000 + 500.000, tepat 1:1) |
| previewRedeem sesudah | **2,259377843114223804 INV** (×2,17) |
| Feed sesudah | **$16,59836775** (×2,17) |
| Lender price sesudah / reduceOnly | $16,5984 / **false** (tidak flip ke reduce-only) |
| Borrowing power @ harga terinflasi (65% CF) | **2.019.664 invUSD** |
| Borrowing power @ harga SEBENARNYA (65% CF) | **931.160 invUSD** |
| invUSD dipinjam (99% dari power terinflasi) | **1.999.468 invUSD** |
| Debt penyerang di Lender | 1.999.468 invUSD |
| **invUSD TANPA AGUNAN (dipinjam − true power)** | **1.068.307 invUSD** |
| Posisi pada harga sebenarnya | underwater (debt 1.999.468 > true power 931.160) |

### Test 2 — `test_Control_NoDonation_BorrowLimitedToTrueValue` ✅

Deposit 195.000 INV yang sama TANPA donasi: true borrowing power 931.160 invUSD,
pinjam 99% (= 921.848 invUSD) berhasil, upaya pinjam 2× true power revert persis
`"Solvency check failed"`. Deposit saja tidak menggerakkan harga feed (di-assert ±0,1%).

### Test 3 — `test_DonationAlone_MovesFeedPrice` ✅

Donasi 10.000 INV saja (tanpa deposit/pinjam): rate 1,0417 → 1,0864 INV/sINV,
feed $7,6526 → $7,9815 (**+4,3%**). Saldo INV vault naik tepat 10.000 INV —
donasi menetap di saldo vault, tidak tersapu ke escrow.

### Exit-liquidity (diukur di Test 1)

| Item | Nilai |
| --- | --- |
| freePsmAssets (PSM invUSD) | **235.157 USDS** (18 desimal — BUKAN USDC, koreksi TRIAGE) |
| invUSD Coin totalSupply sesudah pinjam | 2.510.495 (510.962 awal + 1.999.468 dipinjam + bunga) |
| `getSellAmountOut(borrowed)` | 1.999.468 USDS — melebihi isi PSM, jadi exit penuh mustahil |
| Sell 100.000 invUSD dieksekusi | **99.999 USDS diterima** (~1:1, minus rounding PSM vault) |

Artinya: jalur keluarnya nyata (sell bekerja 1:1), tapi kapasitasnya dibatasi isi PSM
(~235.157 USDS). Inilah batas atas dampak realistis.

---

## 4. Yang di-disclose sebagai setup (bukan mekanisme)

- **Akun uji didanai dengan `deal`.** Penyerang adalah alamat fresh yang diberi 700.000 INV
  via `deal` (fork cheatcode) — ini setup, bukan bagian dari bug. Di mainnet, penyerang
  butuh membeli/memiliki INV sungguhan senilai itu.
- **Tidak ada perubahan state governance.** Tidak ada unpause, tidak ada perubahan parameter,
  tidak ada funding pasar. Semua kontrak dipakai apa adanya di blok fork.
- **Feed fresh pada blok fork.** `updatedAt` feed 1796033963 = timestamp blok fork; tidak ada
  staleness (threshold 24 jam) dan tidak ada unwind harga. Donasi tidak mengubah `updatedAt`
  (feed bawah ChainlinkCurveFeed tidak bergerak) — justru itu intinya: harga bergerak tanpa
  satu pun pertahanan yang terpicu.
- **Bunga yang terakru di `adjust` pertama** (fork block timestamp vs `lastAccrue`) tidak
  material: debt akhir 1.999.468 = jumlah yang diminta (di-assert ±1%).

---

## 5. Batasan yang ditemukan saat PoC (tidak ada di TRIAGE)

1. **`depositLimit()` sINV = 428.000 INV (total).** Deposit 543.000 INV (rencana awal TRIAGE
   untuk mencapai 70% supply) revert dengan custom error `AboveDepositLimit()`. Maksimal
   mint lewat deposit = 428.000 − 232.724 = ~195.276 INV → ~187.197 sINV (45,59%).
   Ambang profitabilitas TRIAGE §1.4 (f > 60,6%) **tidak bisa dicapai lewat deposit saja**.
   Penyerang yang mau >60,6% harus membeli sINV di pasar sekunder — likuiditasnya tidak
   diverifikasi di sini, dan itu menambah biaya/risiko (membeli sINV justru menaikkan harga
   yang harus dibayar). Ini memperkuat penilaian Low.
2. **PSM asset = USDS (18dp), bukan USDC (6dp).** Koreksi fakta TRIAGE §1.3/§1.4/§4.
3. **Donasi TIDAK tersapu.** `afterDeposit` hanya jalan saat ada deposit baru; donasi polos
   menetap di `balanceOf(sINV)` (dibuktikan Test 3: saldo naik tepat sebesar donasi).
   `totalAssets()` menghitung `invEscrow.balance() + asset.balanceOf(address(this))`, jadi
   donasi menaikkan totalAssets 1:1 — terlepas dari `lockedRevenue` (tidak berubah oleh donasi).

---

## 6. Verdict PoC

**CONFIRMED — mekanisme terbukti dengan angka.** Donasi INV polos ke vault sINV
menaikkan harga feed ERC4626Feed tanpa pertahanan apa pun, dan Lender invUSD mengizinkan
pinjaman 1.999.468 invUSD terhadap agunan yang pada harga sebenarnya hanya menopang
931.160 invUSD — **1.068.307 invUSD tanpa agunan**. Kontrol dan uji isolasi membuktikan
donasi adalah penyebabnya, dan jalur keluar (sell ke PSM) bekerja 1:1 sampai batas
235.157 USDS.

**Severity yang jujur: Low.** Ekonomi live tidak menguntungkan penyerang (modal ~$5,1 jt
untuk mencetak ~$1,07 jt invUSD yang sebagian besar tidak bisa dicairkan, posisi
underwater setelah harga normal), dan depositLimit membatasi skala lewat minting.
Ini cacat desain feed/oracle yang nyata — bukan High. Jangan oversell ke juri.

Langkah berikut (per perintah Ndan 30 Nov 17:46 WIB): validasi penuh sebelum apa pun
dilaporkan — duplicate review #2, cek live state di blok fresh, second opinion Groq,
validasi draf terhadap aturan bounty — hasilnya di `VALIDATION.md`. Draf laporan
(`REPORT-DRAFT.md`) hanya dibuat bila verdict VALID. **Tidak ada submit tanpa
persetujuan Ndan.**
