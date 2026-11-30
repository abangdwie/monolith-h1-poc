# REVIEW INDEPENDEN #1 — H1 Mantis Monolith (otak lain, Gemini ditugaskan)

> **Reviewer:** subagent independen #1 (bukan penulis TRIAGE/PoC/VALIDATION).
> **Tanggal:** 30 Nov 2026 ~18:30 WIB. **Metode:** derivasi ulang dari source ter-deploy
> (Blockscout-verified), baca ulang kode primer baris-per-baris, cek live state di blok fresh
> via `cast` (read-only), grep audit independen, audit draf (panjang + assetId),
> analisis adversarial. **Tidak ada submit, wallet, atau signing.**
> **File yang direview:** `TRIAGE.md` §1, `poc-h1/POC.md`, `poc-h1/VALIDATION.md`,
> `poc-h1/REPORT-DRAFT.md`, `poc-h1/test/H1PoC.t.sol` (dibaca saja).
> **File ini tidak mengubah file lain.**

## 0. DUA BLOKIR YANG HARUS DIBACA DULU (bukan cacat H1 — cacat proses review ini)

### Blocker A — PoC fork TIDAK bisa saya jalankan ulang
Saat saya menjalankan `find` atas direktori kerja, hasil exec itu gagal **execution-risk
check** (system notice): direktori berisi repo git (hooks) + proyek Foundry, sehingga
menjalankan `forge test` / `forge build` di `poc-h1/` atau perintah git di `repo/`
dilarang — konten itu bisa menjalankan kode saat diproses biasa. Saya TIDAK membuat
pengecualian sendiri.
- **Akibat:** langkah tugas "jalankan ulang PoC dari clean di blok TERBARU" **tidak
  saya lakukan**. Yang saya lakukan sebagai pengganti: (1) baca `H1PoC.t.sol` baris per
  baris dan verifikasi aritmetikanya terhadap angka live; (2) baca log `forge-test-run1.log`
  + `forge-test-run2.log` (keduanya 3/3 hijau, nilai identik — dibaca, bukan dijalankan);
  (3) cek ulang semua angka baseline live di blok fresh via `cast` (lihat §2).
- **Yang dibutuhkan:** keputusan Ndan/parent apakah `forge test` di `poc-h1/` boleh
  dijalankan (oleh agen yang berwenang) — atau terima verifikasi statis + live-read ini
  sebagai pengganti. **Jangan submit sebelum blokir ini diputuskan.**

### Blocker B — Second opinion Gemini TIDAK berhasil didapat
- Kunci Gemini utama (`custom.gemini`): **503 UNAVAILABLE** pada 4 model
  (gemini-3.8-flash, gemini-3.5-flash, gemini-3.6-flash, gemini-3.7-flash); satu
  percobaan gemini-4-neon terpotong service restart.
- Kunci Gemini Hermes (`custom.gemini-hermes`, `chat.py ask`): **2× timeout baca 60 detik**.
- Total 7 percobaan gagal. Opini Groq di VALIDATION.md §4 **tidak saya klaim ulang
  sebagai opini Gemini**. Bila parent menginginkan opini model kedua yang baru,
  ulangi pemanggilan Gemini saat API pulih (atau tugaskan model lain dan catat
  namanya dengan jujur — jangan tulis "Gemini" bila yang menjawab bukan Gemini).

---

## 1. Verdict saya: VALID sebagai Low

**Tidak ada cacat fatal yang saya temukan.** Mekanisme benar ujung-ke-ujung, angka live
masih berlaku di blok fresh, bukan duplikat dari audit mana pun, draf akurat dan
batas-batasnya lolos. Severity Low jujur (bukan oversell, bukan downgrade paksa).

Dua catatan jujur yang tetap berlaku (bukan alasan menolak): (1) risiko "known risk"
dari peringatan NatSpec sINV — argumen penolakan terkuat, lihat §6; (2) ekonomi
penyerang negatif pada skala yang bisa dicapai — justru itulah alasan Low, bukan
alasan TIDAK VALID.

---

