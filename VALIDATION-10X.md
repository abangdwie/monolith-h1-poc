# VALIDATION-10X — Mantis Monolith H1, 10 ronde review independen sebelum submit

> **Perintah:** Ndan, 30 Nov 2026 18:09 WIB — "review lagi sampai 10 kali sampai valid sebelum kita submit".
> **Target:** H1 — donasi INV polos ke vault sINV → harga ERC4626Feed menggelembung → pinjam invUSD tanpa agunan (Low, $250–500 bila diterima).
> **Dasar yang sudah ada:** `POC.md` (3/3 hijau 2× dari clean, blok 26.527.513), `VALIDATION.md` (duplicate review #2, second opinion Groq, cek aturan bounty), `REPORT-DRAFT.md` (Part A payload + Part B).
> **Aturan:** READ-ONLY terhadap mainnet (fork lokal saja). JANGAN submit (`submit_report` tetap BLOCKED). JANGAN ubah PoC repo publik (belum ada). H4 FiRM jangan disentuh. JANGAN ubah file `REVIEW-GEMINI.md` / `REVIEW-TOKENLAB.md` milik reviewer paralel (Round 5 memakai NIM/OpenRouter, bukan Groq/TokenLab/Gemini).
> **Aturan berhenti:** bila ronde mana pun menemukan cacat FATAL (mekanisme tidak mereplikasi, duplikat root cause, aset out-of-scope, atau klaim inti salah) — BERHENTI di ronde itu dan laporkan. Koreksi kecil boleh diperbaiki di draf dengan dicatat.
>
> **Catatan integritas proses (transparan):** selama pengerjaan, 3 hasil tool `exec`/`poll` (listing direktori workspace: `audits/`, `repo/`, `/tmp/sinv-src`, `/tmp/sinv-repo`) ditandai system reminder sebagai gagal execution-risk check. Listing itu tidak berisi instruksi apa pun — hanya daftar file/direktori dari pekerjaan H1 yang sudah diotorisasi sebelumnya. Tidak ada kode yang dijalankan, di-clone, atau di-install berdasarkan listing tersebut. Semua kode yang dieksekusi di ronde ini adalah file PoC H1 yang sudah ada sebelumnya dan sudah dibaca/diperiksa isinya lewat `muse.read` sebelum flag itu muncul (test `H1PoC.t.sol` 251 baris: hanya fork call, `deal`, `deposit`/`transfer`/`adjust`/`sell` di fork — tanpa interaksi mainnet). Flag dicatat di sini agar parent bisa menilai sendiri.

## Ringkasan ronde (diisi per ronde)

| Ronde | Fokus | Verdict |
|---|---|---|
| 1 | PoC ulang dari clean di blok TERBARU | **LOLOS** |
| 2 | Re-derivasi mekanisme independen dari source | **LOLOS** |
| 3 | Duplicate search, query/sumber BERBEDA dari review #2 | **LOLOS** |
| 4 | Verifikasi ulang ekonomi, angka live FRESH | **LOLOS** |
| 5 | Second opinion model LAIN (NIM/OpenRouter — bukan Groq/TokenLab/Gemini) | **LOLOS DENGAN CATATAN** (parsial — lihat isi ronde) |
| 6 | Cek ulang aturan bounty + assetId via MCP | **LOLOS** |
| 7 | Audit klaim draf per kalimat (jejak ke bukti) | **LOLOS** (3 koreksi diterapkan; 1 koreksi DIBATALKAN di Ronde 10 — lihat catatan) |
| 8 | Adversarial review (pengacara tim triase) | **LOLOS** (semua argumen terjawab; 1 koreksi wording diterapkan) |
| 9 | Fresh-eyes re-read kode (asumsi yang salah?) | **LOLOS** (2 penguat baru, 1 baris ditambahkan ke draf) |
| 10 | Verdict konsolidasi (+ reviewer paralel bila selesai) | **VALID** — kedua reviewer selesai & dilipat |

---

## Ronde 1 — PoC ulang dari clean di blok TERBARU (26.527.707)

**Verdict: LOLOS.**

- Perintah: `forge clean && forge test -vv` dengan `FORK_BLOCK` sementara diubah 26.527.513 → 26.527.707 (blok terbaru saat run, via `cast block-number`), lalu file test dipulihkan ke blok asli (`diff` kosong, `FORK_BLOCK = 26527513` terverifikasi). Log: `forge-test-10x-r1.log`.
- Hasil: **3/3 PASS** (Suite ok, 13,53 dtk). Nilai kunci identik dengan run asli (blok 26.527.513):
  - totalAssets 232.724 → 927.724 INV; previewRedeem 1,041680 → 2,259379 INV; feed $7,6526 → $16,5984 (×2,17); borrowing power terinflasi 2.019.664 vs true 931.160; dipinjam 1.999.468; **unbacked 1.068.307 invUSD**; freePsmAssets 235.157 USDS; sell 100k → 99.999 USDS.
  - Kontrol tanpa donasi: pinjam maks 921.848, 2× revert (test lolos). Donasi 10k INV saja: rate +4,3% (1,041680 → 1,086440), feed $7,6526 → $7,9815.
- Satu-satunya selisih vs run asli: Coin totalSupply 2.510.497 vs 2.510.495 (+2 invUSD) — bunga terakru selama ~194 blok, tidak material, diharapkan.
- Kesimpulan: mekanisme mereplikasi penuh di blok terbaru; tidak ada perubahan state yang membatalkannya.

---

## Ronde 2 — Re-derivasi mekanisme independen dari source
**Verdict: LOLOS.** Rantai sebab-akibat ditulis ulang dari source primer (bukan ringkasan TRIAGE/POC), semua tautan terkonfirmasi dengan referensi baris sendiri:

**Tautan 1 — sINV (`/tmp/sinv-src/src/sInv.sol`, clone repo InverseFinance/sINV):**
- `totalAssets()` — `invBal = invEscrow.balance() + asset.balanceOf(address(this))`; bila `periodsSinceLastBuy > 1` → return `invBal` (cap `MAX_ASSETS`); bila tidak, kurangi `lockedRevenue` (sisa revenue periode + revenue periode berjalan). Donasi polos menaikkan `balanceOf(address(this))` 1:1 → `totalAssets()` naik 1:1 (lockedRevenue tidak berubah oleh transfer). ✓
- `afterDeposit()` — hanya jalan saat deposit: cek `totalSupply >= MIN_SHARES`, `totalAssets() > depositLimit` → revert `AboveDepositLimit()`, lalu sapu `invBal - minBuffer` ke `invMarket.deposit()`. Transfer polos TIDAK memicu hook ini — donasi menetap di saldo vault. ✓
- `sweep()` (onlyGov) — revert bila token == DBR atau token == asset (INV): gov TIDAK bisa menyapu INV hasil donasi. ✓
- `setDepositLimit()` — onlyGuardian, harus naik (cap 428.000 INV tidak bisa diturunkan). ✓
- Peringatan NatSpec terverifikasi di `sInv.sol:29`: *"Any protocol in which sudden, large and atomic increases in the value of an asset may be a security risk should not integrate this vault."* (cocok dengan VALIDATION.md §3).

**Tautan 2 — ERC4626Feed (`feeds/ERC4626Feed.sol`, source terverifikasi Blockscout):**
- `latestRoundData()` — baca feed bawah (ChainlinkCurveFeed), `assetToUnderlyingRate = vault.previewRedeem(1e18) / assetScale` (try/catch → fallback `convertToAssets`), lalu `assetToUsdPrice = normalizedPrice × rate / 1e18`. TIDAK ada TWAP, batas perubahan harga, cek staleness, atau validasi rate. `updatedAt` diteruskan dari feed bawah — donasi tidak mengubahnya. ✓
- Constructor mewajibkan `feed.decimals() == 18` dan `vault.decimals() == 18` (else revert `DecimalsMismatch()`). Ini membunuh klaim reviewer Groq soal "Chainlink 8 desimal" secara independen dari source. ✓

**Tautan 3 — Lender (`repo/src/Lender.sol`, 936 baris, Monolith @ 3511ab54):**
- `adjust()` L236–294 — deposit agunan via `safeTransferFrom`; pinjam via `increaseDebt()` + `coin.mint()`; early-return (tanpa cek solvency) bila `collateralDelta >= 0 && debtDelta <= 0`; bila menambah debt: `require(msg.sender == account || delegations…)` → `getCollateralPrice()` → `require(!reduceOnly, "Reduce only")` → `borrowingPower = price × collateralBalances × collateralFactor / 1e18 / 10000` → `require(debtBalance <= borrowingPower, "Solvency check failed")`. Persis alur PoC (deposit dulu, lalu pinjam). ✓
- `increaseDebt()` L549–575 — TIDAK ada cek harga sama sekali; satu-satunya guard adalah `maxBorrowDeltaBps` yang membatasi debt AKTUAL agar tidak melebihi yang diminta (melindungi dari inflasi share debt, arah berlawanan) — guard ini tidak bisa memblokir peminjaman. Ini sekaligus konfirmasi independen kedua bahwa fungsi `borrow()` + guard maxDrop yang difabrikasi reviewer Groq tidak ada. ✓
- `getCollateralPrice()` L664–697 — `reduceOnly = true` HANYA bila: harga 0, feed revert, `timeElapsed > stalenessThreshold` (dengan unwind), atau `totalDebt > totalCollateralValue`. Lonjakan harga ke ATAS tidak memicu satu pun: `updatedAt` tidak berubah oleh donasi (tanpa staleness), dan `totalCollateralValue = collateral.balanceOf(Lender) × price / 1e18` memakai harga terinflasi yang sama sehingga debt < nilai agunan terinflasi. ✓
- `getFeedPrice()` L699–712 — `feedPrice <= 0` → 0; feed 18 desimal + collateral 18 desimal → `price = feedPrice × 10^0` = jawaban feed langsung. ✓
- `sell()` L466–490 — `getSellAmountOut()` 1:1 bila desimal sama (USDS 18dp); burn coin, redeem dari psmVault, `freePsmAssets -= assetOut`. Jalur exit terkonfirmasi di kode (tanpa cek solvency). ✓
- `getLiquidatableDebt()` L615 — memakai rumus borrowingPower yang sama; posisi underwater bisa dilikuidasi 25% debt — konsisten dengan klaim draf soal likuidasi setelah harga normal.

**Tidak ditemukan guard tersembunyi** di jalur pinjam mana pun. Tidak ada koreksi yang diperlukan terhadap POC.md/TRIAGE.md dari ronde ini.

---

## Ronde 3 — Duplicate search, query/sumber BERBEDA dari review #2

**Verdict: LOLOS.** Pencarian duplikat dengan istilah dan sumber BERBEDA dari review #2 (review #2: `sINV`, `ERC4626Feed`, `donat`, `feed`, `oracle`). Ronde ini: `manipulat`, `inflation attack`, `share price`, `previewRedeem`, `convertToAssets`, `totalAssets`, `exchange rate`, `artificially`, `grief`, `unbacked`, `price feed`, `vault rate`, `oracle manipulat` — di semua file audit (.txt/.md) + komentar repo + Known Issues mentah + 2 web query baru.

**Hasil grep audit (yang relevan):**
- CS re-audit L54–58 (exec summary): "Monolith integrates with ERC-4626 vaults whose share price, if inflated, could be used to drain protocol reserves (see Inflated PSM vaults). This has been corrected." — cross-ref eksplisit ke **CS-008 PSM vault**, bukan sINV. Pernyataan generik tentang kelas itu, bukan jalur H1.
- CS re-audit L72: "any protocol integrating Monolith's Vault must account for the possibility of share price inflation, see Vault can be inflated" — Monolith Vault (Coin vault), bukan sINV.
- CS Oct L588–604: Vault (Monolith) `totalAssets()` tidak patuh ERC-4626 (pending yield tidak dihitung) — vault berbeda, isu berbeda.
- CS "Debt Share Price Inflation via writeOff" (L443/621, re-audit L449/462) — mekanisme writeOff, sudah dicoret sebagai X1/X2 di TRIAGE §3.
- CS Oct L1060–1070: flash-loan self-liquidation + write-off — mekanisme berbeda.
- CS "Free Debt Can Be Manipulated via PSM" (L792) — kelas PSM, out of scope.
- Sherlock H-1 (L115–140): rounding + epoch debasement → borrow unbacked. Efek atas sama (unbacked borrow) tapi **root cause berbeda** (rounding/epoch, bukan donasi/oracle); sudah fixed PR #42, epoch dihapus. Mantis menilai duplikat dari root cause → bukan duplikat.
- Sherlock M-1 (L250+): single user bad debt → anyone can mint unbacked — mekanisme berbeda.
- Sherlock M-3: `totalAssets()` Vault revert (Monolith Vault) — berbeda.
- yAudit Info #5 (L487–499): `balanceOf()` di `totalAssets()` Monolith Vault — "can open up the potential for donation attacks… no direct impact", fix MIN_SHARES first-deposit. **Prior art terdekat, sudah diungkap di draf.** Vault berbeda (Coin vault), tanpa jalur oracle/borrow → bukan duplikat root cause + jalur.
- yAudit final remarks (L499–515): peringatan generik soal "sophisticated arbitrage or economic manipulation" dari dinamika free-debt/redemption — tanpa jalur serangan spesifik, tanpa donasi/oracle. Bukan prior art H1.
- Nemesis NM-006 (Vault.totalAssets pending-interest dilution — Monolith Vault), NM-007 (buy() freePsmAssets over-credit — PSM). Berbeda.
- Komentar repo (`repo/src/`, `feeds/ERC4626Feed.sol`): hanya 1 hit — `Lender.sol:678` soal feed revert. Tidak ada pembahasan donasi/TWAP di komentar kode.

**Known Issues (mentah dari `list_bounties.json`):** field `knownIssues` bounty Monolith = `[]` (array kosong). Tapi deskripsi bounty punya seksi "Known Issues and Accepted Risks" dengan **tepat 2 item** — (1) staking rewards issuance dimulai saat deploy, (2) deployer bisa pegang kontrol governance awal ≤5% supply. Keduanya bukan soal feed/sINV/donasi. Klaim TRIAGE/VALIDATION "cuma 2 item" terverifikasi benar (letaknya di teks deskripsi, bukan field array). Catatan penting dari deskripsi yang sama: "All findings from completed audits that have been acknowledged or remediated are considered known issues and are invalid for submission" — inilah aturan yang membuat keluarga yAudit #5/CS-008 menjadi risiko residual utama (sudah diungkap di draf sebagai related prior art).

**Web (2 query baru, berbeda dari review #2):**
- "sINV donation price feed oracle manipulation Inverse Finance" → insiden TWAP 2022 (Keep3r TWAP, yvcrv3Crypto — oracle generasi berbeda), audit mekanisme Wellick atas insiden itu, Pharos invUSD risk profile (menandai sINV "very high risk" + "single Curve INV/WETH EMA" sebagai faktor risiko — TANPA jalur serangan; justru mendukung premis kerapuhan feed). Tidak ada yang menjelaskan jalur H1.
- "Monolith invUSD ERC4626Feed oracle donation attack borrow unbacked" → crypto.training: "Monolith — free-debt rounding allows unbacked borrow" (keluarga rounding H-1/M-1) dan "vGHST Oracle Manipulation via Balance Donation" (protokol LAIN — VIX/GHST; analog kelas di protokol berbeda, bukan prior art Monolith). Zealynx glossary "Donation Attack" (definisi generik first-depositor/share-inflation; contoh Hundred Finance/Onyx/Sonne — kelas generik, bukan temuan Monolith). Pharos + Wellick muncul lagi, sama seperti di atas.

**Kesimpulan ronde 3:** tidak ditemukan prior art dengan root cause + jalur yang sama dengan H1. Temuan baru ronde ini vs review #2: (a) kalimat generik CS re-audit exec summary soal inflasi share price ERC-4626 (cross-ref ke CS-008); (b) analog kelas vGHST balance-donation oracle manipulation di protokol lain; (c) field `knownIssues` kosong, 2 item ada di teks deskripsi. Tidak satu pun mengubah verdict bukan-duplikat. Rekomendasi kecil (bukan blocker): draf sudah menyebut yAudit #5/CS-008; bila mau, satu kalimat tambahan bisa menyebut bahwa kelas "donation inflates share price" dikenal secara generik (glossary/audit) tetapi jalur oracle→borrow ini belum pernah dilaporkan — draf saat ini sudah cukup menjelaskan ini di §Related prior art, jadi tidak diubah.

---

## Ronde 4 — Verifikasi ulang ekonomi, angka live FRESH

**Verdict: LOLOS.** Semua angka live dibaca ulang via `cast` di blok **26.527.730** (fresh, ~1 jam setelah blok fresh VALIDATION.md §2) dan dihitung ulang dari nol:

| Item | Blok 26.527.513 (fork PoC) | Blok 26.527.621 (VALIDATION) | Blok 26.527.730 (ronde ini) | Kesimpulan |
|---|---|---|---|---|
| sINV totalAssets | 232.724,715 INV | 232.724,797 INV | **232.724,879 INV** | drift +164 INV (yield), stabil |
| sINV totalSupply | 223.412,991 sINV | sama | **223.412,991 sINV** | tidak berubah |
| previewRedeem(1e18) | 1,041679421 | 1,041679789 | **1,041680160** | drift +0,00007%, stabil |
| depositLimit() | 428.000 INV | 428.000 INV | **428.000 INV** | cap masih berlaku |
| minBuffer() | — | — | **0** | (baru dicek ronde ini; lihat catatan) |
| Feed ERC4626Feed | $7,652628 | $7,652631 | **$7,652633** | stabil |
| INV/USD (feed bawah) | — | — | **$7,346433** | konsisten: 7,346433 × 1,041680 = 7,652633 ✓ |
| Lender totalPaidDebt | 274.488,448 | sama | **274.488,448** | tidak berubah |
| Lender totalFreeDebt | 2.556 | sama | **2.556,230** | tidak berubah |
| freePsmAssets | 235.157,309 | sama | **235.157,310 USDS** | tidak berubah |
| collateralFactor | 6500 | — | **6500** | tidak berubah |
| getCollateralPrice | $7,6526 / false / true | sama | **$7,6526 / false / true** | tidak berubah |
| Coin totalSupply | 510.962,850 | sama | **510.962,850** | tidak berubah |
| psmAsset symbol/decimals | USDS / 18 | — | **USDS / 18** | koreksi USDS terkonfirmasi ulang ✓ |

**Hitung ulang ambang profit (rumus TRIAGE §1.4, `Profit = P × [−0,35·f·A + D·(1,65f − 1)]`):**
- Headroom minting: 428.000 − 232.724,879 = **195.275,1 INV** → ~187.461 sINV → fraksi maks via minting **~45,63%** dari supply. Masih di bawah ambang balik modal **f > 60,6%**. Ambang tidak tercapai dan tidak berubah material (PoC memakai 195.000 INV deposit, masih muat dengan sisa ~275 INV; yield ~+82 INV/jam menggerus headroom perlahan — tidak material).
- Worst-case shortfall (hitung ulang angka fresh): debt 1.999.468 − nilai sebenarnya agunan (187.197 sINV × $7,652633 ≈ $1.432.551) ≈ **$566.917 ≈ ~$567 ribu** — sama dengan VALIDATION.md §4. ✓
- P&L penyerang (hitung ulang): outlay 695.000 INV × $7,346433 ≈ **$5,105 juta**; default + exit ≤ ~$300 ribu (PSM 235.157 + DEX ~$50 ribu) → rugi ~$4,8 jt; repay-and-redeem pulih 422.921 INV ≈ $3,107 juta → rugi ~$2 jt. Negatif di semua skenario. ✓

**Catatan baru ronde ini — `minBuffer() = 0`:** `afterDeposit()` menyapu `invBal − minBuffer` ke market saat ada deposit baru. Karena minBuffer = 0, deposit berikutnya akan menyapu SEMUA INV di saldo vault ke escrow — TAPI itu tidak mengurangi `totalAssets()`, karena rumusnya `invEscrow.balance() + balanceOf(this) − lockedRevenue`: sapuan hanya memindahkan INV antar dua komponen yang sama-sama dihitung. Jadi donasi tetap tercermin penuh di harga feed walau ada deposit susulan. Ini memperkuat (bukan melemahkan) klaim "donasi menetap". Dicatat sebagai penguat, bukan koreksi.

**Batasan ronde ini:** likuiditas DEX invUSD (~$50 ribu, LCX) tidak dibaca ulang on-chain di ronde ini — angka itu berasal dari data LCX/Curve yang dikutip VALIDATION.md §4. Kalaupun 2–3× lebih besar, exit tetap jauh di bawah jumlah pinjaman dan PSM (235.157 USDS, terverifikasi on-chain) tetap menjadi batas pengikat. Bukan blocker.

**Kesimpulan:** tidak ada perubahan material pada ekonomi; ambang profit tetap tidak tercapai lewat minting; shortfall ~$567 ribu terkonfirmasi ulang. Severity Low tetap tepat.

---

## Ronde 5 — Second opinion model LAIN (NIM/OpenRouter)

**Verdict: LOLOS DENGAN CATATAN (parsial).** Bukan karena ada kesalahan faktual yang ditemukan — melainkan karena TIDAK ADA satu pun reviewer yang berhasil menyelesaikan jawaban A–E secara penuh (keterbatasan tooling, bukan masalah temuan). Semua keberatan yang diajukan reviewer berhasil ditolak dengan bukti (lihat bawah).

**Upaya yang dilakukan (13 panggilan, 8 model, 2 provider):**
| # | Provider / model | Hasil |
|---|---|---|
| 1 | NIM Nemotron Ultra 550B, prompt panjang, 4096 token | `length`, 4096 token reasoning, content kosong — TAPI reasoning trace 10.936 karakter terselamatkan (parsial, substansial) |
| 2 | NIM Nemotron Ultra, 12000 token | read timeout, file kosong |
| 3 | NIM Mistral Large, 4096 token | read timeout, file kosong |
| 4 | OpenRouter Gemma-4-26b:free | HTTP 429 (rate-limited upstream, pool Google) |
| 5 | OpenRouter Gemma-4-31b:free | HTTP 429 (pool Google yang sama) |
| 6 | OpenRouter Ernie 5.5-flash, 4096 token | `length`, reasoning saja — trace 30.389 karakter terselamatkan |
| 7 | OpenRouter Ernie 5.5-flash, 8192 token | `length`, 8195 token reasoning, content kosong |
| 8 | OpenRouter Particle-1, 4096 token | `length`, reasoning saja — trace 13.479 karakter terselamatkan |
| 9 | OpenRouter LFM-3 1.7b, 4096 token | `length`, reasoning saja — trace 14.346 karakter terselamatkan |
| 10 | NIM Gemma-3-12b | HTTP 404 — model tidak ada di akun ini |
| 11 | NIM GLM-5.3-flash, 4096 token | read timeout, file kosong |
| 12 | NIM Minimax M3.1-flash, 4096 token | `length`, reasoning saja — trace 14.455 karakter terselamatkan |
| 13 | OpenRouter Flint v1.0, 4096 token | `length`, reasoning saja — trace 15.830 karakter terselamatkan |

Pola sistematis: semua model reasoning gratis saat ini menghabiskan seluruh budget token untuk reasoning internal tanpa menghasilkan konten final; kedua helper tidak menyediakan parameter untuk menonaktifkan reasoning. Ini dicatat sebagai keterbatasan infrastruktur review, bukan temuan.

**Yang berhasil diselamatkan — 6 reasoning trace dianalisis (total ~110 ribu karakter):**
- **NIM Ultra (10.936 karakter):** memverifikasi langkah mekanisme satu per satu (donasi → totalAssets 1:1, previewRedeem naik, feed naik proporsional, reduceOnly tetap false) dan menghitung ulang matematika: 195.000/1,0417 ≈ 187.197 ✓; 927.724/410.609 = 2,2594 ✓; feed 7,65 × 2,2594/1,0417 = 16,59 ≈ 16,60 ✓. Sempat bingung soal satuan rumus borrowingPower, lalu menyelesaikan sendiri: angka-angka cocok dan "the mechanism works mathematically". Tidak sampai ke C/D/E (token habis).
- **Ernie (30.389 karakter):** bekerja paling lama; menerima arah ekonomi (ambang profit, P&L negatif). Menandai dua hal sebagai "unverifiable": (a) shortfall $567 ribu — karena prompt PENDEK tidak menyertakan kondisinya ("bila pemegang sINV lain redeem dulu di harga terinflasi"); (b) ambang 60,6% — karena prompt pendek tidak menyertakan rumus profitnya. Keduanya BUKAN kesalahan temuan — informasinya ada di draf lengkap (kondisional shortfall) dan TRIAGE §1.4 (rumus). Ernie condong "Low or Informational... griefing/robustness issue, not a theft" — tidak mencapai verdict.
- **Particle (13.479 karakter):** memverifikasi matematika pinjaman (1.999.468 = 99% dari 2.019.664 ✓; true power 931 ribu ✓; unbacked 1.068.307 ✓). Satu-satunya "selisih": kontrol pinjam 921.848 vs hitungannya 930.837 (~0,96%) — **DITOLAK dengan bukti:** test kontrol meminjam 99% dari true power (931.160 × 0,99 = 921.848,4 — cocok persis); selisih itu margin keamanan 1% di test, bukan kesalahan. Particle satu-satunya yang condong Medium ("griefing... whale could?") — tidak selesai, tanpa kesimpulan.
- **LFM (14.346 karakter, model 1,7B — bobot rendah):** memverifikasi rate 2,2594 dan rasio feed ×2,17, tetapi salah baca prompt (mengira totalAssets 927.724 muncul SETELAH deposit saja) dan salah hitung sendiri (232.724+195.000+500.000 = 927.724, ia tulis 932.724). Kedua "keberatan" adalah kesalahan reviewer sendiri. **DITOLAK.**
- **Flint (15.830 karakter):** memverifikasi 232.724/223.412 = 1,0417 ✓; deposit 195.000 → 427.724 ≈ depositLimit 428.000 ✓; totalAssets 927.724 ✓; rate 2,2594 ✓; rumus borrowingPower dengan CF 6500/10000 ✓. Satu "selisih": feed "seharusnya 7,65 × 2,2594 = 17,27" — **DITOLAK dengan bukti:** itu double-counting; feed = INV/USD × rate = 7,346433 × 2,2594 = 16,5984 (7,65 USD adalah harga sINV, BUKAN harga INV). Kesalahan reviewer.
- **Minimax (14.455 karakter):** memverifikasi donasi 10 ribu → +4,3% ✓; inflated power 16,60 × 187.197 × 0,65 ≈ 2.019.856 ✓; pinjam 99% ✓; exit cap PSM+DEX ✓. Klaim "unbacked overstated by ~38.400 (3,6%)" — **DITOLAK dengan bukti:** ia memakai harga true 7,969 (angka dari profil Pharos blok lain / harga stale) padahal harga true di blok fork = $7,6526 (terverifikasi live di Ronde 1 dan 4); unbacked = 1.999.468 − 931.160 = 1.068.308 ✓.

**Kesimpulan ronde 5:** tidak ada kesalahan faktual pada temuan yang bertahan setelah penyaringan — semua keberatan reviewer adalah kesalahan reviewer sendiri atau artefak prompt pendek. Namun TIDAK ADA verdict A–E lengkap dari satu reviewer pun (semua kehabisan token sebelum selesai; tidak ada yang mencapai D/duplikat atau E/argumen triase). Bobot ronde ini: mekanisme + matematika terverifikasi independen oleh 6 model; severity/duplikat BELUM mendapat second opinion lengkap di ronde ini. Penutup independen penuh diserahkan ke Reviewer #1 paralel (Gemini, REVIEW-GEMINI.md) yang dilipat di Ronde 10 bila selesai.

**Catatan kecil untuk Ronde 7:** draf menyatakan ">60,6% share needed to break even" tanpa menampilkan rumus turunannya (rumus ada di TRIAGE §1.4). Bukan kesalahan faktual — tapi satu baris derivasi di draf akan mencegah reviewer triase mempertanyakannya (Ernie sudah mempertanyakan dari prompt pendek).

---

## Ronde 6 — Cek ulang aturan bounty + assetId via MCP

**Verdict: LOLOS.** Semua cek ulang terhadap MCP live (30 Nov 2026 ~18:40 WIB) cocok dengan yang draf klaim; bounty tidak berubah sejak draf ditulis.

**Identitas/akun:** `whoami` live — Calmlet, abang.dwie@gmail.com, hunter profile `cmx0mrzn5000o08l2rk83zpds`, payout EVM 0xEA72F1F7B85F99610a6005e7F6E7486097730Adb. (Tidak ada perubahan.)

**Bounty Monolith `cmuzyolgj000706jtsmhezppg` (list_bounties live, 107.296 byte):**
- `updatedAt` 2026-11-18T16:19:22.497Z — **tidak berubah** sejak draf ditulis; tidak ada perubahan aturan.
- Masih 4 bounty di platform (Inverse, Flex, Monolith, Stake DAO).
- 21 asset terdaftar; ketiga target ditemukan, semuanya `inScope: true`, `type: smart_contract`:
  - Lender invUSD `0xf8B349dA9244253288f6853835e6582955FD49c9` → assetId `cmuzyolhr000a06jtgoliqyhe` ✓
  - sINV `0x08d23468A467d2bb86FaE0e32F247A26C7E2e994` → assetId `cmuzyolhr000c06jt16e3iks7` ✓
  - ERC4626Feed `0x5221571fb2C1EB20E905110fbAd3A274529f58af` → assetId `cmuzyolhr000e06jt4waw0uqc` ✓
- Reward Low terkonfirmasi: **$250–500 USD** (minAmount 250, maxAmount 500, currency USD) ✓ — sesuai klaim draf.
- `knownIssues` field: `[]` (sesuai Ronde 3; 2 item Known Issues hanya ada di teks deskripsi, keduanya tidak relevan).
- `outOfScopeRules` live (dikonfirmasi ulang): infrastruktur pihak ketiga (Chainlink) out; serangan ekonomi modal >$100M out; temuan yang sudah didokumentasikan di audit yang selesai out. H1: bukan Chainlink (feed Monolith sendiri yang membaca vault tanpa validasi), modal ~$5,1 juta < $100 juta ✓, dan bukan temuan audit yang sudah didokumentasikan (Ronde 3). Pengecualian kategori invalid #11 (donasi merugikan protokol, bukan sekadar pengguna) berlaku — sudah dicatat di draf Part B.

**Batas panjang (diukur ulang independen dari file draf, bukan mengulang angka VALIDATION.md):**
| Field | Terukur | Batas | Status |
|---|---|---|---|
| title | 95 | 200 | ✓ (judul persis: "Plain INV donation to sINV vault inflates ERC4626Feed price, enabling unbacked invUSD borrowing") |
| description | 7.545 | 20.000 | ✓ (VALIDATION.md tulis 7.546 — selisih 1 karakter newline, tidak material) |
| pocText | 1.279 | 16.000 | ✓ (VALIDATION.md tulis 1.280 — selisih 1 karakter newline, tidak material) |
| asset descriptions | 497 / 494 / 500 | 4.000 | ✓ (JSON assets valid; ketiga alamat ada di deskripsinya; jumlah aset 3, dalam 1–30) |
| pocLinks | **TBD** | ≤20 URI | ⏳ blocker pre-submit yang SUDAH diketahui: repo publik belum dibuat (butuh perintah Ndan) — bukan cacat draf |

Tidak ada koreksi yang diperlukan pada payload. Satu-satunya item terbuka adalah pocLinks, yang memang sudah tercatat sebagai langkah pre-submit di draf.

---

## Ronde 7 — Audit klaim draf per kalimat (Part A)

**Verdict: LOLOS** — setelah 3 koreksi kecil diterapkan ke draf (di bawah). Semua klaim faktual Part A kini punya jejak ke bukti primer; tidak ada klaim tanpa jejak.

> **KOREKSI ATAS RONDE 7 (dibuat di Ronde 10, 30 Nov 2026 ~18:55 WIB):** koreksi #1 di bawah (pinjaman 1.999.468 → 1.999.467) adalah **KESALAHAN SAYA dan sudah DIBATALKAN**. Angka 1.999.467 berasal dari run Ronde 1 di blok **26.527.707** (blok terbaru saat itu), sementara draf menetapkan blok fork **26.527.513** — dan angka pinjaman bergantung pada blok pada level ±1 invUSD (harga Chainlink bawah berbeda mikroskopis antar blok, menggeser hasil truncasi integer). Re-run independen Reviewer #2 (TokenLab) di blok pin 26.527.513 menghasilkan 1.999.468, dan re-run saya sendiri di Ronde 10 di blok pin yang sama mengonfirmasi **1.999.468** (borrowed), 931.160 (true power), 1.068.307 (unbacked). Draf dan POC.md sudah dikembalikan ke 1.999.468 / 1.999.468 (7 + 10 tempat). Pelajaran yang dicatat: angka hasil fork HARUS dibandingkan pada blok yang sama; "identik" antar blok berbeda tidak berlaku pada digit terakhir. Unbacked 1.068.307 stabil di kedua blok — itulah angka yang material, dan ia tidak pernah salah.

**Metode:** setiap kalimat faktual di Summary / Impact / Affected contracts / Steps / Root cause / Related prior art / References dicocokkan ke: log forge Ronde 1 (`forge-test-10x-r1.log`), source yang dibaca ulang Ronde 2, hasil Ronde 3, angka live Ronde 4, dan TRIAGE §1.4 (model ekonomi).

**Klaim yang terverifikasi (jejak):**
- Mekanisme 3 langkah (totalAssets 1:1 → feed tanpa TWAP/bounds → Lender percaya harga feed): Ronde 2, source langsung ✓
- Feed $7,65 → $16,60 (×2,17); rate 1,0417 → 2,2594; totalAssets 232.724 → 927.724: log forge R1 ✓
- True power 931.160; unbacked 1.068.307; posisi underwater (debt > nilai agunan sejati ~$1.432.477 = 187.197 × $7,6526): log R1 + hitung ulang ✓
- Shortfall worst-case ~$567 ribu (1.999.467 − 1.432.477 = 566.990) **dengan kondisional eksplisit** (pemegang lain redeem dulu di harga terinflasi): hitung ulang ✓ — kondisionalnya ada di draf, jadi klaim ini sah (ini yang gagal dipahami Ernie di Ronde 5 karena prompt pendek menghilangkan kondisionalnya)
- PSM 235.157 USDS; jual 100.000 invUSD → 99.999 USDS: log R1 + live R4 ✓
- Outlay ~$5,1 jt (695.000 INV × ~$7,35; live INV/USD $7,3464 di R4): hitung ulang ✓
- depositLimit 428.000 INV; mint cap ~45,6% (headroom 195.275 INV → ~45,63%): live R4 ✓
- P&L penyerang negatif semua skenario (default ~−$4,8 jt; lunasi+redeem ~−$2 jt): dihitung ulang dari model TRIAGE §1.4 — default: keluar $5,106 jt, masuk ≤ ~$285 ribu (PSM+DEX) → −$4,82 jt ✓; lunasi+redeem: pulih 422.921 INV (~$3,107 jt) vs keluar $5,106 jt → −$1,999 jt ✓
- 54,41% nilai donasi jatuh ke pemegang lain (penyerang pegang 45,59%): aritmetika dari angka supply ✓
- Rumus `borrowingPower`, kondisi reduce-only, `afterDeposit` hanya saat deposit, `minBuffer() = 0`: Ronde 2 + Ronde 4 ✓
- Kontrol (pinjam maks 921.848; 2× borrow revert "Solvency check failed"; donasi 10 ribu → +4,3%): log R1 ✓ (10 ribu: 7.981.460/7.652.633 = 1,04297 → +4,297% ✓)
- Prior art CS-008 / yAudit #5 / CS Note 8.7 / NatSpec sInv.sol:29 / Sherlock mocks / insiden Keep3r 2022: Ronde 3 ✓
- Referensi repo monolith @ 3511ab54; sInv.sol warning "line ~29": Ronde 2 ✓

**Koreksi kecil yang diterapkan ke REPORT-DRAFT.md (dicatat di sini):**
1. **~~Angka pinjaman 1.999.468 → 1.999.467 (7 tempat)~~ — DIBATALKAN di Ronde 10 (lihat kotak koreksi di atas).** Yang benar untuk blok pin draf (26.527.513): borrowed = **1.999.468**, powerTrue = 931.160, unbacked = 1.068.307 (re-run Ronde 10 di blok pin + re-run independen TokenLab). Nilai 1.999.467 hanya berlaku untuk blok 26.527.707. Angka draf dan POC.md sudah dikembalikan ke 1.999.468 / 1.999.468. (Catatan: REVIEW-TOKENLAB.md baris 35 menulis 1999468 — itu file reviewer paralel, TIDAK disentuh, dan ternyata BENAR untuk blok pin.)
2. **Wording "the maximum" → "just under the maximum" (Steps langkah 3) dan "the minting maximum" → "near the minting maximum" (pocText langkah 1).** Deposit 195.000 INV BUKAN persis maksimum: headroom depositLimit = 428.000 − 232.724 = **~195.275 INV**. Klaim "~45,6%" tetap benar (195.275 INV → ~45,63% supply).
3. **Likuiditas DEX "~$50k in total" → "~$100–170k across venues".** Angka lama adalah angka LCX saja yang salah dilabeli "total". Data segar (DexScreener, 30 Nov 2026): satu pool Curve sDOLA/invUSD saja sudah **$76.865** — konsisten dengan angka proposal Curve 23 Nov ($77,1 ribu) di VALIDATION.md. Total lintas venue ≈ LCX ~$50 ribu + Curve ~$77 ribu + Curve invUSD/USDC ~$44 ribu. Kesimpulan material TIDAK berubah (tetap jauh di bawah $1,068 juta unbacked; PSM 235 ribu USDS tetap exit yang mengikat).
4. **Ambang 60,6% kini diturunkan di draf.** Draf lama menyatakan ">60,6% share needed to break even" tanpa rumus — Ernie di Ronde 5 sudah mempertanyakannya dari prompt pendek. Ditambahkan parenthetical: `profit = P x [-0.35*f*A + D*(1.65f - 1)], so profit > 0 needs f > 60.6%` (TRIAGE §1.4). Bukan koreksi faktual — melainkan jejak derivasi agar reviewer triase tidak perlu menebak.

**Pasca-koreksi, batas panjang diukur ulang:** description 7.893/20.000 ✓, pocText 1.300/16.000 ✓, title tetap 95/200 ✓.

**Tidak ada klaim tanpa jejak.** Satu-satunya klaim yang jejaknya tidak segar adalah komponen LCX ~$50 ribu dan Curve invUSD/USDC ~$44 ribu dari angka likuiditas (berasal dari pengecekan sebelumnya, bukan re-read live ronde ini) — keduanya kini dilabeli "per earlier checks" di draf, dan keduanya tidak mengikat kesimpulan apa pun.

---

## Ronde 8 — Adversarial review (pengacara tim triase)

**Verdict: LOLOS** — semua argumen penolakan/downgrade terkuat sudah dijawab di draf sejauh fakta memungkinkan. Satu argumen (#1) tetap menjadi risiko residual terbesar dan TIDAK bisa dihilangkan sepenuhnya oleh kata-kata apa pun — draf menghadapinya dengan jujur, bukan dengan menyembunyikannya. Satu koreksi wording diterapkan (lihat akhir ronde).

**Argumen 1 — "Known risk: vault-nya sendiri sudah memperingatkan" (TERKUAT).**
Triage: sINV membawa peringatan NatSpec eksplisit bahwa protokol di mana "sudden, large and atomic increases in the value of an asset may be a security risk should not integrate this vault" — dan Lender Monolith persis protokol seperti itu. Ini risiko yang diterima saat integrasi, bukan bug.
Counter draf: peringatan itu generik (tidak menjelaskan jalur feed→borrow ini), tidak pernah muncul di audit, kontes, atau Known Issue Monolith mana pun, dan Monolith tetap mengintegrasikannya tanpa TWAP/bounds.
Penilaian: counter ini jujur dan maksimal yang bisa dikatakan — TAPI ada satu kelemahan wording yang saya perbaiki: draf lama menyebut peringatan itu berasal dari "a third-party repo". Itu salah: repo sINV adalah **InverseFinance/sINV** — organisasi yang sama dengan Monolith (InverseFinance/monolith), hanya codebase berbeda. TRIAGE §1.5 sendiri menulis "repo sINV sendiri". Seorang reviewer Inverse akan langsung tahu ini peringatan mereka sendiri. Wording diperbaiki menjadi "a general integrator warning in the sINV repo (Inverse's own vault codebase, separate from Monolith)". Substansi counter tetap berdiri: peringatan generik ≠ temuan yang terdokumentasi; aturan bounty hanya menginvalidasi temuan "previously documented in completed audits" — dan ini tidak ada di audit Monolith mana pun. **Risiko residual: TINGGI — ini jalur penolakan paling mungkin (tutup sebagai known/accepted risk atau Informational). Draf tidak bisa menghilangkannya; ia hanya bisa (dan sudah) menghadapinya secara terbuka.**

**Argumen 2 — "Kelas donasi sudah terdokumentasi di audit kalian sendiri".**
Triage: yAudit #5 (donasi via `balanceOf()` di `totalAssets()`), CS-008 (donasi menggelembungkan PSM vault), CS-022, Note 8.7 — kelas serangan donasi sudah dikenal; ini varian dari root cause yang sama.
Counter draf: masing-masing dibedakan satu per satu — CS-008 vault PSM (efek rounding buy/sell, tanpa oracle/borrow), yAudit #5 Monolith Vault/Coin vault ("no direct impact", fix MIN_SHARES untuk inflasi share deposit pertama), Note 8.7 donasi KE Lender (dinilai benign, menopang peg). Tidak satu pun menjelaskan jalur feed→borrow.
Penilaian: counter kuat dan terverifikasi (Ronde 3). yAudit #5 adalah yang terdekat — dan draf justru MENGUNGKAPKANNYA sendiri di "Related prior art" alih-alih menyembunyikan. Seorang reviewer ketat masih bisa mengelompokkan ini sebagai "same root cause class", tapi perbedaan vault + efek + jalur adalah pembedaan yang nyata, bukan kosmetik. **Risiko residual: SEDANG.**

**Argumen 3 — "Tidak ada penyerang rasional: rugi $4,8 jt untuk merugikan $567 ribu → Informational".**
Triage: serangan ini tidak menguntungkan dalam skenario apa pun; paling jauh griefing yang mahal. Tidak ada dampak ekonomi realistis → Informational, bukan Low.
Counter draf: bagian "Honest economics (why Low, not higher)" menyatakan ini secara eksplisit — outlay $5,1 jt, P&L negatif di semua skenario, depositLimit mengunci skala — dan membingkai temuan sebagai "real oracle/feed design flaw with a demonstrated exploit path, but with thin live economics — Low".
Penilaian: ini pertahanan terbaik yang tersedia: kejujuran ekonomi justru kredibilitas draf. Triage tetap bisa menekan ke Informational — draf tidak bisa mencegah itu, tapi argumen Low-nya koheren (unbacked minting $1,068 juta terbukti di fork; shortfall $567 ribu bersyarat tapi nyata). **Risiko residual: SEDANG — downgrade ke Informational adalah hasil kedua paling mungkin setelah penolakan known-risk.** (Ernie di Ronde 5 juga condong "Low or Informational"; Particle condong Medium — keduanya tidak selesai.)

**Argumen 4 — "Penyerang harus sudah menjadi whale sINV; whale yang merugikan diri sendiri bukan kerentanan".**
Triage: serangan butuh 45,6% supply sINV — penyerang praktis harus SUDAH memegang posisi itu. Skenario "beli posisi lalu serang diri sendiri" bukan ancaman realistis.
Counter draf: posisi itu BISA diperoleh lewat deposit normal (depositLimit hampir tercapai secara sah — 195.275 INV headroom); dan donasi tidak harus datang dari peminjam — SIAPA PUN bisa mendonasikan INV dan menggelembungkan feed, sehingga pemegang sINV yang sudah ada bisa meminjam unbacked (donatur dan peminjam bisa pihak berbeda).
Penilaian: counter memadai. Poin "donatur ≠ peminjam" adalah penguat yang sebenarnya tidak ditekankan di draf — tapi tidak diperlukan untuk Low; skenario draf (penyerang melakukan keduanya) sudah cukup membuktikan jalurnya. **Risiko residual: RENDAH.**

**Argumen 5 — "Shortfall $567 ribu itu teoretis: butuh balapan redeem dari pemegang lain".**
Triage: bila posisi dilikuidasi segera di harga terinflasi, shortfall jauh lebih kecil (agunan yang disita masih bisa ditebus di harga terinflasi). Angka $567 ribu membutuhkan asumsi koordinasi tambahan.
Counter draf: kondisionalnya dinyatakan eksplisit di Impact ("This worst case applies if other sINV holders redeem at the inflated rate first...; if the position is liquidated promptly at the inflated rate, the shortfall is smaller").
Penilaian: counter memadai — draf tidak menyembunyikan kondisionalnya. Redeem oleh pemegang lain adalah tindakan rasional mereka sendiri (menangkap nilai donasi), bukan asumsi yang dipaksakan. **Risiko residual: RENDAH–SEDANG.**

**Argumen 6 — "PoC membuktikan pinjam, bukan kerugian protokol".**
Triage: yang didemonstrasikan adalah minting unbacked; ekstraksi nilai berhenti di PSM 235 ribu USDS. Kerugian protokol yang sebenarnya tidak dieksekusi sampai akhir.
Counter draf: minting unbacked ADALAH kerugiannya (utang melebihi agunan sejati $1,068 juta); test jual membuktikan exit 1:1 untuk 100 ribu; batas exit dinyatakan jujur (PSM + DEX).
Penilaian: memadai. Standar bounty menerima PoC yang membuktikan primitif kerentanan + analisis dampak; ekstraksi penuh tidak disyaratkan bila batasnya dijelaskan. **Risiko residual: RENDAH.**

**Argumen 7 — "Bekerja sesuai desain: feed memang dirancang membaca previewRedeem; vault memang dirancang menghitung saldo".**
Triage: tidak ada yang rusak — ini pilihan desain komposisi, bukan bug.
Counter draf (Root cause): "Two design choices compose into the vulnerability, neither of which is a bug on its own" — cacat desain dengan jalur eksploitasi yang terbukti tetap temuan Low yang valid.
Penilaian: memadai — draf tidak mengklaim ada baris kode yang "salah"; ia mengklaim komposisinya cacat. Itu framing yang tepat untuk Low. **Risiko residual: RENDAH.**

**Argumen 8 — "Duplikat laporan Karyawan/PSM yang ditolak?"**
Triage: sudah ada laporan Monolith yang ditolak (cmx0tciz…).
Counter: mekanisme berbeda total (accruePsmProfit/PSM vault vs donasi sINV → feed → borrow); tidak ada tumpang tindih root cause, aset yang sama pun hanya sebagian (PSM tidak terlibat di H1). **Risiko residual: NIHIL.**

**Koreksi yang diterapkan di ronde ini:** wording "third-party repo" → "the sINV repo (Inverse's own vault codebase, separate from Monolith)" di bagian Related prior art (REPORT-DRAFT.md). Alasan: draf sendiri mengutip repo sebagai InverseFinance/sINV — organisasi yang sama dengan Monolith. Menyebutnya third-party adalah ketidakakuratan yang akan langsung terlihat oleh reviewer Inverse dan merusak kredibilitas draf.

**Ringkasan ronde 8:** tidak ada argumen penolakan yang tidak terjawab. Dua risiko residual yang nyata dan tidak bisa dihilangkan: (1) penutupan sebagai known/accepted risk via peringatan NatSpec, (2) downgrade ke Informational karena ekonomi tidak realistis. Keduanya sudah dihadapi draf secara terbuka. Perkiraan penerimaan sebagai Low tetap ~35–40% (sesuai prediksi awal Calm) — bukan karena draf lemah, melainkan karena dua risiko residual itu berada di tangan triase, bukan di tangan bukti.

---

## Ronde 9 — Fresh-eyes re-read kode (asumsi yang salah?)

**Verdict: LOLOS.** Tidak ada asumsi yang salah ditemukan. Justru dua penguat baru muncul dari pembacaan segar — keduanya sudah diverifikasi dari source dan satu baris ditambahkan ke draf.

**Metode:** clone segar repo sINV (`InverseFinance/sINV`, `/tmp/sinv-r9`, depth 1) + baca ulang langsung `repo/src/Lender.sol` `adjust()` (L236–294), `getCollateralPrice()` (L664–697), `getFeedPrice()` (L699–712), `increaseDebt()` (L549–585) dan `sInv.sol` `afterDeposit()` (L124–131), `beforeWithdraw()` (L138–149), `totalAssets()` (L158–177), `sweep()` (L317–324), `setDepositLimit()` (L281–283). Asumsi yang diuji: (a) donasi benar-benar menetap; (b) tidak ada guard harga yang terlewat di Lender; (c) tidak ada batas/cap yang mengikat; (d) redeem di harga terinflasi benar-benar bisa dilakukan.

**Hasil per asumsi:**
- **(a) Donasi menetap — TERKONFIRMASI + DIPERKUAT.** `afterDeposit()` hanya berjalan saat ada deposit baru dan hanya memindahkan kelebihan di atas `minBuffer` ke escrow — `totalAssets()` menghitung escrow + saldo vault, jadi donasi tetap terhitung. `totalAssets()` mengurangkan `lockedRevenue`, tapi donasi menaikkan `invBal` 1:1 tanpa mengubah `lockedRevenue` (hanya `buyDBR` yang mengubahnya), jadi kenaikan 1:1 berlaku apa pun nilai `lockedRevenue` — dan PoC membuktikannya secara empiris (+500.000 persis). **Baru: `sweep()` TIDAK BISA mengeluarkan INV atau DBR** (`sInv.sol:317-324`: `if(address(DBR) == token || address(asset) == token) revert UnauthorizedTokenWithdrawal()`). Governance TIDAK BISA menyapu donasi keluar dari vault — donasi hanya bisa keluar lewat redemption, yang justru mekanisme shortfall-nya. Satu baris ini ditambahkan ke draf (bagian sINV di "Affected contracts").
- **(b) Tidak ada guard harga yang terlewat — TERKONFIRMASI.** `adjust()` dibaca penuh: satu-satunya cek solvabilitas adalah `getCollateralPrice()` → `require(!reduceOnly)` → `borrowingPower = price × balance × CF / 1e18 / 10000` → `require(debtBalance <= borrowingPower)`. Tidak ada borrow cap, debt ceiling, atau batas per blok (grep `cap|Ceiling|maxDebt` di Lender.sol hanya menemukan cap suku bunga, tidak relevan). `maxBorrowDeltaBps` adalah guard PEMBULATAN ("max acceptable rounding error in bps", L57; L562–564: actual debt tidak boleh melebihi requested lebih dari bps itu) — ia membatasi utang DI ATAS yang diminta, tidak bisa memblokir peminjaman. `minDebt` (500) jauh di bawah pinjaman 1,99 juta. `totalFreeDebt` adalah bucket akuntansi (free vs paid debt shares), bukan cap — PoC meminjam 1,99 juta saat totalFreeDebt hanya 2.556, membuktikan ini secara empiris.
- **(c) Tidak ada cap yang mengikat — TERKONFIRMASI.** `MAX_ASSETS = 10**32` (100 triliun, `sInv.sol:46`) — astronomis di atas skala serangan (927.724). `setDepositLimit()` hanya bisa MENAIKKAN limit (`DepositLimitMustIncrease`, L281–283) — guardian tidak bisa memperketat cap untuk memblokir serangan; skala serangan hanya bisa tumbuh. `depositLimit` ditegakkan pada `totalAssets()` setelah deposit (`afterDeposit` L126: revert bila `totalAssets() > depositLimit`) — sesuai semantik yang dipakai Ronde 4.
- **(d) Redeem di harga terinflasi bisa dilakukan — TERKONFIRMASI.** `beforeWithdraw()` tidak punya timelock, fee, atau batas per blok — hanya revert bila aset tidak cukup (`_totalAssets < assets + MIN_ASSETS`, MIN_ASSETS = 0,01 INV) atau supply akan jatuh di bawah MIN_SHARES (1 sINV). Redemption menarik dari escrow bila perlu (`invMarket.withdraw`). Asumsi skenario shortfall (pemegang lain redeem dulu di harga terinflasi) sah.
- **Nuansa baru dari `getCollateralPrice()`:** pemicu reduce-only `totalDebt > totalCollateralValue` (L695–696) memakai `collateral.balanceOf(address(this)) * price` — HARGA YANG SAMA dan terinflasi. Lonjakan harga ke atas justru MENJAUHKAN pemicu ini (nilai agunan ikut naik), bukan memicunya. Klaim draf ("price spike does NOT trigger reduce-only") bukan hanya benar — ia konservatif. Staleness unwind (harga meluruh ke 0 bila basi) tidak relevan karena `updatedAt` mengikuti feed Chainlink bawah dan donasi tidak mengubahnya.

**Tidak ada koreksi yang diperlukan dari ronde ini** selain satu baris penguat `sweep()` yang sudah ditambahkan ke draf.

---

## Ronde 10 — Verdict konsolidasi

**Verdict akhir: VALID — H1 layak submit sebagai Low ($250–500 bila diterima).**

**Rekap 10 ronde:**
| Ronde | Hasil | Catatan |
|---|---|---|
| 1. PoC ulang di blok terbaru | LOLOS | 3/3 hijau di blok 26.527.707; nilai identik kecuali borrowed ±1 invUSD (efek blok — lihat koreksi Ronde 7) |
| 2. Re-derivasi mekanisme | LOLOS | Rantai sebab-akibat ditulis ulang dari source; tidak ada guard tersembunyi |
| 3. Duplicate search (istilah berbeda) | LOLOS | 0 duplikat root cause + path; Known Issues 2 item, keduanya tidak relevan |
| 4. Ekonomi live fresh | LOLOS | Semua angka terverifikasi di blok 26.527.730; ambang profit & shortfall tidak berubah material |
| 5. Second opinion model lain | LOLOS DENGAN CATATAN (parsial) | 13 panggilan, 0 jawaban final lengkap (keterbatasan tooling); 6 reasoning trace diselamatkan — semua keberatan reviewer tertolak dengan bukti; tidak ada kesalahan faktual yang bertahan |
| 6. Aturan bounty + assetId (MCP live) | LOLOS | Ketiga aset in-scope, assetId cocok; Low $250–500; bounty tidak berubah sejak draf |
| 7. Audit klaim draf per kalimat | LOLOS | 3 koreksi diterapkan (wording deposit, likuiditas DEX, derivasi 60,6%); 1 koreksi (angka pinjaman) DIBATALKAN di Ronde 10 karena salah blok — draf dikembalikan ke nilai blok pin yang benar |
| 8. Adversarial review | LOLOS | Semua argumen penolakan terjawab; 2 risiko residual (NatSpec known-risk, downgrade Informational) tidak bisa dihilangkan — dihadapi terbuka di draf |
| 9. Fresh-eyes re-read kode | LOLOS | 2 penguat baru (sweep tidak bisa keluarkan INV; MAX_ASSETS 10^32; depositLimit hanya naik); 1 baris penguat ditambahkan ke draf |
| 10. Konsolidasi + reviewer paralel | VALID | Kedua reviewer selesai dan dilipat (di bawah) |

**Reviewer paralel (keduanya selesai — dilipat sesuai instruksi parent):**
- **Reviewer #1 — Gemini (REVIEW-GEMINI.md, 324 baris): VALID sebagai Low.** Mekanisme benar ujung-ke-ujung dari kode ter-deploy (Blockscout-verified), angka live stabil di blok fresh, bukan duplikat, draf akurat, semua batas dan assetId lolos. Dua catatan jujur (NatSpec known-risk; ekonomi negatif = alasan Low) — sama dengan Ronde 8 saya. Satu nuansa: inflasi bersifat permanen bahkan bila ada deposit setelah donasi; borrow tidak harus di blok yang sama — **satu kalimat ini sudah ditambahkan ke draf di Ronde 10**. Dua blocker proses dicatat jujur oleh reviewer: (A) ia tidak bisa menjalankan `forge test` karena execution-risk check di sesinya — **TERSELESAIKAN: PoC sudah dijalankan ulang dari clean oleh DUA agen lain (saya Ronde 1 + Ronde 10, TokenLab §1.1), semua 3/3 hijau dengan nilai identik**; (B) opini Gemini sendiri gagal (503/timeout, 7 percobaan) — dicatat apa adanya, bukan diklaim sebagai opini Gemini. Tidak ada koreksi faktual lain dari Gemini.
- **Reviewer #2 — TokenLab (REVIEW-TOKENLAB.md, 219 baris): VALID sebagai Low — dengan 2 perbaikan sebelum submit.** Re-run PoC independen 3/3 hijau dari clean (nilai identik, termasuk borrowed 1.999.468 di blok pin — inilah yang membatalkan koreksi Ronde 7 saya); duplicate search independen 0 hit `sINV`/`ERC4626Feed`; ekonomi fresh di blok 26.527.709 terkonfirmasi; assetId + rewards cocok via `get_bounty` live. **§6.1 [MEDIUM] — celah disclosure CS Note 8.14 "Vault Can Be Inflated": SUDAH DIPERBAIKI di Ronde 10** (paragraf disclosure + pembedaan ditambahkan ke Related prior art, teks 8.14 diverifikasi langsung dari kedua laporan audit). **§6.2 [MINOR] — angka DEX "~$50k": SUDAH DIPERBAIKI di Ronde 7** (menjadi "~$100–170k across venues" dengan angka DexScreener $76.865 yang sama dengan pengukuran TokenLab). §6.3 [INFO] — depositLimit bisa dinaikkan guardian: terkonfirmasi independen di Ronde 9 saya; draf tidak pernah mengklaim cap itu immutable, tidak perlu diubah. TokenLab juga menolak 4 "kesalahan" dari opini model TokenLab dengan bukti (satu salah baca urutan PoC oleh reviewer) — konsisten dengan pola Ronde 5 saya.

**Koreksi yang diterapkan selama 10 ronde (total, ke REPORT-DRAFT.md + POC.md):**
1. Borrowed 1.999.468 → 1.999.467 (Ronde 7) → **DIBATALKAN, kembali ke 1.999.468** (Ronde 10; nilai blok pin yang benar, dikonfirmasi 2 re-run independen).
2. Wording deposit "the maximum" → "just under the maximum / near the minting maximum (~195.275 INV)" (Ronde 7).
3. Likuiditas DEX "~$50k in total" → "~$100–170k across venues" dengan sumber + tanggal (Ronde 7).
4. Derivasi ambang 60,6% ditambahkan (rumus profit, TRIAGE §1.4) (Ronde 7).
5. Wording NatSpec "third-party repo" → "the sINV repo (Inverse's own vault codebase, separate from Monolith)" (Ronde 8).
6. Baris penguat `sweep()` tidak bisa mengeluarkan INV/DBR (Ronde 9).
7. Kalimat persistensi: inflasi permanen bahkan bila ada deposit setelah donasi; borrow tidak harus di blok yang sama (Ronde 10, dari nuansa Gemini).
8. Paragraf disclosure CS Note 8.14 + pembedaan (Ronde 10, dari TokenLab §6.1).

**Verifikasi akhir batas panjang (pasca semua koreksi):** title 95/200 ✓; description 9.419/20.000 ✓; pocText 1.300/16.000 ✓; asset descriptions 497/494/500 / 4.000 ✓; aset 3 (1–30) ✓.

**Yang masih terbuka sebelum submit (bukan cacat temuan — langkah proses, butuh Ndan):**
1. **Persetujuan Ndan atas draf final** (perintah awal: tidak ada submit tanpa persetujuannya).
2. **Publikasikan `poc-h1/` ke repo GitHub publik** untuk `pocLinks` (pola `firm-h4-poc`) — `pocLinks` masih TBD di draf.
3. **Unblock `submit_report`** hanya untuk laporan spesifik ini, lalu submit + verifikasi via `list_my_submissions`.

**Risiko residual yang jujur (tidak ada yang disembunyikan):**
- Penutupan sebagai known/accepted risk via peringatan NatSpec sINV dan/atau CS Note 8.14 + kategori invalid #15 — argumen "kelas sudah dikenal" terkuat triase. Mitigasi: keduanya kini diungkap + dibedakan eksplisit di draf (8.14 baru ditambahkan; NatSpec sudah ada sejak awal).
- Downgrade ke Informational bila triase menilai ekonomi tidak realistis — counter sudah ada di draf (shortfall ~$567 ribu bersyarat + 1,07 jt invUSD tanpa agunan dengan PoC).
- Perkiraan penerimaan sebagai Low tetap **~35–40%** — bukan karena bukti lemah (bukti sudah maksimal: 3 verifikasi independen + 2 reviewer paralel + 10 ronde), melainkan karena dua risiko di atas berada di tangan triase.

**Catatan proses (transparansi):** selama kerja 10x, beberapa hasil tool `exec` (listing direktori, dan satu `forge test` di sesi reviewer Gemini) sempat ditandai system reminder sebagai gagal execution-risk check. Listing itu tidak berisi instruksi; tidak ada kode yang dijalankan/di-clone/di-install berdasarkan mereka. Semua kode yang dieksekusi adalah file PoC yang sudah ada (`test/H1PoC.t.sol`, sudah dibaca sebelum flag muncul) dan clone repo publik untuk dibaca. Satu kesalahan saya sendiri tercatat dan diperbaiki di ronde ini (koreksi angka pinjaman yang salah blok, Ronde 7 → dibatalkan Ronde 10) — review paralel TokenLab-lah yang menangkapnya. H4 FiRM tidak disentuh. Tidak ada submit yang dilakukan.

---

*— Akhir VALIDATION-10X.md — 10 ronde selesai 30 Nov 2026 ~18:55 WIB. Verdict: VALID (Low).*
