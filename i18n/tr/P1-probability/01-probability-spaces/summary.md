---
title: Özet
source: content/P1-probability/01-probability-spaces/summary.md
source_hash: "b02c34f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir rastgele deneyin, sonuçlardan oluşan bir örnek uzayı $\Omega$ vardır. Olaylar sonuç kümeleridir; “veya”, “ve” ve “değil” sırasıyla birleşim, kesişim ve tümleyen olur (@sec:ps-outcomes-events).
- Sonsuz deneyler için saymak yetmez. İlk tura gelene kadar atılan madenî para, sayılabilir çoklukta olay için toplamsallık ister. Sonsuz sayıda atışta ve bir dart atışında her sonucun olasılığı 0'dır, bu yüzden olasılık kümeler üzerinde verilmelidir (@sec:ps-beyond-finite).
- Bir σ-cebir $\Omega$'yı içerir, tümleyenler ve sayılabilir birleşimler altında kapalıdır (@def:sigma-algebra). Üyeleri olaylardır (@def:event-general). $\sigma(\mathcal{C})$ σ-cebiri, $\mathcal{C}$'yi içeren en küçük σ-cebirdir.
- Bir olasılık ölçüsü için $\mathbb{P}(\Omega) = 1$ olur ve ölçü sayılabilir toplamsaldır (@def:probability-space). Sonlu modeller olasılık uzaylarıdır (@prop:finite-space-is-probability-space).
- Aksiyomlardan şunlar çıkar: $\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$, monotonluk ve $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$ (@thm:probability-properties). $\mathbb{P}(\bigcup_n A_n) \le \sum_n \mathbb{P}(A_n)$ birleşim sınırı bütün olaylar için geçerlidir (@thm:union-bound).
- Olasılık, artan ve azalan olaylar boyunca süreklidir (@thm:continuity-of-probability). Bu, $\mathbb{P}(\text{hiç tura gelmemesi}) = 0$ gibi limitleri verir.
- Sayılabilir bir küme üzerinde olasılık, $\sum p(\omega) = 1$ koşulunu sağlayan bir ağırlık fonksiyonu $p$ ile aynı şeydir (@def:discrete-probability-space). Bir doğal sayının adil seçimi diye bir şey yoktur.
- $[0, 1]$ üzerindeki düzgün olasılık her aralığa uzunluğunu verir (@def:uniform-interval). Borel kümeleri üzerinde vardır (@thm:uniform-interval-exists, N6'da ispatlanır). Noktaların ve sayılabilir kümelerin olasılığı 0'dır. Buffon'un iğnesi bir doğruyu $\frac{2\ell}{\pi d}$ olasılığıyla keser.
- $[0, 1)$'in bütün alt kümelerini ölçen adil bir olasılık yoktur: bir Vitali kümesinin olasılığı yoktur (@thm:no-uniform-all-subsets). Bir olasılık uzayının σ-cebirini açıkça belirtmesinin nedeni budur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Omega$ | örnek uzay, bütün sonuçların kümesi | @sec:ps-outcomes-events |
| $\mathcal{F}$ | örnek uzay üzerinde bir σ-cebir, olaylar ailesi | @sec:ps-axioms |
| $\mathbb{P}(A)$ | $A$ olayının olasılığı | @sec:ps-axioms |
| $\sigma(\mathcal{C})$ | bir küme ailesinin ürettiği σ-cebir | @sec:ps-axioms |
| $\mathcal{B}(\mathbb{R})$ | aralıkların ürettiği Borel kümelerinin σ-cebiri | @sec:ps-axioms |