## 2. Derivasi ulang mekanisme dari source ter-deploy (referensi saya sendiri)

Sumber: `sInv.sol` dari Blockscout `getsourcecode` untuk
`0x08d23468A467d2bb86FaE0e32F247A26C7E2e994` (ContractName `sINV`, compiler 0.8.21,
verified); `feeds/ERC4626Feed.sol`; `repo/src/Lender.sol` (monolith @ `3511ab54`).

### 2.1 sINV — donasi menaikkan totalAssets 1:1 (terbukti dari kode deploy)
```solidity
// sInv.sol totalAssets()
invBal = invEscrow.balance() + asset.balanceOf(address(this));
if (periodsSinceLastBuy > 1) return invBal;
lockedRevenue = remainingLastRevenue + _periodRevenue;
actualAssets = invBal > lockedRevenue ? invBal - lockedRevenue : 0;
```
- Donasi INV polos → `asset.balanceOf(address(this))` +D → `invBal` +D.
  `lockedRevenue` **tidak berubah** oleh donasi (hanya `buyDBR()` yang memanggil
  `updatePeriodRevenue`). Jadi `totalAssets` +D, 1:1. ✓ (Klaim TRIAGE §1.1 benar.)
- `previewRedeem(1e18) = convertToAssets(1e18) = 1e18 * totalAssets / totalSupply`
  (solmate ERC4626, `mulDivDown`). Naiknya totalAssets langsung menaikkan harga
  per share. ✓

### 2.2 afterDeposit — donasi TIDAK bisa dibersihkan (temuan tambahan saya, lihat §3)
```solidity
function afterDeposit(uint256, uint256) internal override {
    if (totalSupply < MIN_SHARES) revert BelowMinShares();
    if (totalAssets() > depositLimit) revert AboveDepositLimit();
    uint256 invBal = asset.balanceOf(address(this));
    if (invBal > minBuffer) { invMarket.deposit(invBal - minBuffer); }
}
```
- Live `minBuffer() = 0` (saya baca on-chain, §4). Jadi deposit berikutnya menyapu
  **seluruh** `balanceOf(this)` ke `invMarket` — TAPI `invEscrow.balance()` juga
  dihitung di `totalAssets()`, jadi penyapuan **tidak mengubah totalAssets sama
  sekali**. Inflasi harga tidak bisa dinormalisasi oleh deposit orang lain. ✓
- `sweep(token, amount, to)` hanya gov, dan **revert bila token adalah INV atau DBR**
  — gov tidak bisa mengeluarkan donasi INV dari vault. ✓
- `buyDBR()`: `updatePeriodRevenue(exactInvIn)` (+lockedRevenue) + `transferFrom`
  INV masuk (+invBal) → `totalAssets` tidak berubah saat itu; kunci (lockedRevenue)
  meluruh linear selama ~1–2 minggu, lalu totalAssets kembali naik. Jadi buyDBR
  **tidak bisa** dipakai untuk menekan harga. Klaim "netral" di TRIAGE benar. ✓

### 2.3 ERC4626Feed — harga = Chainlink × previewRedeem, tanpa pertahanan
```solidity
(uint80, int256 normalizedPrice, , uint256 updatedAt, ) = feed.latestRoundData();
uint256 rate;
try vault.previewRedeem(SCALE) returns (uint256 r) { rate = r.divWadDown(assetScale); }
catch { rate = vault.convertToAssets(SCALE).divWadDown(assetScale); }
assetToUsdPrice = int256(uint256(normalizedPrice) * rate / SCALE);
```
- `assetScale = 10**decimals(INV) = 1e18`, jadi `rate = previewRedeem(1e18)` persis.
  Harga feed = harga Chainlink × rate. Tidak ada TWAP, tidak ada batas perubahan,
  tidak ada validasi rate. `updatedAt` diteruskan dari feed bawah — donasi tidak
  menyentuh `updatedAt`, jadi tidak ada pemicu staleness. ✓
