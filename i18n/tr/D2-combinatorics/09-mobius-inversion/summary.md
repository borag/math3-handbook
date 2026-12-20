---
title: Özet
source: content/D2-combinatorics/09-mobius-inversion/summary.md
source_hash: "bf7793d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Zincir, elemanları ikişer ikişer karşılaştırılabilir olan bir kümedir; antizincir ise elemanları ikişer ikişer karşılaştırılamaz olan bir kümedir. $[s, t]$ aralığı, $s \le u \le t$ olan $u$ elemanlarının kümesidir ve her aralık sonluysa kısmi sıralı küme yerel sonludur. Dereceli bir kısmi sıralı kümenin, her örtme boyunca bir artan bir rank fonksiyonu vardır.
- Kafes, her eleman ikilisinin bir en küçük üst sınırı ve bir en büyük alt sınırı olan kısmi sıralı kümedir. Başlıca örnekler Boole kafesi $B_n$, bölen kafesi $D_n$, $\mathbb{F}_p^n$'nin alt uzaylarının kafesi $L_n(p)$ ve bölüntü kafesi $\Pi_n$'dir. $\Pi_n$'nin her aralığı daha küçük bölüntü kafeslerinin çarpımıdır.
- Yerel sonlu bir kısmi sıralı kümenin geliş cebiri, aralıklar üzerindeki fonksiyonları $(f g)(s, t) = \sum_{s \le u \le t} f(s, u) \, g(u, t)$ çarpımıyla birlikte içerir. Bir fonksiyonun tersi, ancak ve ancak köşegen üzerindeki değerleri sıfırdan farklıysa vardır ve ters, aralıklar boyunca bir indirgeme bağıntısıyla bulunur.
- Möbius fonksiyonu $\mu$, her aralıkta $1$ olan zeta fonksiyonu $\zeta$'nın tersidir. $\mu(s, s) = 1$ ve $\mu(s, t) = -\sum_{s \le u < t} \mu(s, u)$ eşitliklerini sağlar ve bir kısmi sıralı küme üzerindeki toplamları aşağıdan ve yukarıdan ters çevirir.
- Kısmi sıralı kümelerin çarpımının Möbius fonksiyonu, Möbius fonksiyonlarının çarpımıdır. $B_n$ içinde $(-1)^{\lvert T \setminus S \rvert}$ değerini alır ve oradaki ters çevirme içerme ve dışlama ilkesidir. Bölenlerde ise sayılar kuramının Möbius fonksiyonudur.
- $L_n(p)$ içinde, $\dim W - \dim U = k$ olduğunda $\mu(U, W) = (-1)^k p^{\binom{k}{2}}$ olur. $\Pi_n$ içinde $\mu(\hat{0}, \hat{1}) = (-1)^{n-1} (n - 1)!$ olur ve $\Pi_n$ üzerindeki ters çevirme bağlantılı çizgeleri sayar.
- Hall teoremi: $\mu(s, t)$, $s$'den $t$'ye giden zincirlerin sayılarının işaretleri sırayla değişen $-c_1 + c_2 - c_3 + \dots$ toplamıdır.
- $k$ harf üzerindeki $n$ uzunluğundaki Lyndon kelimelerinin sayısı $\frac{1}{n} \sum_{d \mid n} \mu(d) \, k^{n/d}$ olur ve bu sayı aynı zamanda ilkel kolyelerin sayısıdır. Her kelime, artmayan bir Lyndon kelimeleri çarpımı olarak tek türlü çarpanlarına ayrılır ve Duval algoritması çarpanları doğrusal zamanda bulur. $k = p$ alındığında aynı sayı, $\mathbb{F}_p$ üzerindeki $n$ dereceli monik indirgenemez polinomları sayar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat{0}$ | bir kısmi sıralı kümenin en küçük elemanı; $\hat{1}$ en büyük elemanıdır | @sec:mob-posets |
| $\Pi_n$ | $[n]$ kümesinin küme bölüntülerinin, inceltme ile sıralanmış kafesi | @sec:mob-lattices |
| $\zeta(s, t)$ | bir kısmi sıralı kümenin zeta fonksiyonu; $s \le t$ olduğunda $1$'e eşittir | @sec:mob-incidence-algebra |
| $\mu(s, t)$ | yerel sonlu bir kısmi sıralı kümenin Möbius fonksiyonu | @sec:mob-mobius-function |
