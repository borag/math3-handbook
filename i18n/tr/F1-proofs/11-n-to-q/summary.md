---
title: Özet
source: content/F1-proofs/11-n-to-q/summary.md
source_hash: "d46133d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Peano sistemi, bir başlangıç $z$ ve birebir bir adım $s$ içeren bir kümedir. Burada $z$, $s$'nin bir değeri değildir ve tümevarım aksiyomu geçerlidir (@def:peano-system). Her aksiyom gereklidir: herhangi birini çıkarırsak @ex:nq-not-peano içindeki sistemlere izin vermiş oluruz.
- Özyineleme teoremi (@thm:recursion-theorem) şunu söyler: her $a \in X$ ve her $g \colon X \to X$ için $f(0) = a$ ve $f(s(n)) = g(f(n))$ koşullarını sağlayan tek bir $f \colon \mathbb{N} \to X$ vardır. İspatı, iki kuralın zorunlu kıldığı en küçük ikililer kümesini alır ve bunun bir fonksiyonun grafiği olduğunu gösterir.
- $\mathbb{N}$ üzerindeki toplama ve çarpma özyineleme teoreminden gelir: $m + s(n) = s(m + n)$ ve $m \cdot s(n) = mn + m$ (@eq:nq-add, @eq:nq-mul). Değişme ve sadeleştirme gibi kuralları tümevarımla çıkar (@prop:nat-add-comm, @prop:nq-add-cancel, @prop:nq-mul-rules). $n = m + k$ anlamına gelen $m \leq n$ sıralaması bir tam sıralamadır ve $m$ ile $s(m)$ arasında hiçbir sayı yoktur (@prop:nq-nat-order).
- Tam sayılar, $a + d = b + c$ bağıntısına göre doğal sayıların $(a, b)$ ikililerinin sınıflarıdır. $[(a, b)] \cdot [(c, d)] = [(ac + bd, ad + bc)]$ çarpımı iyi tanımlıdır (@prop:nq-int-mul) ve $\mathbb{Z}$, sıfır böleni olmayan, tam sıralamalı bir değişmeli halkadır (@prop:nq-int-rules). Bu tanıma göre eksi çarpı eksi artıdır.
- Rasyonel sayılar, $ad = bc$ bağıntısına göre $\mathbb{Z} \times \mathbb{Z}^{*}$ içindeki ikililerin sınıflarıdır (@def:rat-pair). Kesirler için kurallar iyi tanımlıdır ve $\mathbb{Q}$ sıralı bir cisimdir (@prop:rat-pair-field-ops). Her rasyonel sayının en sade biçimde tek bir ikilisi vardır (@prop:nq-lowest-terms) ve ondalık açılımı, güvercin yuvası ilkesi gereğince tekrar eder (@prop:nq-decimal-repeats).
- Karesi 2'den küçük olan rasyonel sayıların kümesi üstten sınırlıdır. En büyük elemanı yoktur ve üst sınırlarının en küçük elemanı yoktur, bu yüzden $\mathbb{Q}$ içinde en küçük üst sınırı yoktur (@prop:rationals-gap). $N(b) = \frac{b^2 + 2}{2b}$ dönüşümü, $\sqrt2$'ye yaklaşan rasyonel üst sınırlar verir.
- Gerçek sayılar, $\mathbb{Q}$'yu içeren bir tam ve sıralı cisim oluşturmalıdır. N1 bunu aksiyom olarak alır ve gerçek sayılar $\mathbb{Q}$'dan Dedekind kesimleriyle veya Cauchy dizilerinin sınıflarıyla kurulabilir. $\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$ zincirinin her adımı bir işlem veya özellik kazanır ve bir başkasını kaybeder.
- Lean'de `zero` ve `succ` kurucularıyla tanımlanan bir tümevarımsal tip bir Peano sistemidir, özyinelemeli bir tanım örüntü eşlemesiyle yazılan bir fonksiyondur ve tümevarımla ispat `induction` taktiğidir. Mathlib'in `ℚ` tipi her rasyonel sayıyı en sade biçimde saklar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{N}$ | 0, 1, 2 ve devamından oluşan doğal sayılar kümesi | @sec:peano-axioms |
| $\mathbb{Z}$ | ..., -2, -1, 0, 1, 2 ve devamından oluşan tam sayılar kümesi | @sec:integer-pairs |
| $\mathbb{Z}^{*}$ | 0'dan farklı tam sayıların kümesi | @sec:rationals |
| $\mathbb{Q}$ | rasyonel sayılar cismi | @sec:rationals |