- Constructor mewajibkan `feed.decimals() == 18 && vault.decimals() == 18` —
  klaim reviewer Groq soal "Chainlink 8 desimal" **pasti salah** (kontrak tidak
  akan ter-deploy bila feed 8 desimal). Saya verifikasi: feed bawah `decimals() = 18`
  (dari `sinv_live_state.txt` + hitungan harga §4). ✓

### 2.4 Lender — pinjam lewat adjust(), solvency pakai harga feed live
```solidity
// adjust(): increaseDebt(account, amount); coin.mint(msg.sender, amount); ...
(price, reduceOnly, ) = getCollateralPrice();
require(!reduceOnly, "Reduce only");
borrowingPower = price * collateralBalances[account] * collateralFactor / 1e18 / 10000;
require(debtBalance <= borrowingPower, "Solvency check failed");
// getCollateralPrice(): reduceOnly=true hanya bila price==0, feed revert,
// staleness > threshold (86.400 dtk; lalu unwind linear 24 jam ke 0),
// atau totalDebt > totalCollateralValue.
// getFeedPrice(): feedDecimals(18)+tokenDecimals(18)=36 -> price = feedPrice (18 desimal).
// increaseDebt(): guard maxBorrowDeltaBps hanya membatasi selisih rounding
// (actual <= requested * (10000+maxBorrowDeltaBps)/10000). Bukan guard harga.
// TIDAK ADA fungsi borrow(). TIDAK ADA guard maxDrop/lastPrice.
```
- Semua klaim VALIDATION.md §4 soal fabrikasi Groq **saya konfirmasi dari kode**:
  tidak ada `borrow()`, tidak ada cek `maxDrop`/`lastPrice`. ✓
- Saat borrow dengan harga terinflasi: `totalCollateralValue =
  collateral.balanceOf(Lender) * price / 1e18` juga terinflasi, jadi
  `totalDebt > totalCollateralValue` tidak terpicu → `reduceOnly` tetap false. ✓
- `sell()`: burn Coin, `freePsmAssets -= assetOut`, bayar dari PSM vault —
  jalur keluar nyata, kapasitas = isi PSM. ✓

### 2.5 Rantai sebab-akibat (tulis ulang saya)
Donasi INV → `balanceOf(sINV)` +D → `totalAssets` +D → `previewRedeem` naik →
`ERC4626Feed.latestRoundData` naik seketika (tanpa TWAP/bounds, `updatedAt` tetap
fresh) → `Lender.getCollateralPrice` naik, `reduceOnly` tetap false →
`borrowingPower` naik → `adjust()` meminjam invUSD di atas nilai sebenarnya.
**Setiap langkah terverifikasi dari kode deploy, bukan dari ringkasan.**

---

## 3. Observasi tambahan saya: inflasi harga bersifat PERMANEN (memperkuat, bukan melemahkan)

Dari aritmetika ERC4626 + `totalAssets()` di atas:
- **Deposit baru tidak mengubah rate:** `rate' = (A+D)/(S+D/r) = r`.
- **Redeem tidak mengubah rate:** `rate' = (A−s·r)/(S−s) = r`.
- **Sweep afterDeposit tidak mengubah totalAssets** (escrow ikut dihitung, §2.2).
- **buyDBR tidak menekan harga** (§2.2). **Gov tidak bisa sweep INV** (§2.2).
- **Kesimpulan:** sekali donasi masuk, harga per share yang terinflasi **bertahan
  sampai donasi itu ditarik keluar — dan penarikan pun menjaga rate tetap** (yang
  keluar hanya nilai donasinya, ditransfer ke redeemer). Tidak ada jendela waktu
  sempit: penyerang tidak harus meminjam di blok yang sama dengan donasi.
- Dampak ke laporan: ini **memperkuat** H1 (serangan tidak bergantung pada race
  satu blok), tapi tidak mengubah severity — ekonomi tetap membatasi (lihat §5).
  Draf tidak mengklaim ini; boleh ditambahkan satu kalimat bila mau, bukan wajib.

---

## 4. Live state fresh — saya baca sendiri (blok 26.527.717, ~18:19 WIB 30 Nov 2026)

