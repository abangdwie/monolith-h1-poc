# VALIDATION — PoC H1 (Monolith, donation → ERC4626Feed → unbacked invUSD)

> **Verdict akhir: VALID — layak submit sebagai Low ($250–500 bila diterima).**
> **Tanggal:** 30 Nov 2026 ~18:30 WIB. **Penulis:** Calm (subagent PoC + validasi).
> **Dasar:** [POC.md](./POC.md) (3/3 hijau, 2× dari clean) + pipeline validasi penuh
> (mantis-bounty SKILL.md langkah 5–6, perintah Ndan 30 Nov 17:46 WIB).

---

## 1. PoC run 1 + clean re-run

| Run | Hasil | Nilai kunci |
| --- | --- | --- |
| Run 1 (`forge-test-run1.log`) | 3/3 PASS | unbacked 1.068.307 invUSD; feed $7,6526 → $16,5984; sell 100k → 99.999 USDS |
| Run 2 dari clean (`forge clean && forge test`, `forge-test-run2.log`) | 3/3 PASS | **nilai identik** (satu-satunya diff = waktu eksekusi) |
| Trace test utama (`forge-trace-main.log`) | 728 baris | tersimpan |

## 2. Live state: blok fork (26.527.513) vs blok fresh (26.527.621, ~1 jam kemudian)

| Item | Blok 26.527.513 (fork) | Blok 26.527.621 (fresh) | Kesimpulan |
| --- | --- | --- | --- |
| sINV totalAssets | 232.724.715,028e18 | 232.724.797,225e18 | +82 INV (yield wajar), stabil |
| sINV totalSupply | 223.412.990,902e18 | sama persis | stabil |
| previewRedeem(1e18) | 1,041679421095837157 | 1,041679789012415393 | drift +0,00004%, stabil |
| depositLimit() | 428.000 INV | 428.000 INV | cap masih berlaku |
| Feed latestRoundData | $7,652627988676348086 | $7,652630684153199094 | stabil |
| Lender totalPaidDebt | 274.488,448e18 | sama persis | stabil |
| Lender freePsmAssets | 235.157,309e18 | sama persis | stabil |
| Coin totalSupply | 510.962,850e18 | sama persis | stabil |
| getCollateralPrice / reduceOnly | $7,6526 / false | $7,6526 / false | stabil |

Angka PoC masih berlaku di blok fresh. Tidak ada perubahan state yang membatalkan temuan.

## 3. Duplicate review #2 (grep ulang semua audit + Known Issues + web)

| Sumber | Yang dicek | Hasil |
| --- | --- | --- |
| ChainSecurity Oct 2025 + re-audit Mar 2026 | `sINV`, `ERC4626Feed`, `donat` | CS-008 "Inflated PSM Vaults" = donasi ke **PSM vault** untuk amplifikasi rounding buy/sell. Vault berbeda, efek berbeda. **Bukan duplikat.** Note 8.7 "Redeemable Collateral Can Be Donated" = donasi ke **kontrak Lender**, dinilai BENIGN. Target berbeda. **Bukan duplikat.** |
| yAudit Jun 2025 | `donat`, `feed`, `oracle` | Informational #5 "Use of balanceOf() in vault totalAssets()" = peringatan generik soal **Monolith Vault** (Coin vault), "no direct impact", fix MIN_SHARES untuk first-deposit. **Prior art terdekat**, tapi vault berbeda + tidak ada jalur oracle/borrow. **Bukan duplikat** (root cause berbeda) — WAJIB diungkap di laporan sebagai related prior art. |
| Sherlock Des 2025 | `feed`, `oracle`, `donat` | Feed hanya dipakai sebagai mock (`FeedMock.setPrice`). Tidak ada temuan oracle/feed. Bersih. |
| Nemesis Apr 2026 | `feed`, `oracle`, `sINV` | NM-005 soal staleness boundary writeOff — mekanisme berbeda. Bersih. |
| Known Issues (halaman bounty) | — | Hanya 2 item: staking-rewards timing + kontrol deployer ≤5%. Tidak ada soal feed/sINV. Bersih. |
| Peringatan NatSpec repo sINV | `sInv.sol:29` ( diverifikasi dari clone repo) | *"Any protocol in which sudden, large and atomic increases in the value of an asset may be a security risk should not integrate this vault."* — peringatan generik untuk integrator, BUKAN temuan Monolith; jalur spesifik (donasi → ERC4626Feed → pinjam invUSD) tidak pernah ditulis sebagai temuan. **Risiko residual #1** (lihat §5). |
| Web search (2 query) | writeup publik | Tidak ada writeup yang menjelaskan jalur H1. Yang muncul: insiden TWAP 2022 (oracle berbeda, generasi protokol berbeda), Immunefi Alchemix #57335 (protokol + efek berbeda), profil risiko Pharos invUSD (menandai sINV "very high risk" + "single Curve INV/WETH EMA" sebagai faktor risiko — TANPA jalur serangan; justru mendukung premis kerapuhan feed). |

