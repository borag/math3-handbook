---
title: Özet
source: content/D14-computational-complexity/09-barriers/summary.md
source_hash: "8fe1e933"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Ne $\mathrm{P} = \mathrm{NP}$ ne de $\mathrm{P} \neq \mathrm{NP}$ her kâhinle geçerlidir. Demek ki görelileşen hiçbir ispat bu soruyu karara bağlamaz (@prop:barr-relativization).
- Zaman hiyerarşisi teoremleri, Savitch teoremi ve Toda teoremi her kâhinle geçerlidir. $\mathrm{SAT}$'ın $\mathrm{NP}$ için ve $\mathrm{TQBF}$'nin $\mathrm{PSPACE}$ için tamlığı ile $\mathrm{DTIME}(T) \subseteq \mathrm{SPACE}(\sqrt{T \log T})$ ise her kâhinle geçerli değildir (@prop:barr-fails).
- Rastgele bir $A$ kâhini için, her biri $1$ olasılıkla, $\mathrm{P}^A \neq \mathrm{NP}^A$ ve $\mathrm{NP}^A \neq \mathrm{coNP}^A$ olur (@thm:barr-random-oracle, @thm:barr-np-conp).
- Doğal bir özelliğe doğruluk tablosundan $2^{O(n)}$ zamanda karar verilebilir ve bir $c$ sabiti ve bütün büyük $n$'ler için bu özellik $n$ değişkenli en az $2^{-cn} \cdot 2^{2^n}$ fonksiyon içerir (@def:barr-natural).
- Bir $\varepsilon > 0$ için $\mathrm{P/poly}$ içindeki bir fonksiyon ailesi, büyüklüğü $2^{k^\varepsilon}$ olan devrelere karşı sözde rastgele ise hiçbir doğal özellik $\mathrm{P/poly}$'ye karşı yararlı değildir (@thm:barr-razborov-rudich).
- $\mathrm{MCSP} \in \mathrm{P}$ ise böyle bir aile yoktur (@cor:barr-mcsp).
- $\mathrm{NP}^A \not\subseteq \mathrm{P}^{\tilde A}$ olan bir $A$ ve $A$'nın bir $\tilde A$ düşük dereceli genişletmesi vardır; $\mathrm{NP}^{\tilde A} \subseteq \mathrm{P}^A$ olan başkaları da vardır. Demek ki ne $\mathrm{NP} \subseteq \mathrm{P}$ ne de $\mathrm{NP} \not\subseteq \mathrm{P}$ cebirselleşir (@thm:barr-algebrization).
- $p$ tek sayı olan bir asal olmak üzere $\mathbb{F}_p$ üzerinde, $n$ değişkenli çok doğrusal bir polinomun $(\frac12, \dots, \frac12)$ noktasındaki değeri, kelimelerdeki değerlerinin toplamının $2^{-n}$ katıdır (@prop:barr-point).
- İspatsız ifade edilenler: kısmi fonksiyonlar için en küçük devre büyüklüğü problemi rastgele indirgemeler altında NP-zordur (@thm:barr-hirahara) ve $\mathrm{NEXP} \not\subseteq \mathrm{ACC}^0$ olur (@thm:barr-williams).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S^A$ | bütün makineler ve devreler için $A$ kâhinli $S$ önermesi | @sec:barr-relativizing |
| $W_x$ | $1 \leq j \leq n = \lvert x \rvert$ olan $n$ tane $x \, 1^j \, 0^{n-j}$ kelimesi | @sec:barr-random-oracle |
| $Z_n$ | rastgele bir kâhinin $n$ uzunluğunda hiçbir tanığı olmaması olayı | @sec:barr-random-oracle |
| $\mathcal{P}_n$ | $n$ değişkenli, $\mathcal{P}$ özelliğini taşıyan fonksiyonlar | @sec:barr-natural |
| $\mathcal{H}_n$ | $n$ değişkenli, büyüklüğü $2^n / (2n)$'den büyük olan fonksiyonlar | @sec:barr-natural |
| $f_y$ | ailenin, anahtarı $y$ olan fonksiyonu | @sec:barr-razborov-rudich |
| $\mathrm{MCSP}$ | bir doğruluk tablosu ile büyüklük için bir $s$ sınırından oluşan ikililer | @sec:barr-mcsp |
| $\tilde A_{n, K}$ | $K$ üzerinde $n$ değişkenli, $A$'yı genişleten polinom | @sec:barr-algebrization |
| $\delta_w$ | $w$'de $1$, öbür kelimelerde $0$ olan çok doğrusal polinom | @sec:barr-algebrization |
| $\mathrm{ACC}^0$ | $\mathrm{MOD}_m$ kapıları olan, polinom büyüklükte ve sabit derinlikte devreleri olan kümeler | @sec:barr-ways-around |