RPC `https://eth.drpc.org`, `cast` read-only. Bandingkan dengan blok fork 26.527.513:

| Item | Blok fork 26.527.513 | Blok fresh 26.527.717 (saya) | Kesimpulan |
|---|---|---|---|
| sINV totalAssets | 232.724,72 INV | 232.724,87 INV | +0,15 (yield wajar), stabil |
| sINV totalSupply | 223.412,99 sINV | 223.412,99 sINV | identik |
| previewRedeem(1e18) | 1,0416794 | 1,0416801 | drift +0,00007%, stabil |
| `previewRedeem == totalAssets/totalSupply` | — | selisih **0,0** (saya hitung) | konsistensi internal ✓ |
| depositLimit() | 428.000 INV | 428.000 INV | cap masih berlaku |
| minBuffer() | — | **0** | sweep penuh ke escrow (§2.2) |
| INV balanceOf(sINV) | 0 | 0 | semua INV di escrow |
| Feed latestRoundData | $7,652628 | $7,652633 | stabil; updatedAt fresh |
| Lender getCollateralPrice | $7,6526 / false / true | $7,6526 / **false** / **true** | stabil |
| Lender freePsmAssets | 235.157,31 | 235.157,31 | identik |
| Lender totalPaidDebt | 274.488,45 | 274.488,45 | identik |
| Coin totalSupply | 510.962,85 | 510.962,85 | identik |
| PSM asset symbol/decimals | USDS / 18 | **USDS / 18** (saya baca) | koreksi TRIAGE benar ✓ |

Angka baseline PoC masih berlaku penuh di blok fresh. Tidak ada perubahan state yang
membatalkan temuan.

---

## 5. Verifikasi ekonomi — saya hitung ulang (bukan kutip)

- **Borrowing power (saya hitung dari angka live):**
  inflated = 16,59836775 × 187.197 × 0,65 ≈ **2.019.665** (PoC: 2.019.664 ✓);
  true = 7,652628 × 187.197 × 0,65 ≈ **931.110–931.160** (PoC: 931.160; selisih
  ~50 dari pembulatan angka saya, 0,005% — bukan kesalahan faktual);
  unbacked = 1.999.468 − 931.160 = **1.068.308** (PoC: 1.068.307 ✓).
- **Ambang profit:** profit > 0 mensyaratkan `1,65f − 1 > 0` → **f > 60,6%** ✓
  (rumus TRIAGE §1.4 saya turunkan ulang dan cocok; pada f=0,7, D > ~368 ribu INV
  untuk balik modal ✓).
- **Cap minting:** headroom = 428.000 − 232.724,87 = 195.275 INV → ~187.448 sINV →
  **45,62%** supply (PoC: 45,59% ✓). Di bawah ambang 60,6% — lewat deposit saja
  profit **mustahil**. ✓
- **Shortfall protokol:** debt 1.999.468 − nilai sebenarnya agunan
  (187.197 × $7,6526 = $1.432.477) = **$566.991 ≈ $567 ribu** ✓.
  Distingsi draf benar: "unbacked 1.068.307" = pinjaman di atas batas LTV 65%;
  "$567 ribu" = kerugian protokol bila default DAN nilai donasi sudah diekstrak
  redeemer lain lebih dulu. Bila likuidasi cepat pada harga terinflasi, shortfall
  lebih kecil (saham sitaan masih bernilai ~$3,1 jt pada harga terinflasi). ✓
- **P&L penyerang:** outlay 695.000 INV ≈ $5,1 jt; default → terima ≤ ~$285 ribu
  (PSM ~$235 ribu + DEX ~$50 ribu) → rugi ~$4,8 jt; lunasi + redeem → pulih
  422.921 INV ≈ $3,1 jt → rugi ~$2 jt. Negatif di semua skenario. ✓