## 4. Second opinion — Groq `openai/gpt-oss-120b` (5.498 token)

**Yang DITERIMA:** mekanisme sound; **bukan duplikat** (prior art terdekat = yAudit (b), tapi jalur borrow-oracle-nya baru); verdict "distinct finding".

**Yang DITOLAK (dengan bukti — reviewer bisa salah soal fakta):**

| Klaim reviewer | Kenapa ditolak |
| --- | --- |
| Lender punya fungsi `borrow()` dan guard `reduceOnly` saat harga turun (`price < lastPrice * (1-maxDrop)`, "Lender.sol line ~210", "MonolithVault.sol line ~112") | **Fabrikasi.** Kode yang dibaca langsung: tidak ada fungsi `borrow()` (pinjam lewat `adjust()`), tidak ada cek maxDrop/lastPrice — `getCollateralPrice()` hanya set reduceOnly saat harga 0/invalid, staleness > threshold, atau totalDebt > totalCollateralValue. Test fork membuktikan reduceOnly tetap false. Nama file pun salah (vault-nya `sInv.sol`, repo Inverse). |
| "Chainlink 8 desimal × previewRedeem 18 desimal → harga 26 desimal; angka $16,6 salah 10⁸" | **Premis salah.** Feed bawah (ChainlinkCurveFeed) `decimals() == 18` — terverifikasi live; constructor ERC4626Feed mewajibkan 18. Angka $7,6526/$16,5984 adalah jawaban `latestRoundData` on-chain langsung (18 desimal), terverifikasi via `cast` DAN test fork. Tidak ada kesalahan skala. |
| Rating **Medium** karena "attacker bisa dump invUSD di DEX (Curve pool invUSD/USDS)" | **Terbantah oleh data.** Likuiditas DEX invUSD hanya ~$50 ribu total (LCX: $49,6 ribu di 3 pool, volume 24j $467; invUSD/USDC $22,4 ribu; proposal Curve 23 Nov: sDOLA/invUSD $77,1 ribu, invUSD/USDC $44,5 ribu). Tidak mungkin menjual $2 jt mendekati $1. Jalur keluar tetap PSM (~235 ribu USDS). |
| Profit attacker (implisit di rating Medium) | **Mengabaikan biaya penyerang sendiri.** Outlay $5,1 jt (195 ribu INV deposit + 500 ribu INV donasi); bila default dan jual sebisanya (≤ ~$300 ribu via PSM+DEX), rugi ~$4,8 jt. Bila lunasi lalu redeem: pulih 422.921 INV ($3,1 jt) vs outlay $5,1 jt → rugi ~$2 jt. P&L penyerang negatif di semua skenario pada skala yang bisa dicapai (f ≤ 45,6% via minting; butuh >60,6% untuk balik modal). |

**Dampak protokol yang jujur (dikoreksi dari "unbacked 1,07 jt"):** shortfall saat default =
debt 1.999.468 invUSD − nilai SEBENARNYA agunan (187.197 sINV × $7,6526 = $1.432.477) ≈
**$567 ribu**, DAN hanya bila nilai donasi sudah diekstrak redeemer lain sebelum likuidasi
(bila tidak, saham sINV yang disita masih bernilai inflated $3,1 jt). Angka "unbacked 1.068.307"
tetap benar sebagai "pinjaman di atas batas LTV 65%", tapi shortfall $567 ribu adalah ukuran
kerugian protokol yang lebih tepat — keduanya dicantumkan di draf laporan.

## 5. Validasi draf terhadap aturan bounty (bukan cuma skema)

Bounty: Monolith Stablecoin Factory `cmuzyolgj000706jtsmhezppg`. Rewards Low $250–500 (DOLA).

