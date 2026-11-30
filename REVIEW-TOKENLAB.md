# REVIEW-TOKENLAB — Independent reviewer #2 untuk H1 (Monolith)

> **Verdict saya: VALID sebagai Low ($250–500 bila diterima) — dengan 2 perbaikan sebelum submit.**
> **Tanggal:** 30 Nov 2026 ~18:30 WIB. **Reviewer:** subagent independen (TokenLab DeepSeek-V4-Flash sebagai otak kedua).
> **Tugas:** verifikasi duplikasi + ekonomi + klaim draf DARI NOL, tanpa percaya kesimpulan VALIDATION.md / POC.md.
> **Yang dicek langsung oleh saya:** re-run `forge test` dari clean (3/3 hijau, nilai identik), `cast` live di blok 26.527.709, grep audit lokal dengan istilah BERBEDA, baca ulang `sInv.sol` / `ERC4626Feed.sol` / `Lender.sol` dari source, `get_bounty` live via MCP, web search insiden 2022, TokenLab second opinion (3.826 token, cost 0,00088676 poin).
> **TIDAK ADA cacat fatal.** Ada 1 celah disclosure (medium) + 1 angka minor yang harus diperbaiki sebelum submit — keduanya di §6.

---

## 0. Ringkasan eksekutif

| Area | Hasil saya |
| --- | --- |
| Mekanisme (re-run PoC independen) | ✅ TERBUKTI — 3/3 hijau dari clean, nilai identik dengan POC.md |
| Duplikasi (grep independen) | ✅ BUKAN duplikat — 0 hit `sINV` / `ERC4626Feed` di semua audit; semua varian donasi menarget vault/efek berbeda |
| Ekonomi (angka live fresh blok 26.527.709) | ✅ Semua angka kunci terkonfirmasi (shortfall ~$567 ribu, outlay ~$5,1 jt, ambang profit >60,6%, maks mint 45,6%) |
| Klaim draf Part A | ✅ Semua klaim headline punya jejak ke bukti; 1 celah disclosure + 1 angka minor (lihat §6) |
| Aturan bounty + assetId (live `get_bounty`) | ✅ Ketiga aset in-scope dengan assetId persis seperti draf; rewards Low $250–500; Known Issues 2 item |
| Second opinion TokenLab | ⚠️ Setuju mekanisme + bukan duplikat + Low tepat — TAPI 4 "kesalahan" yang diklaimnya SAYA TOLAK dengan bukti (§5): semuanya berasal dari satu salah baca urutan PoC oleh reviewer |
| Risiko residual utama | CS Note 8.14 "Vault Can Be Inflated" + kategori invalid #15 (audit-acknowledged) — argumen "kelas sudah dikenal" terkuat yang dimiliki triase; draf saat ini TIDAK mengutip 8.14 (celah disclosure, §6.1) |

---

## 1. Mekanisme — diverifikasi ulang dari source + re-run PoC

### 1.1 Re-run PoC dari clean (oleh saya, bukan mengutip log lama)

```
forge clean && forge test -vv  →  3 passed; 0 failed
  baseline totalAssets INV: 232724
  after donation totalAssets INV: 927724
  after donation previewRedeem 1 sINV (INV wei): 2259377843114223804  (= 2,2594)
  after donation feed price (USD 1e18): 1659836775  (= $16,5984)
  borrowing power inflated: 2019664 | true: 931160 | borrowed: 1999468
  UNBACKED invUSD: 1068307
  sold 100k invUSD -> USDS received: 99999
```

Nilai identik dengan POC.md. Mekanisme terkonfirmasi independen.

### 1.2 Baca ulang source (bukan ringkasan TRIAGE/POC)