- **Varian yang saya cek dan TIDAK mengubah Low:**
  - *Donate-first lalu deposit:* lebih buruk — deposit pada rate terinflasi
    mencetak saham lebih sedikit (195.000/2,2594 ≈ 86 ribu sINV).
  - *Beli sINV di pasar sekunder:* supply total cuma 223 ribu sINV (~$1,7 jt);
    membeli >60% akan menggerakkan harga sendiri dan likuiditasnya tidak ada
    buktinya memadai. Bukan jalan pintas yang kredibel.
  - *Flash loan untuk donasi:* donasi 500 ribu INV hasil flash loan tetap harus
    dibayar kembali; hasil jual invUSD maks ~$285 ribu << $3,7 jt donasi.
    Flash loan tidak mengubah ekonomi.
  - *buyDBR:* netral terhadap harga (§2.2); bukan jalan pintas.
  - *Tunggu depositLimit dinaikkan guardian:* aksi governance, bukan primitif
    penyerang; di luar model ancaman.

---

## 6. Cek duplikat — saya grep sendiri auditnya (bukan kutip VALIDATION.md)

| Pola | CS Okt 2025 | CS re-audit Mar 2026 | Sherlock Des 2025 | yAudit Jun 2025 | Nemesis Apr 2026 |
|---|---|---|---|---|---|
| `sINV` | **0** | **0** | **0** | **0** | **0** |
| `ERC4626Feed` | **0** | **0** | **0** | **0** | **0** |
| `donat` | 4 | 4 | — | 2 | 0 |

Konteks `donat` yang ada (saya baca barisnya):
- **CS-008** (CS Okt l.518): donasi ke **PSM vault** untuk amplifikasi kerugian
  rounding buy/sell. Vault berbeda, efek berbeda. Bukan duplikat. ✓
- **Note 8.7** (l.1720): donasi agunan **ke kontrak Lender**, dinilai benign.
  Target berbeda. Bukan duplikat. ✓
- **yAudit Info #5** (l.489, l.499): peringatan generik soal `balanceOf()` di
  **Monolith Vault** (Coin vault), "no direct impact", fix MIN_SHARES untuk
  first-deposit. Vault berbeda, tanpa jalur oracle/borrow. **Prior art terdekat**,
  tapi root cause + jalur + dampak berbeda. Bukan duplikat — dan draf sudah
  mengungkapkannya sebagai related prior art. ✓
- Sherlock: feed hanya mock. Nemesis: tidak ada yang menyentuh feed/sINV. ✓

### Argumen penolakan TERKUAT (adversarial — saya nilai dengan jujur)
**Peringatan NatSpec sINV** (saya verifikasi verbatim dari source ter-deploy):
*"Any protocol in which sudden, large and atomic increases in the value of an asset
may be a security risk should not integrate this vault."*
- Donasi 500 ribu INV **adalah** "sudden, large and atomic increase in the value
  of an asset". Juri bisa berargumen kelas risikonya sudah diperingatkan oleh
  penulis vault itu sendiri — dan Monolith tetap mengintegrasikannya.
- **Penilaian saya:** ini risiko residual #1 yang sah, tapi **bukan duplikat**.
  Peringatan itu generik, ada di repo pihak ketiga (bukan di audit Monolith,
  kontes, atau Known Issues bounty), dan tidak pernah menjelaskan jalur
  donasi → feed → pinjam tanpa agunan. Counter di draf sudah memadai.
  Probabilitas juri memakai argumen ini untuk menolak/men-downgrade: nyata,
  tapi bukan mayoritas — temuan dengan PoC + jalur baru biasanya tetap
  dinilai dari root cause + jalur + dampak (aturan Mantis).
