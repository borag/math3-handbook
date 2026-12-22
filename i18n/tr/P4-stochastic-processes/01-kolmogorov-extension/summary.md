---
title: "Özet"
source: content/P4-stochastic-processes/01-kolmogorov-extension/summary.md
source_hash: "fa9a4c5c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir stokastik süreç, bir $T$ kümesiyle indislenmiş bir rastgele elemanlar ailesidir, dolayısıyla $E^T$'nin, çarpım σ-cebiriyle, bir rastgele elemanıdır (@def:kext-process). Ölçülebilir silindirler, bu σ-cebiri üreten bir cebir oluşturur (@def:kext-cylinder-sigma, @prop:kext-cylinder-product).
- Sonlu boyutlu dağılımlar bir sürecin dağılımını belirler (@def:kext-fdd, @prop:kext-fdd-determine). Bunlar bir projektif aile oluşturur (@def:kext-projective-family). Kovaryansı pozitif yarı tanımlı olan Gauss dağılımları ve Markov zincirlerinin dağılımları örneklerdir (@prop:kext-gaussian-consistent, @ex:kext-markov-family).
- Bir Polonya uzayında her projektif aile, $S^T$ üzerindeki yalnız bir olasılığın görüntülerinin ailesidir (@thm:kext-extension). İspat, Ulam lemmasından gelen kompakt kümelerle $\mu_0$'ı bir ön ölçü yapar (@lem:kext-ulam, @lem:kext-compact-class).
- Kanonik süreç aileyi $S^T$ üzerinde gerçekleştirir (@def:kext-canonical-process). Bu, bağımsız aileleri, Gauss süreçlerini ve Markov zincirlerini verir (@cor:kext-existence) ve kanonik süreç, aynı dağılımlara sahip her sürecin bir modelidir (@prop:kext-unique).
- Çarpım σ-cebirinin her olayı sayılabilir sayıda koordinata bağlıdır (@thm:kext-countable-coordinates). Dolayısıyla $T = [0, 1]$ için sürekli yollar ve sınırlı yollar olay oluşturmaz (@prop:kext-continuous-not-measurable, @exr:kext-not-measurable-sets).
- Bir başlangıç dağılımı ve bütün geçmişi kullanan çekirdekler, koşullu dağılımları bu çekirdekler olan, diziler üzerinde yalnız bir dağılım tanımlar (@thm:kext-ionescu-tulcea). Pólya torbası bir örnektir.
- De Finetti teoremi gereğince, değiştirilebilir bir dizi, terimleri bağımsız ve aynı dağılımlı olan dizilerin bir karışımıdır (@prop:kext-de-finetti).

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $T$ | bir sürecin indis kümesi | @sec:kext-processes |
| $(E, \mathcal{E})$ | bir sürecin durum uzayı | @sec:kext-processes |
| $E^T$ | $T$'den $E$'ye bütün fonksiyonların kümesi | @sec:kext-processes |
| $\pi_t$, $\pi_J$ | $t$'deki koordinat ve $J \subseteq T$'ye kısıtlama | @sec:kext-processes |
| $\pi_{JI}$ | $I \subseteq J$ için $E^J$'den $E^I$'ya kısıtlama | @sec:kext-processes |
| $\mathcal{E}^{\otimes T}$ | $E^T$ üzerindeki çarpım σ-cebiri | @sec:kext-processes |
| $\mu_X$ | bir sürecin $E^T$ üzerindeki dağılımı | @sec:kext-processes |
| $\mu_J$ | $E^J$ üzerindeki sonlu boyutlu dağılım ya da bir projektif ailenin bir üyesi | @sec:kext-processes |
| $\nu_{t_1 \ldots t_k}$ | farklı anlardan oluşan $t_1, \ldots, t_k$ listesi için $E^k$ üzerinde bir dağılım | @sec:kext-projective |
| $K$, $K_J$ | bir kovaryans fonksiyonu ve onun $J$ üzerindeki $K_J$ matrisi | @sec:kext-projective |
| $S$ | bir Polonya durum uzayı | @sec:kext-extension |
| $\mathcal{A}$, $\mu_0$ | ölçülebilir silindirlerin cebiri ve onun üzerindeki fonksiyon | @sec:kext-extension |
| $X_t$ | kanonik süreç, $X_t(\omega) = \omega(t)$ | @sec:kext-canonical |
| $T_0$ | bir olayın bağlı olduğu sayılabilir bir koordinat kümesi | @sec:kext-countable |
| $P_n$ | $n$ adımının, $E^{n+1}$'den $E$'ye çekirdeği | @sec:kext-ionescu |
| $\lambda_n$ | bir dizinin ilk $n + 1$ teriminin dağılımı | @sec:kext-ionescu |
| $\mathcal{E}_X$ | bir dizinin değiştirilebilir σ-cebiri | @sec:kext-uses |
| $\Lambda_\omega$ | de Finetti teoreminin rastgele dağılımı | @sec:kext-uses |