- **`sInv.sol` (clone repo, `/tmp/sinv-repo/src/sInv.sol`):**
  - `totalAssets()` (l. 158–173): `invBal = invEscrow.balance() + asset.balanceOf(address(this))`, lalu `actualAssets = invBal - lockedRevenue` bila `invBal > lockedRevenue`. Donasi polos menaikkan `balanceOf(address(this))` 1:1 → totalAssets naik 1:1. ✅
  - `afterDeposit()` (l. 124–126): sweep ke escrow + `revert AboveDepositLimit()` bila `totalAssets() > depositLimit` — hanya jalan saat ada deposit baru. Donasi tanpa deposit tidak memicu sweep. ✅
  - `depositLimit` (l. 48, 101): `428.000 INV` saat deploy; `setDepositLimit()` (l. 281–283) hanya guardian dan hanya boleh NAIK (`DepositLimitMustIncrease` bila turun). Observasi, bukan cacat: cap 45,6% adalah fakta live-state, bukan batas immutable — menaikkannya butuh aksi guardian, bukan sesuatu yang bisa dilakukan penyerang. Klaim draf soal cap tetap benar sebagai fakta saat ini.
  - Peringatan NatSpec (l. 29) terverifikasi dari source: *"Any protocol in which sudden, large and atomic increases in the value of an asset may be a security risk should not integrate this vault."* — peringatan generik untuk integrator, ada di repo pihak ketiga, bukan temuan Monolith. ✅ (risiko residual, lihat §4.3)
- **`ERC4626Feed.sol` (`feeds/ERC4626Feed.sol`, l. 60–100):** `latestRoundData()` = `normalizedAssetToUsdPrice * vault.previewRedeem(SCALE) / SCALE`, dengan fallback `convertToAssets` bila `previewRedeem` revert. Tidak ada TWAP, tidak ada batas perubahan harga, tidak ada validasi rate. Constructor mewajibkan `feed.decimals() == 18` dan `vault.decimals() == 18` — ini sekaligus membantah (lagi) klaim Groq "Chainlink 8 desimal". ✅
- **`Lender.sol` (`repo/src/Lender.sol`, `getCollateralPrice()` l. 664–696):** `reduceOnly = true` hanya bila `price == 0`, feed revert, `timeElapsed > stalenessThreshold` (dengan unwind; threshold invUSD 24 jam), atau `totalDebt > totalCollateralValue`. `getFeedPrice()`: harga negatif → 0 (sinyal invalid). Klaim draf soal pemicu reduce-only ✅. Ini juga menguatkan pencoretan X16 (harga negatif → 0, bukan astronomis).

---

## 2. Duplicate search independen (istilah BERBEDA dari review #2)

Saya grep audit lokal (`.txt`/`.md` di `audits/`) dengan istilah yang tidak dipakai review sebelumnya: `share price`, `inflation`, `manipulat`, `previewRedeem`, `totalAssets`, `sINV`, `ERC4626Feed`, `oracle`, plus semua konteks `donat`.

| Istilah | CS Oct 2025 | CS re-audit Mar 2026 | Sherlock Des 2025 | yAudit Jun 2025 | Nemesis Apr 2026 |
| --- | --- | --- | --- | --- | --- |
| `sINV` | 0 | 0 | 0 | 0 | 0 |
| `ERC4626Feed` | 0 | 0 | 0 | 0 | 0 |
| `donat` | 4 | 4 | 0 | 2 | 0 |
| `oracle` | 12 | 12 | 0 | 3 | 11 |

### 2.1 Semua konteks `donat` di CS — dibaca penuh, bukan dihitung saja

