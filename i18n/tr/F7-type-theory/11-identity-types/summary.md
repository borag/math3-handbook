---
title: Özet
source: content/F7-type-theory/11-identity-types/summary.md
source_hash: "c7b5f6dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Eşitliğin iki biçimi vardır: çekirdeğin karar verdiği tanımsal eşitlik ve terimleri ispat olan özdeşlik tipi (@fig:idty-opening). Lean'de `Eq`, `Prop` içindeki özdeşlik tipidir ve bir yeniden yazma bir eleme işlemidir.
- Özdeşlik tipinin oluşum kuralı, $\mathrm{refl}$ kurucusu ve hesaplama kuralıyla birlikte J eleyicisi vardır (@def:idty-identity, @def:idty-j, @fig:idty-j). Lean'in `Eq.rec` özyineleyicisi, J'nin tabanlı biçimidir. Bölüm 9'daki çekirdek `Id` tipini ve J'yi kabul eder (@alg:idty-j).
- Yol tümevarımı simetriyi, geçişkenliği, fonksiyonların etkisini ve taşımayı verir (@prop:idty-symm, @prop:idty-trans, @prop:idty-ap, @def:idty-transport, @prop:idty-transport, @fig:idty-transport). Bir tipin yolları, yollar farkıyla bir grupoit oluşturur (@thm:idty-groupoid, @fig:idty-groupoid) ve çekirdek her yasayı denetler (@alg:idty-paths).
- UIP ile K aksiyomu denktir (@def:idty-uip, @thm:idty-k-uip). Grupoit modeli, ikisinin de kurallardan çıkmadığını gösterir (@thm:idty-hofmann-streicher, @fig:idty-groupoid-model). Lean'de ikisi de ispat ilgisizliği sayesinde geçerlidir (@prop:idty-lean-uip).
- Fonksiyon genişlemesi de kurallardan çıkmaz. Lean bunu bölüm tiplerinden ispatlar ve W-tipleri buna ihtiyaç duyar.
- Tipler uzaylar gibi okunur: büzülebilir tipler, önermeler ve kümeler ilk h-düzeyleridir (@def:idty-contractible, @fig:idty-hlevels). Denklikler çift tersinir dönüşümlerdir (@def:idty-equivalence) ve küçük sonlu tiplerde bunlardan $n!$ tane vardır (@alg:idty-equivs).
- Univalence aksiyomu $\mathrm{idtoeqv}$ dönüşümünü bir denklik yapar (@def:idty-univalence, @fig:idty-univalence) ve fonksiyon genişlemesini gerektirir (@thm:idty-ua-funext). Simpleksel kümelerde ve kübik kümelerde modelleri vardır.
- `Bool ≃ Bool` tipinin iki elemanı vardır (@prop:idty-bool-equivs, @fig:idty-bool), bu yüzden univalence, Lean'in ispat ilgisizliği ile çelişir (@thm:idty-not-lean, @fig:idty-lean).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{Id}_A(a, b)$ | $A$ tipinin $a$ ve $b$ terimlerinin özdeşlik tipi | @sec:idty-rules |
| $\mathrm{refl}_a$ | $a$'nın yansıma yolu | @sec:idty-rules |
| $\mathrm{J}$ | özdeşlik tipinin eleyicisi, yol tümevarımı | @sec:idty-rules |
| $\mathrm{sym}(p)$ | $p$ yolunun tersi | @sec:idty-groupoid |
| $\mathrm{trans}(p, q)$ | $p$ ve $q$ yollarının bileşkesi | @sec:idty-groupoid |
| $\mathrm{ap}_f$ | $f$ fonksiyonunun yollar üzerindeki etkisi | @sec:idty-groupoid |
| $\mathrm{transport}^P(p, u)$ | $u$'nun $P$ ailesinde $p$ yolu boyunca taşınması | @sec:idty-groupoid |
| $\mathrm{isContr}(A)$ | $A$'nın büzülebilir olduğunu gösteren ispatların tipi | @sec:idty-homotopy |
| $\mathrm{isProp}(A)$ | $A$'nın bir önerme olduğunu gösteren ispatların tipi | @sec:idty-homotopy |
| $\mathrm{isSet}(A)$ | $A$'nın bir küme olduğunu gösteren ispatların tipi | @sec:idty-homotopy |
| $\mathrm{biinv}(f)$ | $f$'nin sol ve sağ tersleri ile yollarının tipi | @sec:idty-homotopy |
| $A \simeq B$ | $A$'dan $B$'ye denkliklerin tipi | @sec:idty-homotopy |
| $\mathrm{idtoeqv}$ | tipler arasındaki yollardan denkliklere giden dönüşüm | @sec:idty-homotopy |
| $\mathrm{ua}$ | univalence ile verilen $\mathrm{idtoeqv}$'nin tersi | @sec:idty-homotopy |
