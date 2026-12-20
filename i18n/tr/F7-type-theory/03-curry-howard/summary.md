---
title: Özet
source: content/F7-type-theory/03-curry-howard/summary.md
source_hash: "a8a3e609"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- BHK yorumu bir formülün ispatını bir inşa olarak, bir koşullu önermenin ispatını ise bir yöntem olarak okur (@def:cuho-bhk). Sezgici mantık bu okumanın mantığıdır.
- İspat terimleri, Bölüm 2'deki tipli terimlerin $\bot$ ve $\operatorname{abort}$ ile genişletilmiş hâlidir (@def:cuho-proof-term). Doğal çıkarımın her türetiminin bir ispat terimi, her ispat teriminin de bir türetimi vardır (@alg:cuho-extract, @prop:cuho-proof-to-term, @fig:cuho-opening). Bu yüzden bir formül, ancak ve ancak kapalı bir terimi varsa sezgici olarak türetilebilir (@thm:cuho-curry-howard).
- Dolambaç, bir önceki adımda getirilmiş bir bağlacın, bir abortun ya da bir case teriminin elemesidir. Onu kaldırmak bir indirgeme adımıdır (@def:cuho-detour, @fig:cuho-detour, @alg:cuho-normalize). Her ispat teriminin bir normal biçimi vardır (@thm:cuho-normalization, @lem:cuho-abort).
- Normal terimler girişler, omurgalar, omurgaların abortları ve omurgalar üzerindeki case terimleridir (@lem:cuho-normal-shape). Bu yüzden alt formül özelliğine sahiptirler (@thm:cuho-subformula). Bu özellik mantığı tutarlı kılar (@prop:cuho-consistency) ve ona disjonksiyon özelliğini verir (@prop:cuho-disjunction).
- Normal terimler üzerinde yapılan bir arama, $\vee$ içermeyen formüller için doluluk problemine karar verir (@alg:cuho-inhabit, @thm:cuho-inhabitation-decidable, @fig:cuho-search). Aramanın başarısız ağacı, Peirce yasasının neden ispatının olmadığını gösterir (@prop:cuho-peirce). Tek bağlacı $\to$ olan formüller için problem PSPACE-tamdır (@thm:cuho-statman).
- Kripke modelleri (@def:cuho-kripke, @def:cuho-forcing, @lem:cuho-persistence, @fig:cuho-kripke) sağlamdır (@prop:cuho-kripke-sound). Asal teorilerin kanonik modeliyle sonlu modeller için tamdır (@thm:cuho-kripke-complete, @lem:cuho-prime, @lem:cuho-truth, @fig:cuho-canonical). Bir program karşı modeller bulur (@alg:cuho-kripke).
- Negatif çeviri, klasik mantığı sezgici mantığın içine gömer (@def:cuho-negative, @lem:cuho-stable, @prop:cuho-double-negation). Klasik yasalar kontrol operatörlerinin tipleridir ve Lean onları hesaplanmayan aksiyomlardan alır.
- $\to$, $\wedge$ ve doğru bir $\top$ formülünün ispat terimleri bir Kartezyen kapalı kategori oluşturur. Bu, atomlar üzerindeki serbest olandır ve F6'ya bağlantı kısmı bunu belirtir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Gamma \vdash_{\mathrm{i}} A$ | $A$'nın $\Gamma$'dan sezgici bir türetimi vardır | @sec:cuho-bhk |
| $\operatorname{abort}_A M$ | $\bot$'nin bir $M$ ispatından yapılan $A$ ispatı | @sec:cuho-correspondence |
| $\operatorname{inl}_B M$, $\operatorname{inr}_A M$ | $A$ ve $B$ ispatlarından yapılan $A \vee B$ ispatları | @sec:cuho-correspondence |
| $\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$ | bir tikel evetlemenin $M$ ispatı üzerinde durumlara ayırarak ispat | @sec:cuho-correspondence |
| $E[M]$ | ana kısmı $M$ olan bir eleme | @sec:cuho-normalization |
| $\operatorname{Sub}(A)$ | $A$'nın alt formüllerinin kümesi | @sec:cuho-normalization |
| $w \Vdash A$, $w \nVdash A$ | $w$ dünyası $A$'yı zorlar, $A$'yı zorlamaz | @sec:cuho-kripke |
| $A^{\mathrm{N}}$, $\Gamma^{\mathrm{N}}$ | bir formülün, bir formül kümesinin negatif çevirisi | @sec:cuho-classical |