| Cek | Hasil |
| --- | --- |
| Aset H1 terdaftar in-scope (identifier = alamat, case-insensitive) | ✅ Lender invUSD `0xf8B349dA…` → assetId `cmuzyolhr000a06jtgoliqyhe`; sINV `0x08d23468…` → `cmuzyolhr000c06jt16e3iks7`; ERC4626Feed `0x5221571f…` → `cmuzyolhr000e06jt4waw0uqc` (ketiganya `inScope: true`, dari `list_bounties.json`, 21 aset total) |
| Modal ~$5,1 jt vs batas out-of-scope "economic attacks >$100M" | ✅ jauh di bawah |
| Bukan isu Chainlink | ✅ harga INV/USD bawah akurat; manipulasi ada di komposisi feed Monolith sendiri (vault rate) |
| Kategori invalid #11 (donasi token ke kontrak) | ✅ pengecualian berlaku: donasi merugikan protokol, bukan hanya user |
| Kategori invalid #14 (rekomendasi stale-price check oracle) | ✅ temuan adalah fund loss dengan PoC, bukan rekomendasi; draf memimpin dengan unbacked minting, TWAP hanya disebut sebagai salah satu opsi fix |
| Kategori invalid #22 (design decision tanpa loss) | ✅ ada loss of funds (shortfall s.d. ~$567 ribu) |
| Kategori invalid #15 (temuan audit acknowledged) | ⚠️ yAudit #5 / CS-008 satu keluarga generik — diungkap eksplisit di draf sebagai related prior art + alasan beda root cause |
| Kriteria severity Low ("Minor issues with limited impact") + catatan mitigasi 1 jam | ✅ cocok: Lender belum immutable (deadline ~Apr 2030), operator bisa pause; dampak live terbatas likuiditas keluar |
| Batas panjang (title ≤200, description ≤20.000, pocText ≤16.000, asset description ≤4.000) | ⏳ dicek saat draf ditulis (lihat REPORT-DRAFT.md) |
| PoC repo publik untuk pocLinks | ⏳ **langkah pre-submit yang tersisa**: publikasikan `poc-h1/` ke repo GitHub publik (pola sama seperti `firm-h4-poc`) — butuh perintah Ndan, belum dilakukan |

## 6. Risiko residual (dinamai, tidak disembunyikan)

1. **Peringatan NatSpec sINV** — juri bisa menilai kelas risikonya "diketahui" karena peringatan itu ada di repo sINV. Counter: peringatan itu generik, ada di repo pihak ketiga (bukan halaman bounty — halaman adalah sumber kebenaran utama per aturan bounty), tidak pernah menjadi temuan Monolith, dan Monolith tetap mengintegrasikan vault itu sebagai feed tanpa TWAP/bounds.
2. **Keluarga donasi-inflasi sudah didokumentasikan** (yAudit #5, CS-008, CS-022) — juri bisa menilai root cause "donation inflates share price" sudah dikenal. Counter: ketiganya vault/efek berbeda (PSM vault rounding, Coin Vault first-deposit, donasi ke Lender yang benign); jalur oracle→borrow H1 tidak ada di audit mana pun; Mantis menilai duplikat dari root cause + jalur + dampak.
3. **Downgrade ke Informational** — bila juri menilai ekonomi tidak realistis (P&L penyerang negatif). Counter: shortfall protokol s.d. ~$567 ribu + 1,07 jt invUSD tercetak tanpa agunan adalah dampak nyata dengan PoC; kriteria Low ("limited impact") memang dibuat untuk kasus seperti ini.
4. **Zellic v12 AI audit** — link publik retired, tidak bisa dicek (residual unknown kecil, sudah dicatat di TRIAGE).

## 7. Verdict

**VALID.** Mekanisme terbukti 2× dari clean, live state stabil di blok fresh, bukan duplikat
dari audit/kontes/Known Issues/writeup mana pun, semua aset in-scope dengan assetId platform
yang benar, dan severity Low jujur (bukan oversell). Draf laporan dibuat di
[REPORT-DRAFT.md](./REPORT-DRAFT.md) — Part A payload siap submit (minus pocLinks publik,
menunggu perintah publikasi repo), Part B catatan validasi. **Tidak ada submit tanpa
persetujuan Ndan.**