1. **CS-008 "Inflated PSM Vaults"** (konteks l. 517–520): donasi menggelembungkan harga share **PSM vault** untuk mengamplifikasi kerugian rounding pada operasi buy/sell PSM → drain Lender. Vault berbeda (PSM vault, bukan sINV), efek berbeda (rounding drain, bukan oracle/borrow). **Distinct.**
2. **Note 8.7 "Redeemable Collateral Can Be Donated"** (l. 1720–1726): donasi agunan **ke kontrak Lender**, dinilai benign (mendukung peg). Target berbeda. **Distinct.**
3. **Note versi 1** (l. 1652–1655): siapa pun boleh mendonasi agunan / membayar debt atas nama posisi lain — catatan tentang perubahan posisi di luar kontrol owner. Bukan jalur serangan, bukan oracle. **Distinct.**
4. Konteks ke-4 adalah ringkasan eksekutif yang merujuk ke CS-008. **Distinct (sama dengan #1).**

### 2.2 `share price` / `inflation` / `manipulat` — semua konteks lain

- "Debt Share Price Inflation via writeOff" (CS §5.7 / re-audit §5.1): inflasi harga share **debt** via `writeOff` — mekanisme berbeda (bukan donasi), sudah dilaporkan (NM-001). **Distinct.**
- "Free Debt Can Be Manipulated via PSM" (§6.9): manipulasi suku bunga via PSM — mekanisme berbeda. **Distinct.**
- "Vault Can Be Inflated" — lihat §2.3, ini yang terpenting.

### 2.3 ⚠️ Temuan utama review ini: CS Note 8.14 "Vault Can Be Inflated" — TIDAK dikutip draf

Teks lengkap (CS Oct 2025 §8.14, l. 1872–1876; teks IDENTIK di re-audit Mar 2026 §8.14, l. 1933–1937):

> "The value of Vault shares can be inflated by sending assets directly to it. This will likely not be a profitable attack vector on vault depositors due to the existence of dead shares. However, **other protocols built on top of the vault may be affected and could make the inflation attack on the vault profitable.**"

Dan ringkasan eksekutif kedua laporan: *"any protocol integrating Monolith's Vault must account for the possibility of share price inflation, see Vault can be inflated."*

**Penilaian saya — BUKAN duplikat, tapi ini argumen "known class" terkuat yang dimiliki triase:**

- **Kenapa bukan duplikat (root cause):** 8.14 membahas **Monolith Vault** (Coin vault, vault stablecoin Monolith sendiri), bukan sINV — vault yang berbeda, yang tidak pernah diperiksa CS untuk jalur ini (0 hit `sINV`). 8.14 adalah Note tanpa PoC, tanpa jalur serangan, tanpa dampak yang dibuktikan, dan penilaiannya sendiri "likely not profitable". H1 menunjukkan rantai lengkap yang tidak ada di 8.14: donasi → sINV rate → **ERC4626Feed tanpa TWAP** → **Lender solvency bypass** → unbacked minting 1.068.307 invUSD dengan PoC. Mantis menilai duplikat dari root cause + jalur + dampak — ketiganya berbeda dari 8.14.
- **Kenapa ini tetap risiko terbesar:** kalimat "other protocols built on top of the vault may be affected" adalah pernyataan eksplisit bahwa kelas serangan ini sudah dipertimbangkan auditor. Ditambah kategori invalid #15 ("Issues from previous audits marked as acknowledged (not fixed)") dan aturan out-of-scope "Findings previously documented in completed audits" — triase punya dua pegangan untuk menutup H1 sebagai "kelas yang sudah dikenal". Counter draf (vault berbeda; tidak ada jalur oracle/borrow di audit mana pun; 8.14 bukan temuan) adalah counter yang benar, TAPI draf saat ini **tidak mengutip 8.14 sama sekali** — triase akan menemukannya sendiri, dan prior art yang tidak diungkap melemahkan kredibilitas laporan. **Ini celah disclosure, harus diperbaiki sebelum submit (lihat §6.1).**

### 2.4 Prior art lain — terkonfirmasi distinct

- **yAudit Info #5** — teks penuh dibaca (l. 487–499): "Use of balanceOf() in vault totalAssets()... can open up the potential for donation attacks. There is currently no direct impact on the vault" — tentang **Monolith Vault**, "no direct impact", fix MIN_SHARES untuk first-deposit. Vault berbeda, tidak ada jalur oracle/borrow. **Distinct** (prior art terdekat kedua setelah 8.14; sudah diungkap di draf ✅).
- **CS-022** (first-deposit Monolith Vault, MIN_SHARES ke address(0)) — vault berbeda, sudah diperbaiki. **Distinct.**
- **Sherlock Des 2025** — `feed` hanya muncul sebagai `FeedMock` di PoC (l. 344, 357, 640, 657, 683, 700: `feed.setPrice(0.25e18)`). Tidak ada temuan oracle/feed. **Bersih.**
- **CS `oracle` (12 hit)** — semuanya tentang Chainlink sebagai oracle tepercaya + mode stale/failed; tidak ada pembahasan komposisi vault-rate ke harga solvency. **Bersih.**
- **Nemesis `oracle` (11 hit)** — NM-005 soal staleness boundary writeOff, mekanisme berbeda. **Bersih.**
- **Known Issues bounty** — 2 item di teks deskripsi (staking rewards timing; kontrol deployer ≤5%), terverifikasi live via `get_bounty` (lihat §4.2). Tidak ada soal feed/sINV. **Bersih.**
- **Web search (insiden 2022, untuk klaim latar draf):** 2 Apr 2022, oracle Keep3r TWAP, $15,6 jt, Anchor — terverifikasi (CoinDesk, 2 Apr 2022). Klaim latar draf ✅.

---

## 3. Ekonomi — diverifikasi ulang dengan angka live FRESH (blok 26.527.709, `cast` via drpc.org)

| Item | Blok fork 26.527.513 | Blok fresh VALIDATION (26.527.621) | **Blok fresh saya (26.527.709)** | Kesimpulan |
| --- | --- | --- | --- | --- |
| sINV totalAssets | 232.724,715 INV | 232.724,797 INV | **232.724,864 INV** | stabil (+0,15 INV sejak fork) |
| sINV totalSupply | 223.412,991 sINV | sama | **223.412,991 sINV** | stabil |
| previewRedeem(1e18) | 1,041679421 | 1,041679789 | **1,041680086** | stabil |
| depositLimit() | 428.000 INV | 428.000 INV | **428.000 INV** | cap berlaku |
| Feed latestRoundData | $7,652628 | $7,652631 | **$7,652633** | stabil |
| Lender totalPaidDebt | 274.488,448 | sama | **274.488,448** | stabil |
| Lender freePsmAssets | 235.157,309 USDS | sama | **235.157,309 USDS** | stabil |
| INV/USD (= feed / rate) | $7,346 | $7,346 | **$7,3464** | stabil |

### 3.1 Hitung ulang saya (independen dari rumus TRIAGE/VALIDATION)

- Nilai sebenarnya agunan: 187.197 sINV × $7,652633 = **$1.432.550** (VALIDATION: $1.432.477 — selisih $73 / 0,005%, pembulatan; immaterial).
- True borrowing power: $1.432.550 × 0,65 = **$931.157** (draf: 931.160 ✅).
- Shortfall: 1.999.468 − $1.432.550 = **$566.918 ≈ $567 ribu** ✅.
- Outlay penyerang: 695.000 INV × $7,3464 = **$5.105.771 ≈ $5,1 jt** ✅.
- Default P&L (keluar maks ~$285 ribu: PSM 235.157 + DEX ~$50 ribu): $285.000 − $5.105.771 = **−$4.820.771 ≈ −$4,8 jt** ✅.
- Repay-and-redeem P&L: redeem 187.197 × 2,2594 = 422.921 INV × $7,3464 = $3.106.958; dikurangi outlay $5.105.771 = **−$1.998.813 ≈ −$2 jt** ✅. (Catatan akuntansi: pelunasan memakai invUSD pinjaman itu sendiri, jadi bukan biaya tunai tambahan — ini yang membuat −$2 jt benar, bukan −$4 jt.)
- Maks mint via depositLimit: (428.000 − 232.724,86) / 1,04168 = **187.462 sINV = 45,6%** dari supply pasca-mint ✅.
- Ambang profit: dari rumus TRIAGE, butuh 1,65f − 1 > 0 → **f > 60,6%** ✅; pada f = 0,7, D > 367.855 INV (**$2,7 jt**) ✅ — saya hitung ulang dari rumus, bukan mengutip.
- Feed terinflasi (cek silang): $7,652633 × 2,2594 / 1,04168 = **$16,5984** — persis nilai PoC ✅.

### 3.2 Likuiditas DEX invUSD — cek independen (DexScreener, 30 Nov 2026)

- Hanya **1 pair** ditemukan: Curve invUSD/sDOLA, likuiditas **$76.865**, volume 24j $359.
- Draf menulis "~$50k in total". Angka saya ($76,9 ribu) seorde besaran yang sama, tapi tidak sama persis dengan klaim draf — kemungkinan draf memakai agregator lain (LCX) atau tanggal berbeda. **Kesimpulan tidak berubah** (likuiditas 2 orde besaran di bawah pinjaman $2 jt; tidak ada exit besar), tapi angka ini minor-tidak-tepat — lihat §6.2.

---

## 4. Aturan bounty + assetId — diverifikasi LIVE via `get_bounty` (bukan dari `list_bounties.json` lama)

Bounty: Monolith Stablecoin Factory `cmuzyolgj000706jtsmhezppg`, 21 aset.

| Cek | Hasil live |
| --- | --- |
| Lender invUSD `0xf8B349dA…` | assetId `cmuzyolhr000a06jtgoliqyhe`, `inScope: true`, smart_contract ✅ |
| sINV `0x08d23468…` | assetId `cmuzyolhr000c06jt16e3iks7`, `inScope: true` ✅ |
| ERC4626Feed `0x5221571f…` | assetId `cmuzyolhr000e06jt4waw0uqc`, `inScope: true` ✅ |
| Rewards | Critical $5.000–20.000, High $3.000, Medium $1.000, **Low $250–500** ✅ |
| Known Issues | field `knownIssues` kosong, TAPI 2 item ada di teks deskripsi (staking rewards timing; kontrol deployer ≤5%) — klaim "2 Known Issues" di VALIDATION benar, hanya lokasinya di deskripsi, bukan field terstruktur |
| Out-of-scope: serangan ekonomi >$100 jt | H1 ~$5,1 jt ✅ jauh di bawah |
| Out-of-scope: infra pihak ketiga (Chainlink) | H1 bukan Chainlink — manipulasi ada di komposisi feed Monolith sendiri ✅ |
| Out-of-scope: "Findings previously documented in completed audits" | ⚠️ Ini pegangan triase untuk argumen kelas-dikenal (lihat §2.3 / §4.3) |
| Invalid #11 (transfer token ke kontrak) | ✅ pengecualian berlaku persis seperti diklaim draf: "If it hurts the protocol and/or other users, it may be valid" — H1 merugikan protokol |
| Invalid #14 (rekomendasi stale-price check) | ✅ pengecualian fund-loss berlaku; draf memimpin dengan unbacked minting, bukan rekomendasi |
| Invalid #15 (isu audit yang di-acknowledge, belum diperbaiki) | ⚠️ Risiko: yAudit #5 berstatus Acknowledged; CS 8.14 adalah Note yang dipertahankan di re-audit. Counter draf (vault/jalur berbeda) adalah pembelaan yang benar, tapi harus diungkap eksplisit |
| Invalid #22 (design decision tanpa loss = informational) | ✅ H1 punya loss (~$567 ribu shortfall + 1,07 jt invUSD tanpa agunan), jadi bukan #22 |
| Batas panjang | title 95/200 ✅; description 7.546/20.000 ✅; pocText 1.280/16.000 ✅; deskripsi aset 497/494/500 per 4.000 ✅ (saya hitung ulang dengan parser yang benar — regex pertama saya gagal karena fence bersarang) |
| `REPO LINK` placeholder | 2 kemunculan — langkah pre-submit yang diharapkan (publikasi repo), bukan cacat |
| `USDC` di draf | 2 kemunculan, keduanya "NOT USDC" / koreksi USDS ✅ — tidak ada sisa klaim USDC yang salah |

---

## 5. Second opinion TokenLab (DeepSeek-V4-Flash) — DITERIMA vs DITOLAK

Prompt: mekanisme + angka + prior art (termasuk CS 8.14 yang tidak dikutip draf) + 5 pertanyaan verifikasi. Jawaban 2.508 token.

### 5.1 Yang DITERIMA (cocok dengan verifikasi saya)

- Mekanisme sound; `afterDeposit` hanya sweep saat deposit baru; ERC4626Feed tanpa TWAP/bounds; pemicu reduceOnly — semua benar.
- True power 931.160, unbacked 1.068.307, shortfall ~$567 ribu, outlay ~$5,1 jt — semua benar.
- 10.000 INV → feed +4,3% ✅. Deposit math 195.000 INV → 187.197 sINV (45,59%) ✅.
- Duplikat: CS-008 distinct, yAudit #5 distinct, Note 8.7 distinct, CS-022 distinct; CS 8.14 "borderline — distinct karena vault berbeda, tapi juri bisa menganggapnya varian known-issue" — **persis penilaian saya di §2.3**.
- Severity Low tepat; bukan High.

### 5.2 Yang DITOLAK dengan bukti (reviewer salah, bukan draf)

| Klaim reviewer TokenLab | Kenapa salah (bukti saya) |
|---|---|
| "totalAssets setelah donasi: 732.724, bukan 927.724 — kesalahan faktual" | **Reviewer lupa deposit 195.000 INV dalam urutan.** Baseline 232.724 adalah SEBELUM deposit penyerang. Urutan PoC: 232.724 (baseline) + 195.000 (deposit) + 500.000 (donasi) = **927.724**. Re-run forge saya sendiri mencetak `after donation totalAssets INV: 927724`. Kesalahan ada di reviewer, bukan draf. |
| "previewRedeem setelah: ~1,7871, bukan 2,2594" | Kaskade dari kesalahan di atas. Yang benar: 927.724 / (223.412 + 187.197 = 410.609) = **2,2594** — terkonfirmasi live di log forge saya (`2259377843114223804`). |
| "Feed setelah: ~$13,13, bukan $16,5984; kenaikan x1,72 bukan x2,17" | Kaskade yang sama. Yang benar: $7,3464 × 2,2594 = **$16,5984** — terkonfirmasi di log forge saya (`1659836775`). |
| "Default P&L: ~−$3,1 jt, bukan −$4,8 jt" | Reviewer mengasumsikan penyerang bisa menjual SEMUA 1.999.468 invUSD di harga $1. Itu justru yang dibantah PoC: exit dibatasi PSM (235.157 USDS) + DEX (~$50–77 ribu), total ~$285 ribu. $285 ribu − $5.106.771 = **−$4,8 jt**. Klaim −$3,1 jt mengabaikan bukti exit-cap yang ada di prompt. |
| "Repay-and-redeem: −$2,65 jt, bukan −$2 jt" | Kaskade dari rate 1,7871 yang salah. Dengan rate benar 2,2594: redeem 422.921 INV × $7,3464 = $3.106.958 − outlay $5.105.771 = **−$1.998.813 ≈ −$2 jt**. Draf benar. |
| "Break-even >60,6% suspect / tidak bisa diverifikasi" | Bisa diverifikasi dan benar: dari rumus TRIAGE, butuh 1,65f − 1 > 0 → f > 1/1,65 = **60,6%**; saya hitung ulang di §3.1. Reviewer tidak diberi rumusnya — kekurangannya di prompt, bukan di draf. |
| Verdict reviewer "Invalid as stated" | **Ditolak.** Verdict ini sepenuhnya bersandar pada kaskade salah baca di atas. Mekanismenya diakui sound oleh reviewer sendiri, analisis duplikatnya setuju dengan draf, dan severity Low dinilai tepat. Tidak ada satu pun kesalahan faktual draf yang terbukti oleh reviewer ini. |

Pelajaran: second opinion dari model lain tetap butuh penyaringan yang sama seperti Groq — reviewer ini membuat kesalahan baca urutan yang elementer, dan 4 dari 5 "kesalahan" yang diklaimnya runtuh bersama satu kesalahan itu.

---

## 6. Temuan review ini — yang harus diperbaiki sebelum submit

### 6.1 [MEDIUM] Celah disclosure: CS Note 8.14 "Vault Can Be Inflated" tidak dikutip di draf

- **Fakta:** CS Oct 2025 §8.14 dan re-audit Mar 2026 §8.14 menyatakan kelas serangan "share price vault bisa digelembungkan lewat transfer langsung; protokol lain yang dibangun di atas vault bisa terdampak dan membuat serangan itu menguntungkan". Draf §Related prior art mengutip CS-008, yAudit #5, Note 8.7, dan NatSpec — tapi **tidak** 8.14.
- **Dampak bila tidak diperbaiki:** triase akan menemukan 8.14 sendiri; prior art yang tidak diungkap melemahkan kredibilitas, dan dikombinasikan dengan kategori invalid #15 (isu audit yang di-acknowledge) ini adalah jalur penolakan paling mudah bagi triase.
- **Perbaikan yang disarankan (tambahkan 1 paragraf ke Related prior art):** kutip 8.14 apa adanya, lalu bedakan: (a) 8.14 membahas Monolith Vault (Coin vault), bukan sINV — vault berbeda yang tidak pernah diperiksa CS untuk jalur ini; (b) 8.14 adalah Note tanpa PoC/jalur/dampak, dan penilaiannya sendiri "likely not profitable" untuk deposan; (c) H1 menunjukkan rantai baru yang tidak ada di 8.14: vault rate → ERC4626Feed tanpa TWAP → Lender solvency bypass → unbacked minting dengan PoC. Mengungkapkannya sendiri justru memperkuat posisi: menunjukkan kita sudah memeriksa prior art terdekat dan membedakannya.
- **Status:** bukan cacat fatal (H1 tetap bukan duplikat), tapi wajib diperbaiki sebelum submit.

### 6.2 [MINOR] Angka likuiditas DEX "~$50k" tidak persis sama dengan pengukuran saya

- Draf: "DEX liquidity for invUSD is only ~$50k in total". Pengukuran saya (DexScreener, 30 Nov 2026): 1 pair, Curve invUSD/sDOLA, likuiditas **$76.865**, volume 24j $359.
- Dampak: nol terhadap kesimpulan (kedua angka 2 orde besaran di bawah pinjaman $2 jt; tidak ada exit besar). Saran: lunakkan menjadi "under ~$100k" atau cek ulang di hari submit dan tulis angka + tanggal pengukuran. Bukan blocker.

### 6.3 [INFO, bukan cacat] `depositLimit` bisa dinaikkan guardian

- `setDepositLimit()` hanya guardian dan hanya boleh naik. Cap 45,6% adalah fakta live-state saat ini, bukan batas immutable. Klaim draf benar sebagai fakta saat ini; tidak perlu diubah, tapi jangan pernah mengklaim cap itu "tidak bisa diubah".

### 6.4 Yang TIDAK perlu diubah

- Semua angka headline (927.724, 2,2594, $16,5984, 1.068.307, ~$567 ribu, ~$5,1 jt, −$4,8 jt, −$2 jt, 60,6%, 45,6%) — terkonfirmasi benar oleh re-run PoC + hitung ulang + live state.
- Severity Low, assetId, batas panjang — semua benar.
- Klaim "PSM asset = USDS, bukan USDC" — benar (terverifikasi di PoC via `symbol()`/`decimals()`; draf sudah menulis USDS di semua tempat kecuali 2 penyebutan koreksi).

---

## 7. Verdict akhir saya

**VALID sebagai Low.** Mekanisme terbukti independen (re-run PoC 3/3 hijau dari clean), bukan duplikat dari audit/kontes/Known Issues mana pun (0 hit `sINV`/`ERC4626Feed` di semua audit; semua varian donasi menarget vault/efek berbeda), semua angka kunci terkonfirmasi dengan data live fresh, dan ketiga aset in-scope dengan assetId platform yang benar.

Risiko residual (sudah dinamai, tidak disembunyikan): (1) CS Note 8.14 + kategori invalid #15 — argumen "kelas sudah dikenal" terkuat triase; mitigasinya adalah mengungkapkan 8.14 di draf (§6.1); (2) peringatan NatSpec sINV — peringatan generik repo pihak ketiga, bukan temuan Monolith; (3) downgrade ke Informational bila juri menilai ekonomi tidak realistis — counter sudah ada di draf (shortfall ~$567 ribu + 1,07 jt invUSD tanpa agunan dengan PoC).

**Syarat sebelum submit:** perbaiki §6.1 (tambah paragraf 8.14 ke Related prior art) dan §6.2 (lunakkan angka DEX). Setelah itu draf siap diajukan untuk persetujuan Ndan. Tidak ada submit yang dilakukan dalam review ini; H4 FiRM tidak disentuh.