- Argumen penolakan #2 — "keluarga donasi-inflasi sudah didokumentasikan"
  (yAudit #5, CS-008, CS-022): ketiganya vault/efek berbeda (lihat tabel di atas);
  Mantis menilai duplikat dari root cause, dan root cause H1 (feed membaca rate
  vault mentah) tidak ada di ketiganya. Counter draf memadai.
- Argumen penolakan #3 — "ekonomi tidak realistis → Informational": P&L
  penyerang negatif, tapi shortfall protokol ~$567 ribu + 1,07 jt invUSD
  tercetak tanpa agunan adalah dampak nyata dengan PoC; kriteria Low memang
  untuk "limited impact". Downgrade mungkin, penolakan mentah kurang berdasar.

---

## 7. Audit draf REPORT-DRAFT.md — saya ukur sendiri

| Cek | Hasil saya |
|---|---|
| Title 95 karakter (≤200) | ✅ lolos |
| Description 7.546 karakter (≤20.000) | ✅ lolos |
| pocText 1.280 karakter (≤16.000) | ✅ lolos |
| Deskripsi 3 aset: 497 / 494 / 500 karakter (≤4.000) | ✅ lolos |
| AssetId vs `list_bounties.json` (21 aset): `cmuzyolhr000e06jt4waw0uqc` = feed `0x5221571f…`, `cmuzyolhr000a06jtgoliqyhe` = Lender `0xf8B349dA…`, `cmuzyolhr000c06jt16e3iks7` = sINV `0x08d23468…` — ketiganya `inScope: true`, identifier cocok case-insensitive | ✅ lolos |
| Klaim faktual draf vs kode/live | ✅ akurat; satu nuansa di bawah |
| pocLinks | ⏳ TBD — repo publik belum dibuat (langkah pre-submit, butuh perintah Ndan) |

**Satu nuansa (bukan kesalahan):** draf menulis donasi "stays in the vault balance"
karena `afterDeposit()` hanya menyapu saat ada deposit baru. Itu benar untuk urutan
serangan yang dideskripsikan. Yang lebih kuat (temuan saya §3): **sekalipun ada
deposit setelah donasi, totalAssets tidak berubah** karena sweep masuk ke escrow
yang ikut dihitung — inflasi bersifat permanen. Boleh ditambahkan satu kalimat ke
draf, tidak wajib.

**Tidak ada koreksi faktual lain yang saya temukan pada draf.**

---

## 8. Second opinion Gemini — TIDAK DIDAPAT (dicatat, bukan disembunyikan)

- `custom.gemini` (kunci utama): 503 UNAVAILABLE pada gemini-3.8-flash,
  gemini-3.5-flash, gemini-3.6-flash, gemini-3.7-flash; gemini-4-neon terpotong
  service restart.
- `custom.gemini-hermes` (kunci Ndan): 2× timeout baca 60 detik.
- **Kesimpulan:** opini Gemini tidak tersedia pada sesi ini. Review ini berdiri di
  atas verifikasi independen saya sendiri + opini Groq yang sudah ada di
  VALIDATION.md §4 (yang saya verifikasi klaim-klaimnya dari kode — fabrikasi
  `borrow()`/maxDrop dan "Chainlink 8 desimal" saya konfirmasi sebagai fabrikasi
  dari kode deploy; penolakan rating Medium saya konfirmasi dari data).
- **Rekomendasi:** ulangi pemanggilan Gemini saat API pulih sebelum submit, bila
  parent menginginkan opini model kedua yang benar-benar baru. Jangan tulis
  "second opinion Gemini" di laporan bila tidak ada jawabannya.

---

## 9. Verdict akhir

**VALID — layak submit sebagai Low ($250–500 bila diterima).**

Mekanisme terbukti dari kode deploy, angka live stabil di blok fresh, bukan duplikat,
draf akurat, semua batas dan assetId lolos. Tidak ada guard yang terlewat, tidak ada
varian murah yang mengubah Low, dan argumen penolakan terkuat (NatSpec warning)
sudah di-counter dengan jujur di draf.

**Syarat sebelum submit (di luar isi temuan):**
1. Putuskan Blocker A: jalankan ulang PoC fork (butuh otorisasi menjalankan
   `forge test` di `poc-h1/`) atau terima verifikasi ini sebagai pengganti.
2. (Opsional tapi disarankan) dapatkan opini Gemini saat API pulih.
3. Publikasikan `poc-h1/` ke repo GitHub publik untuk `pocLinks`, lalu submit —
   keduanya tetap butuh persetujuan Ndan atas draf final.

**H4 FiRM tidak disentuh. Tidak ada submit yang dilakukan.**
