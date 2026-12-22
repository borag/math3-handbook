---
title: Özet
source: content/F1-proofs/10-cardinality/summary.md
source_hash: "a9d96c69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İki küme, aralarında bir birebir örten fonksiyon varsa eşgüçlüdür, $A \approx B$ (@def:equinumerous). $\approx$ bağıntısı yansıyan, simetrik ve geçişkendir (@prop:card-equinumerous-equivalence). Sonsuz bir küme, kendi bir öz alt kümesiyle eşgüçlü olabilir. $\mathbb{N}$ ile çift sayılar böyledir, açılıştaki otelin bir taşınmadan sonraki odalarla durumu da böyledir.
- Bir küme, bir $\{1, \dots, n\}$ kümesiyle eşgüçlüyse sonludur (@def:finite-set). $\{1, \dots, n + 1\}$ kümesinden $\{1, \dots, n\}$ kümesine birebir fonksiyon yoktur (@thm:no-injection-succ). Bu yüzden eleman sayısı $\lvert A \rvert$ iyi tanımlıdır ve güvercin yuvası ilkesi geçerlidir (@cor:card-pigeonhole). Sonlu bir küme, hiçbir öz alt kümesiyle eşgüçlü değildir. $\mathbb{N}$'nin içine birebir gönderildiği bir küme sonsuzdur.
- Bir küme, sonluysa veya $\mathbb{N}$ ile eşgüçlüyse sayılabilir küme adını alır (@def:countable). Boş olmayan bir küme için bu, ancak ve ancak $\mathbb{N}$'ye birebir bir fonksiyon varsa geçerlidir ve ancak ve ancak $\mathbb{N}$'den örten bir fonksiyon varsa geçerlidir (@prop:countable-iff-injection). Sayılabilir kümelerin alt kümeleri ve görüntüleri sayılabilirdir.
- Cantor eşlemesi $\pi(m, n) = T(m + n) + n$, birebir örten bir $\mathbb{N} \times \mathbb{N} \to \mathbb{N}$ fonksiyonudur (@prop:card-pairing). @alg:pairing onu ve tersini hesaplar. $\mathbb{Z}$ ve $\mathbb{Q}$ kümeleri sayılabilirdir (@thm:rationals-countable). Calkin-Wilf ağacı pozitif rasyonel sayıları tekrar olmadan listeler (@prop:card-calkin-wilf).
- Sayılabilir kümelerin sonlu çarpımları, sayılabilir birleşimleri ve sayılabilir bir kümenin sonlu listeleri sayılabilirdir (@prop:card-product-countable, @prop:card-countable-union, @prop:card-finite-sequences). Sayılabilir birleşimler için ispat sayılabilir seçimi kullanır.
- Bir küme, sayılabilir değilse sayılamaz küme adını alır (@def:uncountable). Köşegen yöntemi, 0 ve 1 dizilerinin kümesi $\{0, 1\}^{\mathbb{N}}$'nin sayılamaz olduğunu ispatlar (@thm:cantor-diagonal). $\chi_S$ göstergesiyle $\mathcal{P}(\mathbb{N})$ da sayılamazdır, $\mathbb{R}$ de öyle.
- $A \to \mathcal{P}(A)$ biçiminde örten bir fonksiyon yoktur (@thm:cantor-power-set). Bu yüzden her $A$ kümesi için $A \prec \mathcal{P}(A)$ olur (@cor:card-power-larger) ve en büyük bir büyüklük yoktur. İspat, teorem hâline getirilmiş Russell paradoksudur.
- $A \preceq B$ ve $B \preceq A$ ise $A \approx B$ olur (@thm:schroeder-bernstein). İki yönde birebir fonksiyonlar bulmak çoğu zaman birebir örten bir fonksiyon bulmaktan kolaydır. Örneğin $[0, 1] \approx (0, 1)$ ve $\mathbb{R} \approx \mathcal{P}(\mathbb{N})$.
- $\mathbb{N}$'nin büyüklüğü $\aleph_0$'dır. Büyüklüğü $\mathbb{N}$'ninkinden büyük ve $\mathbb{R}$'ninkinden küçük olan hiçbir küme olmadığını söyleyen süreklilik hipotezi, kümelerin olağan aksiyomlarından ne ispatlanabilir ne de çürütülebilir. Seçim aksiyomu, herhangi iki kümeyi karşılaştırılabilir kılar.
- Lean'de birebir örten bir fonksiyon, bir `α ≃ β` denkliğidir: bir fonksiyon ve onun tersi. Mathlib'de `Countable`, `Nat.pair`, `Function.cantor_surjective` ve `Function.Embedding.schroeder_bernstein` vardır. Köşegen yöntemi ve Cantor teoremi birkaç satırla yazılır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A \approx B$ | $A$, $B$ ile eşgüçlüdür: $A$'dan $B$'ye birebir örten bir fonksiyon vardır | @sec:same-size |
| $\lvert A \rvert$ | sonlu bir $A$ kümesinin eleman sayısı | @sec:finite-sets |
| $\chi_S$ | bir $S$ alt kümesinin gösterge fonksiyonu; $S$ üzerinde değeri 1, $S$ dışında 0 | @sec:diagonal-argument |
| $A \preceq B$ | $A$, en çok $B$ kadar büyüktür: $A$'dan $B$'ye birebir bir fonksiyon vardır | @sec:cantor-theorem |
| $A \prec B$ | $A$, $B$'den küçüktür: $A \preceq B$ ve $A$, $B$ ile eşgüçlü değildir | @sec:cantor-theorem |
| $\aleph_0$ | alef sıfır; $\mathbb{N}$'nin ve her sayılabilir sonsuz kümenin büyüklüğü | @sec:continuum-choice |
